---
name: sql-server-availability-groups
description: Plan, script, and validate Microsoft SQL Server Availability Groups. Covers read-scale (clusterless, CLUSTER_TYPE = NONE) AGs end to end per Ryan Adams' walkthrough, plus WSFC-based HA/DR AGs. Use when the user wants to create, review, troubleshoot, or add replicas/databases to an AG, set up certificate-authenticated endpoints, automatic seeding, or read-only routing.
---

# SQL Server Availability Groups

Source for the read-scale workflow: https://www.ryanjadams.com/2018/07/read-scale-availability-group/
(Ryan Adams, 2018). Items marked **[added]** are not from that article.

## Step 0: Decide the AG type (ask the user if unclear)

| Goal | Type | Cluster type | Auto failover |
|---|---|---|---|
| Scale out reads, e.g. reporting replica in a firewalled DMZ | Read-scale AG | `NONE` | No |
| High availability / DR | WSFC AG | `WSFC` | Yes (sync + automatic) |
| HA/DR across workgroup or different domains | Domain-independent AG (WSFC, cert-based) | `WSFC` | Yes |

A read-scale AG is **not** an HA/DR solution: no cluster means no automatic failover and no database-level health detection. Say this to the user plainly. Failover is manual, and the data-loss-safe way is to set the primary to `SYNCHRONOUS_COMMIT`, wait for sync, then `ALTER AVAILABILITY GROUP [ag] FORCE_FAILOVER_ALLOW_DATA_LOSS` on the new primary only after confirming sync **[added]**; for `NONE` clusters, first set `ROLE = SECONDARY` on the old primary to avoid split-brain **[added]**.

## Step 1: Gather inputs (don't invent values)

Ask for: AG name, replica server names and FQDNs, database names, availability mode per replica, endpoint port (default 5022), certificate backup share (UNC, reachable by all replicas), whether nodes are domain joined, SQL Server edition/version per node, how readers will connect (listener not available for `NONE`; use read-only routing or connect directly).
Never hard-code or echo passwords; prompt via `Read-Host -AsSecureString` or have the user supply them at run time.

## Requirements and prerequisites

- Read-scale (clusterless): Windows Server 2016+ and SQL Server 2017+. All replicas must run the same SQL Server version **[added]**; Enterprise edition for full feature set (Standard = Basic AG, one database, one secondary) **[added]**.
- Databases: FULL recovery model and at least one full backup taken before joining **[added]**.
- If nodes are **not domain joined or use local accounts** (article prerequisites):
  1. Same-named local account with identical password on every node, in the local Administrators group.
  2. `LocalAccountTokenFilterPolicy = 1` in the registry (only needed for non-built-in local admin accounts).
  3. A primary DNS suffix configured on each node (domain-joined machines get this automatically).
- Firewall: TCP 5022 (or chosen endpoint port) open between replicas; SQL port for clients.

## Step 2: Node prep (PowerShell, run on EACH replica, elevated)

```powershell
# Local account, identical on every node (workgroup / non-builtin admin only)
$Password = Read-Host -AsSecureString
New-LocalUser "WSFC" -Password $Password -FullName "WSFC" `
  -Description "Used for Domain Independent Cluster" `
  -PasswordNeverExpires -UserMayNotChangePassword
Add-LocalGroupMember -Group "Users"          -Member "WSFC"
Add-LocalGroupMember -Group "Administrators" -Member "WSFC"

# Needed because we are not using a built-in account
New-ItemProperty -Path HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System `
  -Name LocalAccountTokenFilterPolicy -Value 1

