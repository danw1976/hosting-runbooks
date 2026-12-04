### [INCIDENT / POSTMORTEM] PHP-FPM Per-Pool Worker Saturation (RHEL 9.8 Family / cPanel)

- **Date / Impact:** 2026-12-03 04:08–05:26 UTC, with investigation recorded 10:23–10:41 UTC | Two PHP-FPM pool-capacity warnings indicate that requests could have queued or slowed for those pools. Customer impact is not quantified; a site-wide outage is not established. Available security logs show blocked probes and authentication attempts, with no evidence of compromise. Database and mail impact were not established.
- **Component Stack:** Linux 5.14.0-687.65.1.el9_8.x86_64 on a RHEL 9.8-compatible x86_64 system; cPanel/WHM (build not shown); Apache using proxy_fcgi and NGINX (versions not shown); EasyApache PHP-FPM 8.2 and 8.3. Database product/version was not observed.

1. PROBLEM & DETECTED STATE
- **Observed Symptoms:** PHP-FPM reported `server reached max_children setting (10)` at 2026-12-03 04:08:25 for one pool and `(5)` at 05:25:56 for another. No FPM socket error or systemd failure state was shown. Apache also recorded `AH01071: Got error 'Primary script unknown'`, including on Dec 3; this is a separate script-resolution/routing symptom and does not by itself indicate worker saturation. The OOM search against `/var/log/messages` returned no matches.
- **Initial Triage:** Historical `sar -r` data for Dec 1 reports average memory use of 16.54% (619,223 KB used) and average available memory of 2,677,513 KB; `sar -q` reports average load of 0.14/0.12/0.09 on 2 CPUs and zero blocked tasks. A transient Dec 1 04:40 sample showed load 5.51 and 271.82 transactions/s, but it is not contemporaneous with the Dec 3 FPM warnings and cannot establish their cause. The transcript does not show `top`, `df`, `dmesg`, or `systemctl` results, so current process RSS, filesystem capacity, kernel OOM state, and service states remain unverified. Apache's error log contains repeated `AH01071` records; PHP-FPM logs contain the two explicit pool-limit warnings. No request-level trace or FPM status snapshot was collected.

2. ROOT CAUSE ANALYSIS (RCA)
- **Failure Mechanism:** Each PHP-FPM pool accepts work only up to its configured `pm.max_children` count. The warnings establish that the affected pools reached their respective limits; requests arriving while all children were occupied could wait for a child to become available and experience added latency or timeouts. The evidence does not identify whether long-running application work, concurrency bursts, or another factor kept the children busy. Host-wide memory exhaustion is not demonstrated by the historical sar sample, but that sample predates the incident and is not a substitute for contemporaneous measurements.
- **Evidence:** At 2026-12-03 04:08:25, pool capacity 10 was reached; at 05:25:56, pool capacity 5 was reached. The warning lines supplied no worker PID, RSS, queue depth, or request duration. Other PHP-FPM log entries show child exit/start notices, but those notices alone do not establish abnormal termination or request duration. Apache logged `AH01071` at 2026-12-03 09:46:45 under PID 1537818; it is a distinct script-resolution error, not causal proof for the earlier pool warnings. The OOM grep produced no output. No contemporaneous `top`, `df`, `dmesg`, or service-state output was captured.

3. RESOLUTION & EXECUTION
- **Direct Intervention:** No remediation or configuration change is documented in the transcript. The investigation identified pool saturation but did not establish that service restoration was needed or occurred.
- **Command Execution:** No remediation commands were executed. The transcript contains diagnostic commands only, including `sar`, searches of system and service logs, and file inspection. Do not treat those investigative commands as a fix.
- **Verification:** Restoration was not demonstrated. No post-change pool status, HTTP health check, queue/latency measurement, or systemd service verification was recorded. The PHP-FPM warnings prove the limit was reached at the listed times; they do not establish whether the condition persisted afterward.

