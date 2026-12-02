---
title: "A Modern, Updated SnapRAID Maintenance Script"
date: 2026-08-25
last_modified_at: 2026-12-01
categories: [homelab, snapraid, storage, linux]
tags: [snapraid, split parity, docker, monitoring, bash]
description: "Install and configure SnapRAID Helper, a defensive SnapRAID maintenance script with mount validation, threshold-based sync protection, Docker service coordination, health-aware HTML reports, Healthchecks, and ntfy alerts."
image:
  path: /assets/img/posts/modern-snapraid-maintenance-script/cover.webp
  alt: "A cloaked traveler with a lantern walks past a row of lit stone silos at dusk"
redirect_from:
  - /modern-snapraid-maintenance-script/
---

For the last several years, I have used a Bash script to automate routine maintenance on my SnapRAID array.

The original script worked well, but it grew organically. New checks were added as I encountered edge cases, reporting became more complicated, and assumptions that were reasonable for one array became brittle when multiple SnapRAID configurations or shared Docker services were involved.

I previously released my [SnapRAID Split Parity Sync Script](/snapraid-split-parity-sync-script/). Like anything in a homelab, I've continued to tinker with and extend it. This post covers the current version: **SnapRAID Helper 2.2.2**.

The goal is not to hide SnapRAID behind a complicated management layer. The goal is to make scheduled maintenance:

- Safer
- Easier to monitor
- Easier to troubleshoot
- Explicit about what happened
- Practical for one or multiple SnapRAID configurations
- Aware of Docker applications that may change files
- Better at distinguishing a successful script run from a healthy array

The script still uses normal SnapRAID commands. It adds orchestration, validation, locking, reporting, and defensive decision-making around them.

If you're using my older Split Parity script, this replaces it. The settings that used to be edited at the top of that script now live in a small profile file, so you no longer have to modify the script itself.

> **New to SnapRAID?** Start with [SnapRAID + mergerfs on Ubuntu 24.04](/posts/snapraid-mergerfs-on-ubuntu-24.04/). This post assumes the disk layout from that guide: data disks at `/mnt/disk1`, `/mnt/disk2`, …, parity at `/mnt/parity1`, and the mergerfs pool at `/storage`.
{: .prompt-tip }

> **SnapRAID 14 and snapraid-daemon:** Andrea, the author of SnapRAID, released version 14.0 along with snapraid-daemon. It is a simple solution for users with only one SnapRAID array. You can read my [post about SnapRAID 14.0 and the new daemon](/posts/snapraid-14.0-and-new-daemon/).
{: .prompt-info }

## What's New

### 2.2.2

