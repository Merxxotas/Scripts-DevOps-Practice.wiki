# 15. Disk Monitor — Scenarios & Interactive Labs

> How module 1 is deployed in practice, and the three hands-on labs that run
> the real commands.

---

## The scenarios

### A scheduled check on a Linux host

```cron
DISK_MONITOR_TO=ops@example.com
*/5 * * * * /opt/disk-monitor/disk_monitor.sh -p / -t 80 -l /var/log/disk-monitor/audit.log
```

Two details matter more than they look.

**`cron` does not inherit the login environment.** A variable exported in an
interactive shell is invisible to a cron job, so `DISK_MONITOR_TO` has to be
declared in the crontab itself (as above) or inside a wrapper script that
`cron` calls.

**The exit code is the result.** The cron job succeeds when the check
completes, whether or not the disk is over the threshold. An alert is a
`0` — the tool did its job. A `1` or a `2` in the cron log means something
is genuinely broken, and that is the only thing worth paging on.

### The same check under systemd

On a modern host, a systemd timer is the better scheduler: it gives the
run a journal, it survives a reboot without a `cron` daemon, and the exit
status is recorded per run.

```ini
# /etc/systemd/system/disk-monitor.service
[Unit]
Description=Disk usage check

[Service]
Type=oneshot
Environment=DISK_MONITOR_TO=ops@example.com
ExecStart=/opt/disk-monitor/disk_monitor.sh -p / -t 80 -l /var/log/disk-monitor/audit.log
```

```ini
# /etc/systemd/system/disk-monitor.timer
[Unit]
Description=Run the disk usage check every five minutes

[Timer]
OnBootSec=5min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now disk-monitor.timer
systemctl list-timers disk-monitor.timer
```

Those three run on the host that owns the unit, as root.

### The same check on a Windows host

On the Windows host, with PowerShell 7 installed:

```powershell
$action = New-ScheduledTaskAction -Execute "pwsh.exe" `
    -Argument "-File C:\Tools\disk_monitor.ps1 -Threshold 80 -To ops@example.com"
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) `
    -RepetitionInterval (New-TimeSpan -Minutes 5)
Register-ScheduledTask -TaskName "Disk Monitor" -Action $action -Trigger $trigger
```

The PowerShell implementation defaults to the **system drive**, so
`-Partition` is only needed when the volume to watch is not `C:\`.

### Watching a data volume instead of the root

One partition per invocation means a host with two volumes to watch runs the
tool twice. On the host that owns those volumes:

```bash
./disk_monitor.sh -p /var/lib/data -t 85 --to ops@example.com
./disk_monitor.sh -p /var/log -t 70 --to ops@example.com
```

Different thresholds are usually right: a log volume fills faster and is
cheaper to prune, so it deserves an earlier warning than a data volume.

### Going live without sending mail

Before a scheduled deployment, prove the alerting path with a forced usage
value and a dry run. Nothing is measured and nothing is sent:

```bash
DISK_MONITOR_USAGE_OVERRIDE=91 ./disk_monitor.sh -n --to ops@example.com -p / -t 80
```

```
============================================================
                DevOps Disk Usage Monitor