4. RELIABILITY & PREVENTION (SRE / SysAdmin Focus)
- **Toil Assessment:** The recorded investigation took approximately 18 minutes, from 10:23 to 10:41 UTC, excluding the substantial manual effort represented by the transcript. Repeated, broad log greps and cron-log output made it difficult to isolate the relevant FPM warnings and correlate them with actual request behavior.
- **Preventative Recommendation:** Enable an access-restricted FPM status endpoint and pool-specific slow logging; alert on `server reached max_children setting` and sustained `listen queue`/`max listen queue` growth. Measure p95 worker RSS under representative load and size each pool's `pm.max_children` from the memory budget remaining after OS, web, database, and other services, while also respecting CPU and aggregate pool concurrency. Do not blindly increase limits: the host was reported as having 2 CPUs, and all pools' configured ceilings must be considered together. Review long-running endpoints and upstream dependencies; set suitable application and proxy timeouts. Confirm that static assets are served as static files rather than routed through PHP-FPM. Capture contemporaneous `free`, `df`, `systemctl`, kernel OOM, and per-pool status data during future events.

### Reusable One-Liners for Rapid Triage
1. Find PHP-FPM pool-capacity warnings while suppressing pool identifiers: `grep -hE 'server reached max_children setting|pool .* seems busy' /opt/cpanel/ea-php*/root/usr/var/log/php-fpm/error.log 2>/dev/null | sed -E 's/\[pool [^]]+\]/[pool redacted]/g' | tail -n 40`
2. Check installed cPanel PHP-FPM service states without dumping full service descriptions: `for u in $(systemctl list-unit-files --type=service --no-legend 'ea-php*-php-fpm.service' 2>/dev/null | awk '{print $1}'); do systemctl show "$u" -p ActiveState -p SubState -p MainPID -p NRestarts --no-pager; done`
3. Check current host memory, load, disk capacity, and PHP-FPM process RSS without printing process owners or command arguments: `free -h; uptime; df -hP; ps -eo pid=,rss=,comm= | awk '$3 ~ /^php-fpm/ {printf "pid=%s rss_kb=%s comm=%s\n",$1,$2,$3}'`
4. Count OOM evidence and key Apache proxy/worker-limit errors without printing client addresses or referers: `printf 'kernel_oom_matches='; (journalctl -k --since '24 hours ago' --no-pager -o cat 2>/dev/null | grep -ciE 'out of memory|oom-kill|killed process' || true); printf 'apache_proxy_or_worker_limit_matches='; (grep -hEc 'AH01071|MaxRequestWorkers|server reached' /etc/apache2/logs/error_log 2>/dev/null | awk '{s+=$1} END{print s+0}')`
5. Inspect FPM capacity and diagnostic directives without printing pool names or configuration-file paths: `grep -hE '^[[:space:]]*(pm([.]max_children|[.]max_requests)?|request_terminate_timeout|request_slowlog_timeout|slowlog)[[:space:]]*=' /opt/cpanel/ea-php*/root/etc/php-fpm.d/*.conf 2>/dev/null | sed -E 's/[[:space:]]+/ /g'`

---

### Standalone Read-Only Triage Script (`php-fpm-triage.sh`)