2.2.2 fixes a bug in 2.2.1, and **I recommend upgrading.** If a profile had an error partway through, such as a typo or an array written in the wrong form, 2.2.1 loaded the profile only up to the error and ran with the script's defaults for everything after it. Depending on where the error was, that could mean running without mount validation. 2.2.2 test-loads every profile first. Any error stops the run, with bash's own error message, before anything is paused or synced. See [The Profile Failed to Load](#the-profile-failed-to-load).

It also lists `EXPECTED_MOUNT_SOURCES` checks in natural order (disk1, disk2, … disk10).

### 2.2.1

2.2.1 was a bug-fix release for 2.2.0. Two of its fixes affect the mount-safety checks this script is built around.

- **`REQUIRED_MOUNTS` now detects an unmounted disk.** In 2.2.0, an unmounted `/mnt/disk3` still passed validation, because the check found the filesystem *containing* the path (usually `/`) instead of checking the path itself.
- **`EXPECTED_MOUNT_SOURCES` now works from a profile.** In 2.2.0, this setting was silently ignored whenever it was set in a profile, so source-device verification never ran.
- **Fatal errors are now reported.** A missing mount, the wrong device, or a failed `snapraid status` now produces a red email, an ntfy alert, a Healthchecks failure ping, and a saved log. A Docker container that can't be paused sends a failure email and ntfy alert. In 2.2.0, all of these exited quietly.
- **`EXPECTED_MOUNT_SOURCES` accepts `UUID=…`**, the same value used in `/etc/fstab`, and correctly handles Btrfs subvolume and bind mounts.
- **The mergerfs pool must actually be mounted** when pool capacity health is enabled. 2.2.0 measured the root filesystem if `/storage` was not mounted.
- **`--dry-run` is now a real read-only preflight.** It checks every array (profile permissions, binaries, mounts, settings, and `snapraid status`) and prints what a run would do, without pausing services, syncing, or sending anything.
- **Every profile's permissions are checked before any profile is loaded**, and ntfy credentials are no longer visible in the process list.
- The default `EMAIL_ADDRESS` inside the script is now empty instead of a placeholder Gmail address.

### Upgrading

**From 2.2.1:** install the new script and run the preflight below. Your profile doesn't need to change. If the preflight now stops with `Profile failed to load cleanly`, fix the line it shows.

**From 2.2.0:** each `REQUIRED_MOUNTS` entry must now be a mountpoint itself. An entry such as `/mnt/disk1/data` (a folder on a mounted disk) passed before and now stops the run. `EXPECTED_MOUNT_SOURCES` values in your profile are also enforced for the first time, so if you copied the old example's `REPLACE-ME` placeholders, the first run after upgrading stops until you fill them in.

1. Install the new script over the old one (see [Install the Script](#install-the-script)).
2. Run the preflight against your existing profile:

   ```bash
   sudo /usr/local/sbin/snapraid-helper.sh \
     --profile /etc/snapraid-helper.d/fileserver.env \
     --dry-run
   ```

3. Fix anything reported as `WOULD NOT RUN`, then let the next scheduled run proceed.

## Download

> **Disclaimer:** This script is provided as-is, without warranty or guarantee of any kind. It performs automated maintenance operations that can modify file timestamps, update SnapRAID parity, pause Docker containers, and act on information parsed from your system. Review the script and configuration carefully, test it manually, maintain independent backups, and confirm that all data, parity, and mergerfs mountpoints are correct before scheduling it. You assume all risk associated with its use. I am not responsible for data loss, service interruption, hardware damage, configuration errors, or other damages resulting from use or misuse of this script.
{: .prompt-warning }

- **[Download SnapRAID Helper 2.2.2](/wp-content/files/snapraid-helper-v2.2.2.sh)**
- **[Download the full example profile](/wp-content/files/snapraid-helper-profile-v2.2.1.example)**

## Quick Start

This section gets one array protected and scheduled. Everything after it is detail you can come back to.

### 1. Install the Requirements

On Ubuntu or Debian:

```bash
sudo apt update
sudo apt install mutt msmtp msmtp-mta curl smartmontools util-linux
```

- `mutt` sends the report, and `msmtp`/`msmtp-mta` deliver it. Any working local mail transport is fine.
- `smartmontools` provides `smartctl`, which `snapraid smart` uses to read disk health.
- `curl` sends Healthchecks and ntfy notifications.
- `util-linux` provides `findmnt` and `flock`.

SnapRAID and Docker are installed separately. If you built SnapRAID from source as in my Ubuntu guide, it lives at `/usr/local/bin/snapraid`, which is the script's default. Confirm your paths:

```bash
command -v snapraid mutt docker
```

### 2. Install the Script {#install-the-script}

```bash
cd /tmp
wget https://zackreed.me/wp-content/files/snapraid-helper-v2.2.2.sh
wget https://zackreed.me/wp-content/files/snapraid-helper-profile-v2.2.1.example

sudo install -o root -g root -m 750 \
  snapraid-helper-v2.2.2.sh /usr/local/sbin/snapraid-helper.sh

/usr/local/sbin/snapraid-helper.sh --version
```

Expected output:

```text
snapraid-helper.sh 2.2.2
```

The script must be executable. When several arrays run together, it launches a copy of itself for each one.

### 3. Create a Profile

A profile holds the settings for one array. Create the directory and the profile:

```bash
sudo mkdir -p /etc/snapraid-helper.d
sudo nano /etc/snapraid-helper.d/fileserver.env
```

This minimal profile is enough for most single-array servers:

```bash
# /etc/snapraid-helper.d/fileserver.env
SNAPRAID_CONF="/etc/snapraid.conf"

EMAIL_ADDRESS="you@example.com"
EMAIL_SUBJECT_PREFIX="Fileserver SnapRAID"

# Every data and parity disk, with the same UUIDs as in /etc/fstab.
# Each path must be mounted, and it must be that filesystem, or nothing runs.
declare -A EXPECTED_MOUNT_SOURCES=(
  ["/mnt/disk1"]="UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  ["/mnt/disk2"]="UUID=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy"
  ["/mnt/disk3"]="UUID=zzzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzzzzz"
  ["/mnt/parity1"]="UUID=pppppppp-pppp-pppp-pppp-pppppppppppp"
)

# Block sync when a diff removes or updates this many files.
DEL_THRESHOLD=100
UP_THRESHOLD=500

# Docker containers that write to the array. Paused during maintenance.
SERVICES=(sabnzbd sonarr radarr)

# mergerfs users: judge capacity by the pool, not by individual disks.
CAPACITY_HEALTH_SOURCE="pool"
MERGERFS_POOL_PATH="/storage"

# Optional: leave HEALTHCHECKS_ID empty if you don't use Healthchecks.
HEALTHCHECKS_URL="https://hc-ping.com/"
HEALTHCHECKS_ID=""
```

To print the `EXPECTED_MOUNT_SOURCES` lines for the disks that are currently mounted, ready to paste:

```bash
for m in /mnt/disk* /mnt/parity*; do
  printf '  ["%s"]="UUID=%s"\n' "$m" "$(findmnt -no UUID --mountpoint "$m")"
done
```

Run it while every disk is mounted. An empty `UUID=` means that path isn't a mountpoint right now.

Everything else has a sensible default. The [full example profile](/wp-content/files/snapraid-helper-profile-v2.2.1.example) lists every setting with comments, and the [Profile Reference](#profile-reference) explains them.

### 4. Secure the Profile

Profiles are sourced as Bash by a script running as root, so anyone who can edit a profile can run commands as root. Lock it down:

```bash
sudo chown root:root /etc/snapraid-helper.d/fileserver.env
sudo chmod 600 /etc/snapraid-helper.d/fileserver.env
```

When running as root, the script refuses a profile that isn't owned by root or that is group- or world-writable.

### 5. Run the Preflight

```bash
sudo /usr/local/sbin/snapraid-helper.sh \
  --profile /etc/snapraid-helper.d/fileserver.env \
  --dry-run
```

The preflight is read-only. It checks the profile, binaries, mounts, capacity and SMART settings, and runs `snapraid status`, then prints the plan:

```text
SnapRAID Helper 2.2.2 preflight
Read-only: no services are paused, no sync or scrub runs, nothing is sent.

Services:
  sabnzbd                  running — would pause
  sonarr                   running — would pause
  radarr                   running — would pause

== Profile: /etc/snapraid-helper.d/fileserver.env
  SnapRAID config:  /etc/snapraid.conf (id snapraid-1b760fc080)
  Binaries:         OK (snapraid=/usr/local/bin/snapraid)
  Capacity health:  pool — pool /storage is mounted
    Verified mount source: /mnt/disk1 <- /dev/sdg1
    Verified mount source: /mnt/disk2 <- /dev/sdh1
    Verified mount source: /mnt/disk3 <- /dev/sdd1
    Verified mount source: /mnt/parity1 <- /dev/sdc1
  Mounts:           OK (0 required, 4 source-verified)
  SnapRAID status:  OK
  Sync gate:        block at removed>=100 or updated>=500; force: never (manual review)
  Scrub:            3% of blocks older than 10 days
  Post jobs:        smart=on spindown=off
  Email:            you@example.com (html, detail summary)
  ntfy:             off
  Healthchecks:     off (HEALTHCHECKS_ID or URL is empty)
  RESULT: WOULD RUN

Preflight passed for every selected array.
```

If something is wrong, the array reports `WOULD NOT RUN` with the reason, and the command exits `1`:

```text
ERROR: Required filesystem is not mounted: /mnt/disk3 is not a mountpoint
  RESULT: WOULD NOT RUN — Required filesystem is not mounted: /mnt/disk3 is not a mountpoint
```

Fix everything the preflight reports before continuing.

### 6. Do the First Real Run Manually

```bash
sudo /usr/local/sbin/snapraid-helper.sh \
  --profile /etc/snapraid-helper.d/fileserver.env \
  --verbose
echo "exit code: $?"
```

Before scheduling it, check:

- The terminal output
- The HTML email
- The full log in `/var/log/snapraid-helper/`
- That your Docker containers are running again
- The exit code (see [Exit Codes](#exit-codes))

### 7. Schedule It

I recommend a systemd timer. Use **either** the timer **or** cron, not both.

Create `/etc/systemd/system/snapraid-helper.service`:

```ini
[Unit]
Description=SnapRAID maintenance (snapraid-helper)
After=docker.service local-fs.target
Wants=docker.service
# systemd 256 or newer only (check with: systemctl --version).
# Asks systemd to mount these first, but still starts the helper if one
# fails, so the helper can report the missing disk. Do NOT use
# RequiresMountsFor= here: if a mount failed, systemd would skip the helper
# entirely and you would get no report.
#WantsMountsFor=/mnt/disk1 /mnt/disk2 /mnt/disk3 /mnt/parity1 /storage

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/snapraid-helper.sh --profile /etc/snapraid-helper.d/fileserver.env
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
```

Create `/etc/systemd/system/snapraid-helper.timer`:

```ini
[Unit]
Description=Run SnapRAID maintenance nightly

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=10m

[Install]
WantedBy=timers.target
```

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now snapraid-helper.timer
systemctl list-timers snapraid-helper.timer
```

Review the most recent run:

```bash
journalctl -u snapraid-helper.service -n 100
```

**A blocked sync makes the unit show as failed.** The script exits `2` when it blocks a sync, and systemd treats any nonzero exit as a failure, so `systemctl status` and `systemctl --failed` will list the unit until the next clean run. That's intentional: a blocked sync means your parity is out of date until you act.

#### Or, Use Cron

```bash
sudo crontab -e
```

```cron
0 2 * * * /usr/local/sbin/snapraid-helper.sh --profile /etc/snapraid-helper.d/fileserver.env
```

Use full paths for the script and the profile. The script sets its own `PATH` and reads binary locations from the profile, so cron's minimal environment is fine.

## When Sync Is Blocked

This is the situation you're most likely to run into, and it's the script doing its job.

When `snapraid diff` reports at least `DEL_THRESHOLD` removed files or at least `UP_THRESHOLD` updated files, the script does **not** sync. You get an orange email like:

```text
🟠 [SYNC BLOCKED] Fileserver SnapRAID — 125 removed · 0 updated
```

The exit code is `2`, and Healthchecks receives a `/2` ping. Your parity still matches the last good sync, which is exactly what you want if those files disappeared because of a problem.

### 1. Look at What Changed

The email lists a sample of the changed paths. The full list is in the log:

```bash
ls -t /var/log/snapraid-helper/ | head -n 3
sudo grep '^remove' /var/log/snapraid-helper/<latest-log>.log | less
```

Or ask SnapRAID directly. `diff` is read-only:

```bash
sudo snapraid -c /etc/snapraid.conf diff | grep -c '^remove'
sudo snapraid -c /etc/snapraid.conf diff | grep '^remove' | less
```

### 2. Decide Whether the Changes Are Expected

**Expected:** you cleaned up a folder, Sonarr or Radarr upgraded a batch of files, or you moved data off the array. Go to step 3.

**Unexpected:** don't sync. A sync would make parity match the damaged state and throw away your ability to recover. Check:

```bash
findmnt /mnt/disk1          # is every disk mounted where it should be?
sudo dmesg | tail -n 50     # disk or filesystem errors?
sudo snapraid -c /etc/snapraid.conf status
```

If files were deleted by mistake, recover them **before** any sync. SnapRAID can restore missing files from parity:

```bash
sudo snapraid -c /etc/snapraid.conf -m fix
```

Add `-f <path>` to limit the restore to specific files or folders.

### 3. Allow the Sync Once

Once you're satisfied the changes are legitimate, run the sync yourself:

```bash
sudo snapraid -c /etc/snapraid.conf sync
```

The next scheduled run sees no pending changes, resets the warning counter, and goes back to normal.

### Automatic Forced Sync (Not Recommended)

`SYNC_WARN_THRESHOLD` can force a blocked sync after a number of consecutive blocked runs:

| Value | Behavior |
|---:|---|
| `-1` | Never force. You review and sync yourself. **(default, recommended)** |
| `0` or `1` | Force on the first breached run (the thresholds only produce a notice) |
| `2` | Block once, force on the second consecutive breach |
| `N` | Block `N-1` times, force on the `N`th consecutive breach |

The counter is stored in `/var/lib/snapraid-helper/<config-id>/warning-count` and is cleared only after a successful sync or a run with no changes. Be careful with this: an unexpected spike in deletions is precisely the case where you don't want parity updated automatically.

## How It Works

A normal run performs this workflow:

1. Acquire a global maintenance lock.
2. Pause configured Docker containers.
3. Validate required mountpoints and their source devices.
4. Ask SnapRAID to parse and validate its own configuration (`snapraid status`).
5. Detect files with zero sub-second timestamps and run `snapraid touch` when found.
6. Run `snapraid diff` and parse the added, removed, updated, moved, copied, and restored counts.
7. Decide whether a sync is safe based on the configured thresholds.
8. Run `snapraid sync` when authorized.
9. Run a partial scrub when parity is in a safe state.
10. Capture a final `snapraid status` snapshot.
11. Run `snapraid smart`.
12. Optionally spin down the array.
13. Restore only the Docker containers this run paused.
14. Save a complete log, then send the email, ntfy, and Healthchecks results.

If any safety check fails in steps 2–4, the run stops there, restores the containers, and still sends a red report naming the reason.

### Mount Validation

A file existing below `/mnt/parity1` does not prove that the parity disk is mounted. If a disk fails to mount, its directory is just an empty folder on your root filesystem. SnapRAID refuses to sync a data disk that suddenly looks completely empty, but it can't tell when the wrong disk is mounted at a path, and everything the helper measures after that point would describe the wrong filesystem.

The script can enforce two levels of protection:

- `REQUIRED_MOUNTS`: each path must be a mountpoint.
- `EXPECTED_MOUNT_SOURCES`: each path must be a mountpoint *and* be the specific filesystem you expect (by `UUID=`, `/dev/disk/by-*` link, or device).

Neither is required, but please use at least one. The quick start uses `EXPECTED_MOUNT_SOURCES` with fstab UUIDs, which also catches two disks being mounted at each other's paths.

### Shared Docker Service Coordination

When several profiles run together, the parent process collects the union of their `SERVICES` lists, pauses them once before any array begins, and restores them only after every array finishes. This prevents one array from restoring services that then write to another array while it is still syncing.

The script inspects each container's state. It only restores containers it paused itself; a container that was already paused stays paused.

Pausing containers stops those applications from writing. It doesn't stop other writers, such as SMB clients, Plex metadata updates, or cron jobs on the host, so schedule maintenance for a quiet time.

### Global and Per-Array Locks

Two levels of `flock` protection prevent overlapping timers, accidental duplicate launches, and concurrent work on the same array:

- A global lock around the complete run
- A separate lock for each SnapRAID configuration

Lock files live in `/run/lock/snapraid-helper`.

### Health-Aware Reports

The script tracks two separate ideas:

- **Execution:** did the automation work?
- **Array health:** did the output reveal anything that needs attention?

A run can finish successfully while still producing an orange report, for example because a SMART error count increased, scrub coverage is old, or the pool crossed a capacity threshold.

The report evaluates parity state, sync and scrub completion, data errors, capacity, new SMART error-count increases, failure-probability estimates, disk temperature, scrub age and coverage, and zero-timestamp correction.

### Mergerfs-Aware Capacity

With mergerfs, a branch disk may be 95% or even 100% full while the pool still has plenty of usable space. Treating every full branch as unhealthy creates noisy reports and hides the findings that matter. So the source of capacity health is configurable with `CAPACITY_HEALTH_SOURCE`, and `pool` is the right choice for most mergerfs setups. See [Capacity Health](#capacity-health).

### SMART Baselines

Many SMART error counters are cumulative. Once a disk reports `1`, it may stay at `1` forever even when nothing new is wrong. In the default `delta` mode, the script records each disk's count, keyed by serial number, and only raises a warning when the count increases:

```text
Previous count: 1    Current count: 1    → no active warning
Previous count: 1    Current count: 2    → attention required
```

On the first run, the current counts become the baseline. The baseline is stored at `/var/lib/snapraid-helper/<config-id>/smart-error-baseline.tsv`.

### Responsive HTML Email

The report is a responsive HTML dashboard built with email-safe tables. The design is light-first and uses borders and accents rather than large tinted backgrounds, which helps it survive the forced dark-mode transformations used by Gmail and some mobile clients. A plain-text format is available too 🤓.

## Understanding the Health Report

The email separates execution from health:

```text
Execution: SUCCESS
Overall health: ATTENTION
```

That combination means the automation worked, but something needs a look. It shouldn't be reported as a failure, and it also shouldn't be hidden behind a green "completed" message.

![SnapRAID Health Report email showing Execution SUCCESS, parity current, 14 drives and a 38°C max temperature](/assets/img/posts/modern-snapraid-maintenance-script/snapraid-report2.webp)
_A healthy report from my fileserver_

### Healthy

- Commands completed and parity is current
- No scrub data errors
- No SMART error count increased
- No disk met the failed-disk policy
- No capacity or temperature thresholds were exceeded

### Notice

Informational, for example:

- A threshold override forced a sync
- Scrub age or unscrubbed percentage crossed its `*_WARN_*` threshold
- Zero timestamps were found and corrected

### Attention

- Sync was blocked
- The disk or pool capacity warning threshold was crossed
- A SMART error count increased from its baseline
- A disk met the configured failure-probability policy
- Disk temperature reached `DISK_TEMP_WARN_C`
- Scrub age or unscrubbed percentage crossed its `*_CRITICAL_*` threshold

### Critical

- A maintenance command failed
- A required mount is missing, or the wrong filesystem is mounted
- `snapraid status` failed
- A Docker container could not be paused
- SnapRAID reported data errors
- A disk or the pool crossed a critical capacity or temperature threshold
- A disk reached `SMART_FAILED_FP_PERCENT`

### Example Subjects

```text
🟢 [HEALTHY] Fileserver SnapRAID — parity current · scrub clean · 14 disks
🔵 [NOTICE] Fileserver SnapRAID — synced · review notes
🟠 [ATTENTION] Fileserver SnapRAID — Storage pool is 86% full
🟠 [SYNC BLOCKED] Fileserver SnapRAID — 125 removed · 0 updated
🔴 [FAILED] Fileserver SnapRAID — Required filesystem is not mounted: /mnt/disk3 is not a mountpoint
```

## Exit Codes

| Code | Meaning | Healthchecks ping |
|---:|---|---|
| `0` | Completed successfully | success (or `/2` for ATTENTION health when `HEALTH_WARNINGS_FAIL_HEALTHCHECK=1`) |
| `1` | Operational failure, including a failed safety check | `/1` |
| `2` | Sync intentionally blocked by safety thresholds | `/2` |
| `130` | Interrupted with `SIGINT` (Ctrl+C) | — |
| `143` | Terminated with `SIGTERM` | — |

A code of `2` means the guardrails worked. It does not mean SnapRAID crashed.

## Running Multiple Arrays

Use this layout when you have more than one array:

- SnapRAID configs: `/etc/snapraid.d/*.conf` (for example `/etc/snapraid.d/media.conf`)
- Profiles: `/etc/snapraid-helper.d/*.env` (for example `/etc/snapraid-helper.d/media.env`)

### Multiple Profiles (Recommended)

Each profile sets its own `SNAPRAID_CONF`, thresholds, services, mounts, and notification targets:

```bash
/usr/local/sbin/snapraid-helper.sh \
  --profile /etc/snapraid-helper.d/media.env \
  --profile /etc/snapraid-helper.d/archive.env
```

The orchestrator:

1. Checks the permissions of every profile.
2. Acquires one global lock.
3. Pauses the union of all profiles' services.
4. Runs each profile sequentially in a fresh process, so settings, counters, and report state can't leak between arrays.
5. Restores the shared services after all arrays finish.
6. Optionally sends one combined ntfy summary.

Host-level settings (`DOCKER_BIN`, `LOCK_DIR`, and the summary notification settings) come from the **first** profile on the command line.

### Multiple Direct Configs

You can also point the script straight at SnapRAID configs:

```bash
/usr/local/sbin/snapraid-helper.sh \
  --config /etc/snapraid.d/media.conf \
  --config /etc/snapraid.d/archive.conf
```

or at every `.conf` file in `/etc/snapraid.d`:

```bash
/usr/local/sbin/snapraid-helper.sh --all
```

Direct configs use the defaults built into the script, which means no email address, no mount validation, and no notification targets. Profiles are better for nearly everyone.

## Notifications

### Email

The script uses `mutt` to send the report, and `mutt` needs a working mail transport such as `msmtp`. The exact setup depends on your provider, but this test should arrive before you rely on the script:

```bash
printf 'SnapRAID mail test\n' |
  mutt -s 'SnapRAID test' -- you@example.com
```

`EMAIL_FORMAT="html"` (recommended) sends the dashboard. `EMAIL_FORMAT="text"` sends a plain-text version for minimal mail clients. Leave `EMAIL_ADDRESS` empty to disable email for a profile, or use `--no-email` for one run.

The amount of detail depends on the result:

```bash
EMAIL_DETAIL_LEVEL="summary"        # healthy runs
EMAIL_DETAIL_ON_WARNING="changes"   # attention or blocked
EMAIL_DETAIL_ON_FAILURE="diagnostic"
```

| Value | Email contents |
|---|---|
| `summary` | Health dashboard only |
| `changes` | Dashboard plus changed paths |
| `diagnostic` | Dashboard, changed paths, and a filtered diagnostic excerpt |
| `full` | Dashboard plus the complete raw log |

The complete log is always saved on disk, regardless of email detail. `DIFF_LIST_HEAD` and `DIFF_LIST_TAIL` (default `20` each) limit very long changed-file lists in email.

### Healthchecks

Healthchecks catches the failures no report can: the server is off, the timer didn't fire, or the script couldn't start at all. I strongly recommend it.

```bash
HEALTHCHECKS_ALERTS=1
HEALTHCHECKS_URL="https://hc-ping.com/"      # or your self-hosted /ping/ URL
HEALTHCHECKS_ID="your-check-uuid"
```

Use a separate check for each array. The script sends:

- `/start` when an array begins
- A plain success ping after a healthy run
- `/1` after a failure, `/2` after a blocked sync

With `HEALTH_WARNINGS_FAIL_HEALTHCHECK=1` (the default), an ATTENTION-level health result also sends `/2`, even though the script itself exits `0`. Execution succeeded, but the array needs a look.

Set the check's schedule to match your timer, with a grace period longer than your longest run.

### ntfy

Each array can publish its result to [ntfy](https://ntfy.sh), either ntfy.sh or a self-hosted server. Notifications are sent after health evaluation, so they match the email. They never change the result, so an ntfy outage can't fail a maintenance run.

```bash
NTFY_ALERTS=1
NTFY_URL="https://ntfy.yourdomain.com"   # base URL, without the topic
NTFY_TOPIC="snapraid-fileserver"
NTFY_NOTIFY_LEVEL="problems"
```

For a public topic on ntfy.sh, that's all you need. Choose a long, hard-to-guess topic name.

Each notification includes the execution result, health result, parity status, added/removed/updated counts, run duration, the primary finding, and the log path on the server.

#### Authentication

Prefer a token. The token takes precedence when both are set.

```bash
NTFY_TOKEN="tk_your_token_here"
```

or:

```bash
NTFY_USERNAME="zack"
NTFY_PASSWORD="your-password"
```

Credentials are passed to `curl` on standard input, so they don't appear in the process list. If only `wget` is installed, they are visible there, so install `curl`.

#### Notification Levels

| `NTFY_NOTIFY_LEVEL` | Sends |
|---|---|
| `all` | Healthy, notice, attention, blocked, critical, and failed |
| `problems` | Attention, blocked, critical, and failed **(what I use)** |
| `failures` | Blocked, critical, and failed |
| `off` | Nothing, without removing your settings |

#### Severity Mapping

| Result | ntfy priority | Tags |
| --- | --- | --- |
| Healthy | Default | `white_check_mark,floppy_disk` |
| Notice | Default | `information_source,floppy_disk` |
| Attention | High | `warning,floppy_disk` |
| Sync blocked | High | `warning,shield` |
| Critical | Urgent | `rotating_light,floppy_disk` |
| Failed | Urgent | `rotating_light,x` |

Unchanged historical SMART counts don't create an attention notification in `delta` mode.

#### Combined Multi-Array Summary

The parent process can send one message after all arrays finish:

```text
3 arrays: 2 healthy · 0 notice · 1 attention · 0 blocked · 0 critical · 0 failed
- media: HEALTHY — No active findings
- archive: ATTENTION — d04 SMART error count increased from 1 to 2
- backup: HEALTHY — No active findings
```

Add these to the **first profile on the command line**:

```bash
NTFY_SUMMARY_ALERTS=1
NTFY_SUMMARY_URL="https://ntfy.yourdomain.com"
NTFY_SUMMARY_TOPIC="snapraid-summary"
NTFY_SUMMARY_NOTIFY_LEVEL="all"
```

Empty `NTFY_SUMMARY_*` values fall back to the first profile's `NTFY_*` values. If the run stops before any array starts (for example, a container can't be paused), the summary topic, or the per-array topic if no summary is configured, receives a failure notice instead.

#### Avoiding Duplicate Notifications

- **Per-array messages only:** `NTFY_ALERTS=1`, `NTFY_SUMMARY_ALERTS=0`.
- **One summary only:** `NTFY_ALERTS=0` in every profile, plus `NTFY_SUMMARY_ALERTS=1` and `NTFY_SUMMARY_NOTIFY_LEVEL="all"` in the first.
- **Immediate problems plus a nightly summary (my setup):** `NTFY_ALERTS=1` with `NTFY_NOTIFY_LEVEL="problems"`, plus `NTFY_SUMMARY_ALERTS=1` with `NTFY_SUMMARY_NOTIFY_LEVEL="all"`.

## Command-Line Options

| Option | Description |
|---|---|
| `-p, --profile FILE` | Load a per-array profile. Repeatable. |
| `-c, --config FILE` | Add a SnapRAID config directly, using the script's built-in defaults. Repeatable. |
| `--all` | Select every `*.conf` file in the config directory. |
| `--config-dir DIR` | Directory scanned by `--all`. Default: `/etc/snapraid.d` |
| `--dry-run` | Read-only preflight for every selected array. Never pauses services, syncs, scrubs, or notifies. |
| `--no-email` | Disable email for this run. |
| `--no-services` | Skip Docker pause and restore for this run. Use only when applications are already stopped or can't change the protected files. |
| `-v, --verbose` | Add diagnostic output to the terminal. |
| `--version` | Print the version. |
| `-h, --help` | Print usage. |

## Profile Reference

Every setting below is optional unless noted. The [full example profile](/wp-content/files/snapraid-helper-profile-v2.2.1.example) contains all of them with defaults.

### Paths and Binaries

```bash
SNAPRAID_CONF="/etc/snapraid.conf"     # required in a profile
SNAPRAID_BIN="/usr/local/bin/snapraid" # /usr/bin/snapraid for the apt package
MAIL_BIN="/usr/bin/mutt"
DOCKER_BIN="/usr/bin/docker"
```

### Mount Validation

```bash
REQUIRED_MOUNTS=(
  /mnt/disk1
  /mnt/disk2
  /mnt/parity1
)

declare -A EXPECTED_MOUNT_SOURCES=(
  ["/mnt/parity1"]="UUID=pppppppp-pppp-pppp-pppp-pppppppppppp"
  ["/mnt/disk1"]="/dev/disk/by-uuid/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
)
```

Each entry must be the mountpoint itself, not a folder inside it. `EXPECTED_MOUNT_SOURCES` values may be `UUID=…`, a `/dev/disk/by-*` link, or a device path; avoid `/dev/sdX` names, which can change between boots. A path in `EXPECTED_MOUNT_SOURCES` doesn't also need to be in `REQUIRED_MOUNTS`.

### Sync Safety

```bash
DEL_THRESHOLD=100        # removed files that block sync (inclusive)
UP_THRESHOLD=500         # updated files that block sync (inclusive)
SYNC_WARN_THRESHOLD=-1   # see "Automatic Forced Sync"
```

The thresholds are inclusive: with `DEL_THRESHOLD=100`, 99 removals are allowed and 100 are blocked. They control whether sync is authorized and are separate from the health thresholds.

### Scrub, SMART, and Spindown

```bash
SCRUB_PERCENT=3     # 0 disables scrub; 100 is a full scrub and can take a long time
SCRUB_AGE=10        # only scrub blocks older than this many days
SMART_LOG=1         # run `snapraid smart`
SPINDOWN_DISKS=0    # run `snapraid down` after the other jobs
```

A scrub doesn't run when the sync was blocked, the sync failed, or an earlier required step failed.

### Docker Services

```bash
MANAGE_SERVICES=1
REQUIRE_ALL_SERVICES_PAUSED=1
SERVICES=(sabnzbd sonarr radarr lidarr)
```

With `REQUIRE_ALL_SERVICES_PAUSED=1`, failure to pause any running service stops the run before SnapRAID starts, restores the others, and sends a failure notice.

### Failure Behavior

```bash
FAIL_FAST=1
```

Skips risky downstream work (sync, scrub) after a prerequisite fails. Cleanup, service restoration, logging, and reporting still run.

### Logs, State, and Locks

```bash
LOG_DIR="/var/log/snapraid-helper"     # complete per-run logs
STATE_DIR="/var/lib/snapraid-helper"   # warning counters and SMART baselines
LOCK_DIR="/run/lock/snapraid-helper"   # flock files
LOG_RETENTION_DAYS=90                  # 0 disables pruning
```

Log names combine a config ID, the hostname, and a timestamp, for example `snapraid-1b760fc080-fileserver-20261201-020000.log`. The config ID is the config's name plus a short hash of its full path, so `/etc/snapraid.d/media.conf` and `/opt/archive/media.conf` never collide.

### Capacity Health

```bash
CAPACITY_HEALTH_SOURCE="pool"
MERGERFS_POOL_PATH="/storage"
POOL_USAGE_WARN_PERCENT=85
POOL_USAGE_CRITICAL_PERCENT=95

DISK_USAGE_WARN_PERCENT=85
DISK_USAGE_CRITICAL_PERCENT=95
REPORT_DISK_CAPACITY_WARNINGS=0
```

| `CAPACITY_HEALTH_SOURCE` | Health behavior |
|---|---|
| `disk` | Individual SnapRAID data disks affect health (the script default) |
| `pool` | Only the mergerfs pool affects health **(recommended for mergerfs)** |
| `both` | Either the disks or the pool can affect health |
| `off` | Capacity is shown but never affects health |

With `pool` or `both`, `MERGERFS_POOL_PATH` must be a mountpoint, or the run stops. The pool is measured with `df -Pk`.

`REPORT_DISK_CAPACITY_WARNINGS` only controls whether full branch disks are listed in the report. With `pool` and `REPORT_DISK_CAPACITY_WARNINGS=0`, you get the cleanest report for a mergerfs array where full branches are expected.

Capacity settings only affect report severity. They never authorize or block a sync.

### Temperature

```bash
DISK_TEMP_WARN_C=40       # attention
DISK_TEMP_CRITICAL_C=50   # critical
```

### Scrub Coverage

```bash
SCRUB_AGE_WARN_DAYS=30          # notice
SCRUB_AGE_CRITICAL_DAYS=60      # attention
UNSCRUBBED_WARN_PERCENT=50      # notice
UNSCRUBBED_CRITICAL_PERCENT=80  # attention
```

Despite their names, the `*_CRITICAL_*` scrub settings raise **attention**, not critical. Old scrub coverage isn't a failure by itself. Data errors found by a scrub are always critical.

### SMART Error Counts

```bash
SMART_ERROR_HEALTH_MODE="delta"   # delta | threshold | off
SMART_ERROR_DELTA_WARN_COUNT=1    # delta: warn when a count rises by this much
SMART_ERROR_WARN_COUNT=1          # threshold: warn at or above this count
REPORT_HISTORICAL_SMART_ERRORS=1  # show unchanged non-zero counts as info
```

- `delta` (recommended): warn only when a disk's count increases. The first run records the baseline without warning.
- `threshold`: warn whenever the count is at or above the threshold, so a single old error becomes a permanent warning.
- `off`: show counts without affecting health.

### SMART Failure Probability

```bash
SMART_FP_HEALTH_MODE="failure-only"   # failure-only | warning | off
SMART_FP_WARN_PERCENT=10
SMART_FAILED_FP_PERCENT=100
AGGREGATE_FP_IS_WARNING=0
```

- `failure-only` (recommended): estimates are informational until a disk reaches `SMART_FAILED_FP_PERCENT`, which is critical.
- `warning`: estimates at or above `SMART_FP_WARN_PERCENT` raise attention. (`threshold` is accepted as another name for `warning`.)
- `off`: estimates stay informational, except that a disk at `SMART_FAILED_FP_PERCENT` is still reported as critical.

SnapRAID also reports the probability that at least one disk fails within a year. That number rises naturally with disk count, so it's informational unless you set `AGGREGATE_FP_IS_WARNING=1`.

## Troubleshooting

### A Required Mount Is Rejected

```bash
findmnt --mountpoint /mnt/parity1                  # is it a mountpoint?
findmnt -no SOURCE,UUID --mountpoint /mnt/parity1  # what is mounted there?
```

Compare the output with `REQUIRED_MOUNTS` and `EXPECTED_MOUNT_SOURCES`. If `findmnt --mountpoint` prints nothing, the path isn't a mountpoint. Either the disk didn't mount, or the entry points at a folder inside a mount instead of the mount itself.

### The Profile Is Rejected

```bash
ls -l /etc/snapraid-helper.d/fileserver.env
sudo chown root:root /etc/snapraid-helper.d/fileserver.env
sudo chmod 600 /etc/snapraid-helper.d/fileserver.env
```

### The Profile Failed to Load

```text
ERROR: Profile failed to load cleanly: /etc/snapraid-helper.d/fileserver.env
  /etc/snapraid-helper.d/fileserver.env: line 50: /mnt/disk1: syntax error: operand expected (error token is "/mnt/disk1")
ERROR: Fix the profile above; nothing was run.
```

The indented line is bash's own message, with the line number. Nothing was paused or synced. The most common cause is putting `["/path"]="UUID=…"` entries in `REQUIRED_MOUNTS`. Those belong in `EXPECTED_MOUNT_SOURCES`, which has to be declared as an associative array:

```bash
# Wrong: REQUIRED_MOUNTS is a plain list of paths
REQUIRED_MOUNTS=(
  ["/mnt/disk1"]="UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
)

# Right
declare -A EXPECTED_MOUNT_SOURCES=(
  ["/mnt/disk1"]="UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
)
```

A profile must also load silently. A stray `echo`, or a typo such as `SCRUB_PERCENT =3` (bash reads that as a command), stops the run the same way.

### Full mergerfs Branches Still Turn the Report Orange

```bash
grep -E '^(CAPACITY_HEALTH_SOURCE|MERGERFS_POOL_PATH|REPORT_DISK_CAPACITY_WARNINGS)=' \
  /etc/snapraid-helper.d/fileserver.env
```

You want `CAPACITY_HEALTH_SOURCE="pool"`, the right `MERGERFS_POOL_PATH`, and `REPORT_DISK_CAPACITY_WARNINGS=0`. With `disk` or `both`, individual disks still affect health.

### "Pool is not mounted"

```bash
findmnt --mountpoint /storage
```

The path in `MERGERFS_POOL_PATH` must be the mergerfs mountpoint itself.

### An Old SMART Count Still Makes Every Report Orange

Use `SMART_ERROR_HEALTH_MODE="delta"` and `SMART_FP_HEALTH_MODE="failure-only"`. To deliberately reset the baselines, which discards the history used to spot increases:

```bash
sudo find /var/lib/snapraid-helper -name smart-error-baseline.tsv -delete
```

The next run records a fresh baseline. Don't do this routinely.

### A Container Was Not Restored

The script restores only containers that were running before maintenance, that this run successfully paused, and that are still paused at the end. Check the terminal output or the journal for the pause and restore messages.

### The Report Says Scrub Was Not Run

Possible causes: `SCRUB_PERCENT=0`, the sync was blocked, the sync failed, or a prerequisite failed. The protection status section and the full log say which.

### Healthchecks Reports a Failure but the Script Exited 0

That's `HEALTH_WARNINGS_FAIL_HEALTHCHECK=1` working as intended. The automation succeeded, but array health crossed an attention threshold. The email says which.

## Final Thoughts

This script is intentionally verbose. SnapRAID maintenance is not where I want a short, clever shell script that hides important assumptions. I want to know:

- Which config ran
- Whether every required filesystem was mounted, and was the right one
- Which Docker services were paused, and whether they were restored
- Whether parity is current
- Why a sync was allowed or blocked
- Whether the scrub completed and found any data errors
- Which disks had new SMART error increases, failure findings, or temperature warnings
- Whether a disk or the pool crossed the capacity policy
- Where the full log was saved

The orchestrator/worker design is the most important architectural piece. The parent process manages shared host-level resources, and each array runs in a clean worker process with isolated logs, locks, warning state, Healthchecks settings, and report data.

Start conservatively. Run the preflight. Test manually. Most importantly, configure mount validation so a missing disk can't quietly become a much larger problem. I hope this script works well for you.
