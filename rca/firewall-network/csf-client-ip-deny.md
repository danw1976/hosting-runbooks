### [INCIDENT / POSTMORTEM] Client address blocked by CSF firewall (RHEL 8.10 / cPanel)

- **Date / Impact:** 2026-12-07, investigated during the 10:15–10:46 UTC terminal session; access issue was limited to the client address under investigation. The site served successful HTTP 200 responses in the captured access logs. No broad outage or compromise is demonstrated; other services are not shown to have been affected.
- **Component Stack:** RHEL 8.10 family, kernel 4.18.0-553.184.1.el8_10.x86_64; cPanel; EA-PHP 8.5; Nginx and Apache logs present. Database version was not observed.

1. PROBLEM & DETECTED STATE
- **Observed Symptoms:** CSF showed a `DENYIN` rule matching the queried client address, with 2,829 packets. Access logs include repeated HTTP 403 responses for a WordPress REST endpoint, as well as HTTP 200 responses for site pages and assets. No PHP-FPM socket failure, HTTP 5xx incident, OOM kill, or failed systemd state is evidenced in the supplied transcript.
- **Initial Triage:** A `sar` sample for 09:30 reports 4 CPUs, 81.01% CPU idle, load averages of 0.92/1.34/1.41, and zero blocked tasks. It reports 96.28% memory used but 9,634,400 KB available, so the sample alone does not establish memory pressure or exhaustion. PHP-FPM logs show pool children exiting with code 0 after roughly 327–588 seconds and replacement children starting. The pool configuration showed `pm = ondemand`, `pm.max_children = 15`, and `pm.max_requests = 100`. The transcript does not include usable `top`, `df`, `dmesg`, or `systemctl` results; those states cannot be asserted. An LFD htpasswd failure record for the queried address was found in a CSF configuration listing, but its timestamp is November 3, not December 7.

2. ROOT CAUSE ANALYSIS (RCA)
- **Failure Mechanism:** The queried client address was present in CSF's inbound deny chain, so firewall policy could reject its traffic before it reached the web server. The administrator removed that deny rule and added the address to the CSF allowlist. The transcript does not prove when or why the deny rule was added, nor that the older htpasswd record caused the December 7 access failure. The PHP-FPM worker recycling shown is consistent with normal child exits and replacement; no FPM error or socket failure is shown.
- **Evidence:** The CSF lookup returned a `DENYIN` rule with 2,829 packets. A separate LFD record reported five failed htpasswd web logins in 3,600 seconds, dated November 3, 2026. At 09:25, access logs show successful page and asset responses, including HTTP 200. PHP-FPM log entries on December 6 and 7 report `exited with code 0` followed by `child ... started`; no error-level FPM entry is shown in the inspected tail. The sar sample is for 09:30 and is not a contemporaneous per-process memory snapshot.

3. RESOLUTION & EXECUTION
- **Direct Intervention:** Removed the matching CSF deny rule and added the same client address to the firewall allowlist with an administrative reason. This is a security-sensitive exception and should be retained only if the address is verified as authorized and controlled.
- **Command Execution:** The transcript executed the following commands; the address is intentionally redacted here:

  ```bash
  csf -dr <REDACTED_CLIENT_IP>
  csf -a <REDACTED_CLIENT_IP> "Authorized QA/office address"
  ```

- **Verification:** The terminal output confirmed removal of the DROP rules and addition of ACCEPT rules. The captured access logs contain successful HTTP 200 responses, but the transcript does not show a post-change client retest or a fresh CSF lookup. Confirm access from the authorized client and verify the active firewall rule before closing the incident.

4. RELIABILITY & PREVENTION (SRE / SysAdmin Focus)
- **Toil Assessment:** Approximately 30 minutes of recorded interactive investigation. Operational friction included broad log searches and incomplete host-resource/service snapshots, which limited proof of the incident's exact start time and cause.
- **Preventative Recommendation:** Alert on CSF/LFD deny events and record the triggering source, rule, timestamp, and reason. Before allowlisting, verify the address through an approved client contact and check for existing CSF state with `csf -g`. Prefer a narrowly scoped, time-bounded exception where supported; document owner, expiry, and approval, and review persistent allowlists regularly. For future incidents, capture `free -h`, `df -h`, `top`, `systemctl status`, `journalctl`, and kernel OOM events at the incident timestamp. Do not raise PHP-FPM limits based on this transcript: the observed pool exits are normal-code exits, and the available-memory sample does not prove exhaustion.

### Reusable One-Liners for Rapid Triage
1. `csf -g "<CLIENT_IP>"`
2. `grep -E 'DENYIN|htpasswd|<CLIENT_IP>' /etc/csf/csf.deny /var/log/lfd.log 2>/dev/null | tail -n 60`
3. `free -h; uptime; ps -eo pid,ppid,user,rss,etime,cmd --sort=-rss | head -n 20`
4. `systemctl --no-pager --full status nginx httpd ea-php85-php-fpm 2>&1; journalctl -u nginx -u httpd -u ea-php85-php-fpm --since '-2 hours' --no-pager | tail -n 120`
5. `grep -hE 'DENYIN|failed web page login|htpasswd' /var/log/lfd.log /etc/csf/csf.deny 2>/dev/null | tail -n 80`