============================================================
Partition         : /
Usage             : 91% (overridden)
Threshold         : 80%
Mail Agent        : /usr/bin/mail
Recipient         : ops@example.com
Execution Mode    : DRY RUN (Simulation)
WARNING: Disk usage exceeds the threshold.
[DRY RUN] Would send an alert to ops@example.com
```

The report says **`overridden`**, not `measured`. A forced value that
silently looked like a real measurement would be the worst possible bug in a
monitor, so the source of every number is part of the report and part of
the audit log:

```
2026-10-21T16:37:36Z [INFO] [DRY RUN] Would send an alert to ops@example.com (Usage: 91%, Source: overridden, Threshold: 80%)
```

### The alert as the trigger for module 2

The two modules close a loop:

1. Module 1 measures the filesystem every five minutes and alerts when the
   usage passes the threshold.
2. The alert reaches a human — or a runbook.
3. Module 2 prunes the logs and recovers the space.

The important boundary is that module 1 never triggers module 2 directly.
A monitor that could delete files on its own would be a monitor with a
destructive side effect and no dry run, and it would be exactly the kind of
tool that one bad threshold turns into an outage. The sensor reports; the
actuator acts; a human is in the loop.

### The reference deployment: a VPS with a mail relay

The module was written to run on the user's Oracle Cloud VPS — an
`aarch64` Ubuntu instance. Two infrastructure facts shape the deployment,
and **neither of them belongs in the module**:

* **Outbound TCP port 25 is blocked** on tenancies created after
  2021-06-23, and the block cannot be lifted from the VCN security list. The
  VPS therefore relays through a third-party provider on port 587, where the
  provider handles DKIM signing.
* **The credentials belong to the relay, not to the module.** The mail agent
  on the VPS holds them. The module never sees them.

The module's contract is unchanged by any of this. It resolves a mail agent,
composes a message and hands it over. Swapping the relay configuration is
an operation on the host, not a change to the tool.

### Checking a specific volume on a Windows host

```powershell
.\disk_monitor.ps1 -Partition D:\ -Threshold 75 -To ops@example.com -DryRun
```

The Windows implementation reads the volume API directly, so the figure it
reports is the one Windows itself reports in Explorer.

---

## The labs

The labs live with the module, in
[`1-Disk-Usage-Monitoring-with-Email-Alert/docs/labs/`](https://github.com/Merxxotas/Scripts-DevOps-Practice/tree/main/1-Disk-Usage-Monitoring-with-Email-Alert/docs/labs).

### LAB 1 — Measure, compare and rehearse the alert

Fifteen minutes. Covers the raw measurement, the **strictly greater**
comparison and its exact boundary — usage at the threshold does not alert,
one point over does — the dry run, and how to inspect the composed alert
without sending it.

**[Lab 1: Measure, Compare & Rehearse the Alert](https://github.com/Merxxotas/Scripts-DevOps-Practice/blob/main/1-Disk-Usage-Monitoring-with-Email-Alert/docs/labs/LAB1_THRESHOLD_AND_DRY_RUN.md)**

```bash
cd 1-Disk-Usage-Monitoring-with-Email-Alert
./disk_monitor.sh -n --to ops@example.com -p / -t 40
```

### LAB 2 — The exit-code contract and the audit log

Twenty minutes. Covers all three exit codes — `0` for a completed check in
its three forms (nothing to send, alert delivered, alert suppressed), `1`
for the six configuration errors, `2` for the two partial failures — and the
ISO-8601 audit log end to end.

**[Lab 2: The Exit-Code Contract & the Audit Log](https://github.com/Merxxotas/Scripts-DevOps-Practice/blob/main/1-Disk-Usage-Monitoring-with-Email-Alert/docs/labs/LAB2_EXIT_CODES_AND_AUDIT_LOG.md)**

```bash
cd 1-Disk-Usage-Monitoring-with-Email-Alert
./disk_monitor.sh -t 0 --to ops@example.com; echo "exit=$?"
./disk_monitor.sh -p /nope-not-here --notify none; echo "exit=$?"
```

### LAB 3 — Production deployment on a VPS with a relay

Thirty minutes. Covers installing `msmtp` on the VPS, configuring the relay
in `/etc/msmtprc`, the permissions on the credentials file, the cron entry,
the first live alert, and rotating the audit log.

**[Lab 3: Production Deployment on a VPS with a Relay](https://github.com/Merxxotas/Scripts-DevOps-Practice/blob/main/1-Disk-Usage-Monitoring-with-Email-Alert/docs/labs/LAB3_PRODUCTION_DEPLOYMENT_ON_A_VPS_RELAY.md)**

---

## Running the test suite

The Bash suite runs locally and needs nothing but Bash:

```bash
cd 1-Disk-Usage-Monitoring-with-Email-Alert
bash tests/test_disk_monitor.sh
```

```
============================================================
Tests Summary: 53 Passed, 0 Failed
============================================================
```

The suite never sends a real email and never depends on the host's disk
layout: the measurement command and the mail agent are stubbed on `PATH`,
so every assertion runs against a fixed, synthetic filesystem.

The PowerShell suite mirrors the Bash suite case for case. There is no
PowerShell runtime in every development environment, so that suite is a
CI-only gate:

```powershell
pwsh -File 1-Disk-Usage-Monitoring-with-Email-Alert/tests/test_disk_monitor.ps1
```

---

## The CI pipeline

The module's pipeline lives at the repository root, in
`.github/workflows/ci-disk-monitor.yml`, and is path-filtered to
`1-Disk-Usage-Monitoring-with-Email-Alert/**` — plus the workflow file
itself.

| Job | Runner | Gate |
| :--- | :--- | :--- |
| `lint-bash` | `ubuntu-24.04` | ShellCheck on the script and the suite |
| `test-bash` | `ubuntu-24.04`, `macos-14` | the Bash suite |
| `lint-powershell` | `windows-2022` | PSScriptAnalyzer on the script and the suite |
| `test-powershell` | `windows-2022`, `ubuntu-24.04` | the PowerShell suite |

Two details of that matrix are deliberate:

* **macOS is in the Bash matrix** because macOS is the reason the module
  uses `df -P` at all: the human-readable `df -h` layout is not the same on
  BSD as on GNU, and the POSIX layout the module depends on has to be proven
  on both.
* **Ubuntu is in the PowerShell matrix** because PowerShell 7 runs on Linux,
  and an implementation that only works on Windows is an implementation that
  only the author could test. The same reasoning that once broke module 5's
  PowerShell script on Linux applies here in advance.

See
[08. CI/CD Pipelines & Testing Philosophy](08-CI-CD-Pipelines.md) for the
monorepo-wide model.

---

## Where to go next

* [13. Disk Usage Monitor — Overview & Specs](13-Disk-Monitor-Overview.md)
* [14. Bash vs PowerShell](14-Disk-Monitor-Bash-vs-PowerShell.md)
* [05. Log Cleanup Overview](05-Log-Cleanup-Overview.md)
