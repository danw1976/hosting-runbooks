### [INCIDENT / POSTMORTEM] Apache worker exhaustion with PHP-FPM pool saturation (Linux / cPanel EasyApache)

- **Date / Impact:** 2026-12-08 01:23–01:27 UTC; intermittent web-request failures or latency are consistent with the worker-limit errors. Apache and MariaDB were running during later triage, and PHP-FPM was confirmed running after remediation. The transcript does not establish a data loss or confirmed security compromise; absence of proof is not proof of absence.
- **Component Stack:** Linux; distribution and kernel version not recorded. cPanel EasyApache; Apache 2.4.71, OpenSSL 3.5.9, mod_http2; MariaDB 10.11.20; cPanel EA PHP 8.3 PHP-FPM. Apache configuration showed ServerLimit 72 and MaxRequestWorkers 450. The affected PHP-FPM pool was configured with pm.max_children 28.

1. PROBLEM & DETECTED STATE
- **Observed Symptoms:** Apache logged AH10159, “server is within MinSpareThreads of MaxRequestWorkers,” at 01:26:53 UTC and AH00484, “server reached MaxRequestWorkers setting,” at 01:26:57 UTC. Apache logged AH01075 FastCGI dispatch timeouts, AH01067 failed FastCGI headers, and connection resets by peer. PHP-FPM repeatedly logged “server reached max_children setting (28),” including at 01:26:36 UTC and again at 09:29:17 UTC. `php-fpm.service` was not found; the cPanel EA unit was `ea-php83-php-fpm.service`. The initial `systemctl restart` failed because the FPM configuration required a `slowlog` when `request_slowlog_timeout` was set. No OOM kill was found in the queried kernel interval.
- **Initial Triage:** `uptime` showed load averages of 18.30, 7.52, and 3.36. Apache was active with 276 tasks; its reported service memory was 79.6 MB (291.5 MB peak). MariaDB 10.11.20 was active, using 585.3 MB (1.1 GB peak). `df -h` showed `/` at 93% (92 GB used of 99 GB, 7.5 GB available); inode use was 7%. `journalctl -k` for 01:15–01:45 UTC returned no entries, and the OOM grep of `/var/log/messages` returned none. No `top` output was captured. An Apache access-log check found 66 requests from one source in the 01:23–01:24 UTC interval; the sample included probes for application and unrelated service paths. A later check found slow PHP-FPM pool warnings recurring over multiple days. The investigation also found substantial account storage use, including a 13 GB backup directory, but that does not establish a causal link to the worker exhaustion.

2. ROOT CAUSE ANALYSIS (RCA)
- **Failure Mechanism:** Apache exhausted its configured request-worker capacity while PHP work was slow or unable to complete promptly. Independently, the PHP-FPM pool reached its 28-child ceiling repeatedly, constraining PHP request throughput and producing FastCGI timeouts/resets. The observed probe burst and slow-request/cloner references are plausible contributors, not proven root causes for every stalled request. Apache and PHP-FPM limits should not be raised blindly: aggregate worker and child concurrency must be sized against measured per-process memory and available RAM. Disk use had grown substantially and was near a warning threshold, but the transcript contains no evidence that disk exhaustion initiated the incident.
- **Evidence:** Apache error-log timestamps include AH10159 at 2026-12-08 01:26:53 UTC and AH00484 at 01:26:57 UTC. The PHP-FPM error log reports pm.max_children=28 at 01:26:36 UTC and repeatedly from 2026-12-06 through 2026-12-08. The same Apache log contains FastCGI timeout/reset messages, including a timeout around 01:24:30 UTC associated with a cloner path. The access-log sample for the earlier burst contains 66 requests from one redacted source during 01:23–01:24 UTC, including successful 200 responses as well as redirects and missing-path responses. PHP-FPM configuration inspection showed a pool maximum of 28 children. At 09:29 UTC, Apache was still active and MariaDB was accepting requests; after the corrected FPM configuration, the EA PHP-FPM unit reported “Ready to handle connections.” No kernel OOM evidence was returned for the specified query window. The root filesystem was 93% full at initial triage, and a separate usage check found 74 GB under the affected account, including a 13 GB backup; these are capacity risks rather than proven incident triggers.

3. RESOLUTION & EXECUTION
- **Direct Intervention:** Added a 30-second PHP-FPM request-termination timeout and a five-second slow-request threshold in cPanel userdata, then rebuilt the generated PHP-FPM configuration. The first rebuild applied the settings but the FPM restart failed validation because `slowlog` was missing. Added a slow-log path, rebuilt again, and started EA PHP 8.3 FPM. This added request bounds and diagnostic visibility; it did not prove that the underlying slow application workload or concurrency imbalance was eliminated.
- **Command Execution:**
  ```bash
  cat <<'EOF' >> /var/cpanel/userdata/<account>/<domain>
  request_terminate_timeout: 30s
  request_slowlog_timeout: 5s
  EOF
  /scripts/php_fpm_config --rebuild
  /opt/cpanel/ea-php83/root/usr/sbin/php-fpm -t
  echo 'slowlog: /opt/cpanel/ea-php83/root/usr/var/log/php-fpm/slow.log' >> /var/cpanel/userdata/<account>/<domain>
  /scripts/php_fpm_config --rebuild
  systemctl start ea-php83-php-fpm
  systemctl status ea-php83-php-fpm --no-pager
  ```
  The first FPM start/restart attempt failed with `'slowlog' must be specified for use with 'request_slowlog_timeout'`. Adding `slowlog` resolved the configuration validation failure.