---

### Standalone Read-Only Triage Script (`csf-client-ip-deny-triage.sh`)

```bash
#!/usr/bin/env bash
set -uo pipefail

# Read-only CSF, service, resource, log, and PHP-FPM configuration checks.
# Optional first argument: client address to inspect with `csf -g`.
TARGET_IP="${1:-}"

section() { printf '\\n==== %s ====\\n' "$1"; }
show_file_tail() {
  local file="$1" lines="${2:-80}"
  if [[ -r "$file" ]]; then
    printf '\\n--- %s (last %s lines) ---\\n' "$file" "$lines"
    tail -n "$lines" "$file" 2>/dev/null || true
  fi
}

section 'Timestamp and host'
date -Is 2>/dev/null || date
hostnamectl --static 2>/dev/null || hostname
uname -a
[[ -r /etc/redhat-release ]] && cat /etc/redhat-release

section 'Resources and kernel pressure'
free -h 2>&1 || true
uptime 2>&1 || true
df -h 2>&1 || true
ps -eo pid,ppid,user,rss,etime,cmd --sort=-rss 2>/dev/null | head -n 20 || true
if command -v vmstat >/dev/null 2>&1; then vmstat 1 2 2>&1 || true; fi
if command -v dmesg >/dev/null 2>&1; then
  dmesg -T 2>/dev/null | grep -iE 'out of memory|oom-kill|killed process|memory cgroup' | tail -n 60 || true
fi
journalctl -k --since '-6 hours' --no-pager 2>/dev/null \\
  | grep -iE 'out of memory|oom-kill|killed process|memory cgroup' | tail -n 60 || true

section 'Relevant service states'
for unit in nginx httpd ea-php85-php-fpm ea-php84-php-fpm mariadb mysql; do
  if systemctl list-unit-files "${unit}.service" --no-legend 2>/dev/null | grep -q .; then
    systemctl --no-pager --full status "${unit}.service" 2>&1 | head -n 35 || true
  fi
done
systemctl list-units --all --type=service --no-legend 2>/dev/null \\
  | grep -iE 'nginx|httpd|php.*fpm|mariadb|mysql' | head -n 80 || true

section 'Recent service journal errors'
for unit in nginx httpd ea-php85-php-fpm mariadb mysql; do
  journalctl -u "$unit" --since '-6 hours' --no-pager 2>/dev/null \\
    | grep -iE 'error|failed|timeout|socket|oom|killed|denied' | tail -n 50 || true
done

section 'CSF and LFD evidence'
if [[ -n "$TARGET_IP" ]] && command -v csf >/dev/null 2>&1; then
  csf -g "$TARGET_IP" 2>&1 || true
else
  printf 'No address supplied or CSF command unavailable; address-specific lookup skipped.\\n'
fi
for file in /etc/csf/csf.deny /etc/csf/csf.allow /var/log/lfd.log; do
  show_file_tail "$file" 100
done

section 'PHP-FPM configuration and logs'
for dir in /opt/cpanel/ea-php*/root/etc/php-fpm.d; do
  [[ -d "$dir" ]] || continue
  find "$dir" -maxdepth 1 -type f -name '*.conf' -print 2>/dev/null
  grep -hniE '^\\s*(pm\\s*=|pm\\.(max_children|max_requests|process_idle_timeout|min_spare_servers|max_spare_servers|start_servers)\\s*=|listen\\s*=|user\\s*=|group\\s*=)' \\
    "$dir"/*.conf 2>/dev/null | head -n 200 || true
done
for file in /opt/cpanel/ea-php85/root/usr/var/log/php-fpm/error.log \\
            /opt/cpanel/ea-php84/root/usr/var/log/php-fpm/error.log; do
  show_file_tail "$file" 120
done

section 'Recent web error log lines'
for file in /var/log/nginx/error.log /usr/local/apache/logs/error_log; do
  if [[ -r "$file" ]]; then
    printf '\\n--- %s ---\\n' "$file"
    grep -iE 'error|failed|timeout|upstream|connect\(\).*failed|prematurely closed' "$file" \\
      | tail -n 80 || true
  fi
done

section 'Database slow-log locations'
for file in /var/log/mysql/slow.log /var/log/mariadb/slow.log; do
  show_file_tail "$file" 80
done

section 'Completed'
printf 'Diagnostics are read-only; no firewall, service, or configuration changes were made.\\n'
```

Usage examples:

```bash
sudo bash csf-client-ip-deny-triage.sh
sudo bash csf-client-ip-deny-triage.sh '<CLIENT_IP>'
```