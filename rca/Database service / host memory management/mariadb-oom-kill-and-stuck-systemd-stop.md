## Incident summary
MariaDB became unavailable because its process was repeatedly killed by the Linux global out-of-memory (OOM) killer. The database service then remained in a systemd `deactivating (stop-sigterm)` state, and further starts failed while processes were still present in its cgroup. After the stale MariaDB process was forcefully stopped, cPanel's `/scripts/restartsrv_mysql` successfully restarted the service.

## Evidence
- `dmesg` records multiple OOM events ending in `Out of memory: Killed process ... (mariadbd)`.
- The host has about 16 GiB RAM and reports no configured swap.
- The MariaDB error log reports `innodb_buffer_pool_size=4096m` and `innodb_buffer_pool_size_max=8388614m`; the latter is unusually large and warrants configuration review. The evidence does not prove it was the sole cause of memory exhaustion.
- The error log reports `wp_options` and `wp_postmeta` in `i2680188_wp2` as crashed, consistent with possible table damage after an abrupt database termination.
- MariaDB is now running after `/scripts/restartsrv_mysql` completed successfully.

## Recommended follow-up
1. Check MariaDB's effective configuration and identify where the unusually large buffer-pool maximum is set. Correct or remove it if unintended, and size memory settings for the host's total workload rather than allocating nearly all RAM to MariaDB.
2. Consider adding appropriately sized swap as a safety margin, while treating it as protection against brief pressure rather than a substitute for sound memory sizing.
3. Confirm MariaDB remains healthy and inspect memory use and kernel logs for further OOM events.
4. Back up the affected database before attempting repairs. Confirm the affected tables' engine, then use the appropriate repair procedure; `mariadb-check --auto-repair` is suitable for repairable table types such as MyISAM, but does not repair InnoDB corruption.