# Workgroup (non-domain) machines only: primary DNS suffix, then reboot
$DNSSuffix = "contoso.local"   # <- replace
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\" -Name Domain      -Value $DNSSuffix
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\" -Name "NV Domain" -Value $DNSSuffix
Restart-Computer -ComputerName $env:computername -Force
```

Domain-joined replicas with Kerberos/Windows-authenticated endpoints can skip this step and the certificate step; instead create logins for each replica's service account and `GRANT CONNECT ON ENDPOINT::Hadr_endpoint TO [DOMAIN\svc]` **[added]**.

Enable the AlwaysOn feature on each instance if using WSFC type (SQL Server Configuration Manager, or `Enable-SqlAlwaysOn -ServerInstance X -Force`) **[added]**. Not required for `CLUSTER_TYPE = NONE` per the article's flow, but harmless to verify `SERVERPROPERTY('IsHadrEnabled')`; confirm on the target version.

## Step 3: Certificate-authenticated endpoint (every replica)

Clusterless AGs must authenticate endpoints with certificates. Original procedures are from Kevin Farlee. Two procedures, in `master`:

1. `CreateEndpointCert @ShareName, @StrongPassword` on **each** replica: creates master key (if absent), a `<MachineName>-Cert` certificate, the `AlwaysOn_EP` endpoint (`AUTHENTICATION = CERTIFICATE`, `ENCRYPTION = REQUIRED ALGORITHM AES`, `ROLE = ALL`, port 5022), and backs the cert up to `<share>\SQL-<MachineName>.cer`.
2. `InstallEndpointCert @CompName, @ShareName, @StrongPassword` on each replica, **once per other replica**: creates `<Comp>-Login`, `<Comp>-User`, loads that replica's certificate, and grants `CONNECT` on `AlwaysOn_EP`. With nodes 1 and 2: install node 1's cert on node 2, and node 2's cert on node 1.

Run order: `CreateEndpointCert` on all nodes → copy/confirm all `.cer` files are on the share → `InstallEndpointCert` for every other node on each node.

Known defects in the published procedures **[added]**, fix before use:
- `CreateEndpointCert` / `InstallEndpointCert` check `sys.certificates WHERE name = QUOTENAME(@CompName + '-Cert')`. `QUOTENAME` adds brackets, so the check never matches. Compare against `@CompName + '-Cert'` unbracketed.
- `InstallEndpointCert` runs `DROP USER` unconditionally, which errors on first run. Guard it with `IF EXISTS (SELECT 1 FROM sys.database_principals WHERE name = @CompName + '-User')`. Same for the login.
- `CREATE CERTIFICATE ... AUTHORIZATION user` must run in `master`; the proc should check `DB_NAME() = 'master'` like the create proc does.
- The `.cer` share must be readable by the SQL Server service account on every node. Treat certificate passwords as secrets; use a unique strong password per environment, not the sample one.
- Certificates expire (default 1 year if no `EXPIRY_DATE`). Set an explicit expiry and calendar a rotation **[added]**.

When generating these for the user, write the corrected procs to a `.sql` file they can review, rather than pasting the buggy originals.

## Step 4: Create the AG (run on the primary; SQLCMD mode if connecting across servers)

Seeding: with SQL 2016+ use `SEEDING_MODE = AUTOMATIC` (direct seeding) instead of manual backup/restore `WITH NORECOVERY`. Optional trace flag 9567 compresses the seeding stream; turn it back off after.

```sql
-- On PRIMARY
DBCC TRACEON (9567, -1);   -- optional: compress direct seeding
GO
USE [master];
GO
CREATE AVAILABILITY GROUP [MyAG]
WITH (AUTOMATED_BACKUP_PREFERENCE = SECONDARY,   -- or SECONDARY_ONLY | PRIMARY | NONE
      FAILURE_CONDITION_LEVEL = 3,               -- 1 (service down) .. 5 (worker thread exhaustion); 3 default
      HEALTH_CHECK_TIMEOUT = 30000,              -- ms to wait for sp_server_diagnostics
      DB_FAILOVER = ON,
      DTC_SUPPORT = NONE,
      CLUSTER_TYPE = NONE)                       -- WSFC for cluster-based AGs
FOR DATABASE [MyDatabase]
REPLICA ON
  N'PRIMARY1' WITH (ENDPOINT_URL = N'TCP://PRIMARY1.contoso.local:5022',
      FAILOVER_MODE = MANUAL, AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
      BACKUP_PRIORITY = 50, SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY),
      SESSION_TIMEOUT = 10, SEEDING_MODE = AUTOMATIC),
  N'SECONDARY1' WITH (ENDPOINT_URL = N'TCP://SECONDARY1.contoso.local:5022',
      FAILOVER_MODE = MANUAL, AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
      BACKUP_PRIORITY = 60, SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY),
      SESSION_TIMEOUT = 10, SEEDING_MODE = AUTOMATIC);