- **Verification:** `systemctl status ea-php83-php-fpm` showed the unit active and “Ready to handle connections,” with a 42.3 MB current and 120.3 MB peak service memory at the time of the status check. The remediation transcript does not show a subsequent Apache worker-limit check, a sustained error-rate comparison, or a repeat load test, so full resolution and long-term stability were not demonstrated.

4. RELIABILITY & PREVENTION (SRE / SysAdmin Focus)
- **Toil Assessment:** Approximately 30–60 minutes of manual triage is a reasonable estimate from the recorded investigation, configuration rebuild, failed validation, correction, and verification; actual operator time was not recorded. Friction included checking the generic `php-fpm.service` name instead of the cPanel EA unit and needing a second rebuild after the missing slow-log setting.
- **Preventative Recommendation:** Alert on Apache AH00484/AH10159 and PHP-FPM “reached max_children” events, and track PHP-FPM active/idle children, listen-queue depth, request duration, and slow-log samples. Identify and fix slow application/plugin requests; rate-limit or challenge abusive probe bursts at the appropriate WAF layer. Keep Apache MaxRequestWorkers and aggregate PHP-FPM children within a measured memory budget; tune only after measuring worker RSS, concurrency, and available memory. Retain the request timeout and slow log in cPanel-managed userdata so rebuilds preserve them, validate with `php-fpm -t`, then verify the correct EA unit. Alert on filesystem usage at 80% and 90%; review the growing home, logs, temporary analytics, quarantine, and backup storage with retention controls before deleting anything. Add a post-change check for Apache capacity, PHP-FPM pool saturation, HTTP error rates, and disk headroom.

### Reusable One-Liners for Rapid Triage
1. `date -u; uptime; free -h; df -hP /; df -iP /`
2. `grep -hE 'AH10159|AH00484|AH01067|AH01075' /etc/apache2/logs/error_log | tail -n 40`
3. `grep -hE 'server reached max_children setting' /opt/cpanel/ea-php*/root/usr/var/log/php-fpm/error.log 2>/dev/null | tail -n 40`
4. `systemctl show httpd mariadb ea-php83-php-fpm -p ActiveState -p SubState -p MainPID -p MemoryCurrent -p MemoryPeak -p TasksCurrent -p TasksMax --no-pager`
5. `journalctl -k --since '24 hours ago' --no-pager | grep -iE 'oom|out of memory|killed process' | tail -n 30`

---

### Standalone Read-Only Triage Script (`webserver-worker-saturation-triage.sh`)