```bash
#!/usr/bin/env bash
set -uo pipefail
export LC_ALL=C

SINCE="${SINCE:-24 hours ago}"

section() { printf '\n=== %s ===\n' "$1"; }

section 'System and resources'
printf 'time: '; date -Is 2>/dev/null || date
printf 'kernel: '; uname -sr 2>/dev/null || true
printf 'load: '; uptime 2>/dev/null || true
free -h 2>/dev/null || true
df -hP 2>/dev/null || true

section 'PHP versions observed on disk'
shopt -s nullglob
php_bins=(/opt/cpanel/ea-php*/root/usr/bin/php)
if ((${#php_bins[@]})); then
    for bin in "${php_bins[@]}"; do
        "$bin" -v 2>/dev/null | head -n 1 || true
    done
else
    printf 'No EasyApache PHP CLI binaries found at the standard cPanel path.\n'
fi

section 'PHP-FPM service states and resource limits'
units=(httpd.service nginx.service)
while IFS= read -r unit; do
    [[ -n "$unit" ]] && units+=("$unit")
done < <(systemctl list-unit-files --type=service --no-legend 'ea-php*-php-fpm.service' 2>/dev/null | awk '{print $1}')

for unit in "${units[@]}"; do
    if systemctl list-unit-files "$unit" --no-legend 2>/dev/null | grep -q .; then
        printf '%s: ' "$unit"
        systemctl show "$unit" -p ActiveState -p SubState -p MainPID -p NRestarts -p MemoryCurrent -p MemoryMax -p TasksCurrent -p TasksMax --no-pager 2>/dev/null | tr '\n' ' '
        printf '\n'
    fi
done

section 'PHP-FPM pool capacity and diagnostic settings'
configs=(/opt/cpanel/ea-php*/root/etc/php-fpm.d/*.conf)
if ((${#configs[@]})); then
    grep -hE '^[[:space:]]*(pm([.]max_children|[.]max_requests)?|request_terminate_timeout|request_slowlog_timeout|slowlog)[[:space:]]*=' "${configs[@]}" 2>/dev/null | sed -E 's/[[:space:]]+/ /g' || true
else
    printf 'No pool configuration files found at the standard cPanel path.\n'
fi

section 'PHP-FPM saturation and slow-request log evidence'
logs=(/opt/cpanel/ea-php*/root/usr/var/log/php-fpm/error.log)
found=0
if ((${#logs[@]})); then
    for log in "${logs[@]}"; do
        [[ -r "$log" ]] || continue
        matches=$(grep -E 'server reached max_children setting|seems busy|slow request' "$log" 2>/dev/null | tail -n 30 || true)
        if [[ -n "$matches" ]]; then
            found=1
            printf '%s\n' "$matches" | sed -E 's/\[pool [^]]+\]/[pool redacted]/g; s/child [0-9]+/child PID/g'
        fi
    done
fi
((found)) || printf 'No matching pool saturation or slow-request entries found in readable standard FPM error logs.\n'

section 'Current PHP-FPM process RSS (no owner or arguments)'
ps -eo pid=,rss=,comm= 2>/dev/null | awk '$3 ~ /^php-fpm/ {printf "pid=%s rss_kb=%s comm=%s\n",$1,$2,$3}' || true

section 'Apache proxy and worker-limit error counts'
APACHE_LOG=/etc/apache2/logs/error_log
if [[ -r "$APACHE_LOG" ]]; then
    printf 'AH01071 Primary script unknown count: '
    (grep -c 'AH01071: Got error' "$APACHE_LOG" 2>/dev/null || true)
    printf 'Apache worker-limit message count: '
    (grep -ciE 'MaxRequestWorkers|server reached.*worker' "$APACHE_LOG" 2>/dev/null || true)
else
    printf 'Standard Apache error log is not readable at %s.\n' "$APACHE_LOG"
fi

section 'Kernel OOM evidence since requested window'
if command -v journalctl >/dev/null 2>&1; then
    count=$(journalctl -k --since "$SINCE" --no-pager -o cat 2>/dev/null | grep -ciE 'out of memory|oom-kill|killed process' || true)
    printf 'matching kernel log lines since %s: %s\n' "$SINCE" "$count"
else
    printf 'journalctl unavailable; kernel OOM count not collected.\n'
fi

section 'Read-only check complete'
printf 'No files or service configuration were modified. Review raw logs locally under approved access controls if deeper correlation is required.\n'
```

Usage examples:

- `sudo bash ./php-fpm-triage.sh`
- `sudo env SINCE='2026-12-03 00:00:00' bash ./php-fpm-triage.sh`