GO
```

Then on **each secondary**:

```sql
ALTER AVAILABILITY GROUP [MyAG] JOIN WITH (CLUSTER_TYPE = NONE);
GO
ALTER AVAILABILITY GROUP [MyAG] GRANT CREATE ANY DATABASE;   -- lets seeding create the DBs
GO
```

Finally on the primary: `DBCC TRACEOFF (9567, -1);`

Notes:
- For a read-scale AG, `FAILOVER_MODE` must be `MANUAL`. `ASYNCHRONOUS_COMMIT` is typical for far-away reporting replicas; `SYNCHRONOUS_COMMIT` adds commit latency on the primary **[added]**.
- With `CLUSTER_TYPE = NONE` there is no listener. Direct connections go to a replica name; use read-only routing if wanted (below).
- Pre-2016 / manual seeding: back up full + log on primary, restore both `WITH NORECOVERY` on each secondary, then `ALTER DATABASE [db] SET HADR AVAILABILITY GROUP = [MyAG];` on each secondary.

### AlwaysOn_health session (run on every replica)

```sql
IF EXISTS (SELECT * FROM sys.server_event_sessions WHERE name = 'AlwaysOn_health')
    ALTER EVENT SESSION [AlwaysOn_health] ON SERVER WITH (STARTUP_STATE = ON);
IF NOT EXISTS (SELECT * FROM sys.dm_xe_sessions WHERE name = 'AlwaysOn_health')
    ALTER EVENT SESSION [AlwaysOn_health] ON SERVER STATE = START;
```

## Step 5: Verify

Seeding progress:

```sql
SELECT start_time, ag.name, db.database_name, current_state, performed_seeding,
       failure_state, failure_state_desc
FROM sys.dm_hadr_automatic_seeding autos
JOIN sys.availability_databases_cluster db ON autos.ag_db_id = db.group_database_id
JOIN sys.availability_groups ag ON autos.ag_id = ag.group_id;

SELECT * FROM sys.dm_hadr_physical_seeding_stats;
```

Health **[added]**:

```sql
SELECT ag.name AS ag, ar.replica_server_name, ars.role_desc, ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.availability_groups ag
JOIN sys.availability_replicas ar ON ag.group_id = ar.group_id
JOIN sys.dm_hadr_availability_replica_states ars ON ar.replica_id = ars.replica_id;

SELECT db_name(database_id) AS db, synchronization_state_desc, synchronization_health_desc,
       log_send_queue_size, redo_queue_size
FROM sys.dm_hadr_database_replica_states;
```

Common failures **[added]**: endpoint unreachable (firewall / wrong port / FQDN not resolving → fix DNS suffix), `CONNECT` not granted to the remote login, cert file unreadable or expired, secondary missing `GRANT CREATE ANY DATABASE`, mismatched data/log file paths on secondary for seeding, DB not in FULL recovery.

## Read-only routing (read-scale)

Works without a cluster but is configured differently than WSFC AGs: see Sean Gallardy's post referenced by the article. Do not assume the standard listener-based routing recipe applies.

## Related (from the article)

- Domain Independent Clusters (cluster retained, nodes not in a domain): https://www.ryanjadams.com/ (search "Domain Independent Clusters")
- Syncing logins and server-level objects across replicas: article "Sync SQL Logins" on the same site. Logins, jobs, linked servers, and similar objects are not replicated by the AG.

## How to behave when using this skill

- Produce scripts as files for review; do not execute against a user's SQL Server unless they explicitly ask and provide connectivity. The source scripts are labeled by the author as lab/demonstration code, **not for production as-is**.
- State version/edition prerequisites up front, and confirm the AG type before generating anything.
- Keep secrets (passwords, cert passwords, SQL logins) as parameters or prompts, never literals in committed files.