```bash
#!/usr/bin/env bash
set -uo pipefail

SINCE="${1:-24 hours ago}"
section() { printf '\n===== %s =====\n' "$1"; }
have() { command -v "$1" >/dev/null 2>&1; }

section 'Timestamp and load'
date -u 2>/dev/null || true
uptime 2>/dev/null || true
if have free; then free -h; fi
if [[ -r /proc/pressure/memory ]]; then
  printf '%s\n' 'Memory pressure:'
  cat /proc/pressure/memory
fi

section 'Filesystem and inode headroom'
df -hP / /var /home 2>/dev/null || df -hP /
df -iP / /var /home 2>/dev/null || df -iP /

section 'Service state and systemd resource limits'
for unit in httpd mariadb; do
  if systemctl cat "$unit" >/dev/null 2>&1; then
    printf '%s: ' "$unit"
    systemctl show "$unit" -p ActiveState -p SubState -p MainPID \
      -p MemoryCurrent -p MemoryPeak -p MemoryMax \
      -p TasksCurrent -p TasksMax --value 2>/dev/null | paste -sd ' ' -
  else
    printf '%s: unit unavailable\n' "$unit"
  fi
done
for unit in /usr/lib/systemd/system/ea-php*-php-fpm.service; do
  [[ -e "$unit" ]] || continue
  name="$(basename "$unit" | sed -E 's/^ea-php[0-9]+/ea-phpX/')"
  printf '%s: ' "$name"
  systemctl show "$name" -p ActiveState -p SubState -p MainPID \
    -p MemoryCurrent -p MemoryPeak -p MemoryMax \
    -p TasksCurrent -p TasksMax --value 2>/dev/null | paste -sd ' ' -
done

section 'Process counts and largest resident processes'
printf 'httpd process count: '
pgrep -c httpd 2>/dev/null || printf 'unavailable\n'
if have ps; then
  ps -eo pid,comm,rss,pcpu --sort=-rss 2>/dev/null | head -n 12
fi

section 'Apache capacity settings'
if [[ -r /etc/apache2/conf/httpd.conf ]]; then
  grep -hE '^[[:space:]]*(ServerLimit|MaxRequestWorkers|ThreadsPerChild|MinSpareThreads|MaxSpareThreads|MaxConnectionsPerChild)[[:space:]]' \
    /etc/apache2/conf/httpd.conf 2>/dev/null || true
fi
if [[ -d /etc/apache2/conf.d ]]; then
  grep -hRE '^[[:space:]]*(ServerLimit|MaxRequestWorkers|ThreadsPerChild|MinSpareThreads|MaxSpareThreads|MaxConnectionsPerChild)[[:space:]]' \
    /etc/apache2/conf.d 2>/dev/null | sort -u || true
fi
if have apachectl; then
  if apachectl -t >/dev/null 2>&1; then
    printf '%s\n' 'Apache config syntax: OK'
  else
    printf '%s\n' 'Apache config syntax: FAILED (details suppressed)'
  fi
fi

section 'PHP-FPM pool limits (pool names and file paths suppressed)'
shopt -s nullglob
pool_files=(/opt/cpanel/ea-php*/root/etc/php-fpm.d/*.conf)
if ((${#pool_files[@]} == 0)); then
  printf '%s\n' 'No cPanel EA PHP-FPM pool files found.'
else
  index=0
  for file in "${pool_files[@]}"; do
    ((index += 1))
    printf 'Pool configuration %d:\n' "$index"
    awk '
      /^[[:space:]]*(pm[.]max_children|pm[.]start_servers|pm[.]min_spare_servers|pm[.]max_spare_servers|pm[.]max_requests|request_terminate_timeout|request_slowlog_timeout|slowlog)[[:space:]]*=/ {
        if ($0 ~ /^[[:space:]]*slowlog[[:space:]]*=/) print "  slowlog = [configured]";
        else print "  " $0;
      }
    ' "$file" 2>/dev/null || true
  done
fi

section 'PHP-FPM configuration validation (details suppressed)'
for binary in /opt/cpanel/ea-php*/root/usr/sbin/php-fpm; do
  [[ -x "$binary" ]] || continue
  version="$(printf '%s' "$binary" | sed -E 's#^.*/ea-php([0-9]+)/.*#ea-php\1#')"
  if "$binary" -t >/dev/null 2>&1; then
    printf '%s: config test OK\n' "$version"
  else
    printf '%s: config test FAILED (details suppressed)\n' "$version"
  fi
done

section 'PHP-FPM socket count'
for dir in /opt/cpanel/ea-php*/root/usr/var/run/php-fpm; do
  [[ -d "$dir" ]] || continue
  count="$(find "$dir" -maxdepth 1 -type s 2>/dev/null | wc -l)"
  printf 'EA PHP-FPM socket directory: %s socket(s)\n' "$count"
done

section 'Recent Apache worker and FastCGI event summaries'
if [[ -r /etc/apache2/logs/error_log ]]; then
  awk '
    /AH10159/ {print $1, $2, "Apache near MaxRequestWorkers (AH10159)"; next}
    /AH00484/ {print $1, $2, "Apache reached MaxRequestWorkers (AH00484)"; next}
    /AH01067/ {print $1, $2, "FastCGI header read failure (AH01067)"; next}
    /AH01075/ {print $1, $2, "FastCGI dispatch error or timeout (AH01075)"; next}
  ' /etc/apache2/logs/error_log | tail -n 40
else
  printf '%s\n' 'Apache error log not readable at the standard path.'
fi

section 'Recent PHP-FPM max_children event summaries'
for logfile in /opt/cpanel/ea-php*/root/usr/var/log/php-fpm/error.log; do
  [[ -r "$logfile" ]] || continue
  awk -F'[][]' '/server reached max_children setting/ {print $2, "PHP-FPM pool reached max_children"}' \
    "$logfile" 2>/dev/null | tail -n 40
done

section 'Kernel OOM summaries'
if have journalctl; then
  journalctl -k --since "$SINCE" --no-pager 2>/dev/null | awk '
    tolower($0) ~ /oom-killer|out of memory|killed process/ {
      print $1, $2, $3, "kernel OOM or memory-kill event"
    }
  ' | tail -n 30
fi

section 'cPanel service-check summaries'
if [[ -r /var/log/chkservd.log ]]; then
  printf 'Recent log lines mentioning worker, OOM, or disk warnings: '
  grep -icE 'OOM Event|OOM check|Disk check|status:warn' /var/log/chkservd.log 2>/dev/null || true
fi

printf '\nRead-only triage complete. Log summaries intentionally omit hostnames, pool names, paths, and client addresses.\n'
```

Usage examples:

```bash
bash webserver-worker-saturation-triage.sh
bash webserver-worker-saturation-triage.sh '2026-12-08 01:00:00'
```