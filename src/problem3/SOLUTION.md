## Initial check — Find the cause of space usage
- Before troubleshooting, we need to find the cause of the 99% disk usage issue. This can be checked using the following commands:

```
df -h

du -sh /* 2>/dev/null | sort -rh | head -20

du -sh /var/* | sort -rh | head -10
du -sh /var/log/* | sort -rh | head -10
```

## Check access log and error log
- By default, NGINX logs all requests to access.log and all errors to error.log in the /var/log/nginx/ directory. if we do not configuring log rotation, these files will grow indefinitely.
- Solution: Check and configuration log rotation this file and delete current error.log and access.log files.

## Check NGINX temporary files / cache.
- NGINX writes temporary files for the request body being processed and the response cached from upstream. If the upstream is slow or the connection is interrupted, these temporary files are left on disk. The cache zone has no max_size limit and will grow indefinitely.
- Delete cache and in the configuration, set the cache size limit at /var/cache/nginx/proxy_cache.

##  Check Journal Log của systemd
- systemd-journal stores binary logs in /var/log/journal/. On Ubuntu 24.04, persistent journaling is enabled by default and there are no SystemMaxUse limits unless explicitly configured. On long-running VMs, this silently takes up tens of GB — especially if NGINX is logging debug or info to the system journal in parallel with its own log file.
- Solution: need clean up joural and set limit for it /etc/systemd/journald.conf

## Final solution: Increase volume of instance nginx