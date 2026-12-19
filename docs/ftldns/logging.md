FTL writes three log files:

| File | Setting | Content |
| --- | --- | --- |
| `/var/log/pihole/FTL.log` | [`files.log.ftl`](configfile.md#ftl) | FTL itself |
| `/var/log/pihole/webserver.log` | [`files.log.webserver`](configfile.md#webserver) | The web server and the API |
| `/var/log/pihole/pihole.log` | [`files.log.dnsmasq`](configfile.md#dnsmasq) | The embedded dnsmasq, e.g., queries and DHCP |

`FTL.log` and `webserver.log` share one line format:

```text
2026-12-06 13:11:36.415 UTC [1529/T1533] INFO: NTP server listening on :::123 (IPv6)
```

- Date and time with milliseconds, or microseconds with [`debug.extra`](configfile.md#extra), and the time zone
- The process ID, followed by `M` for the main thread or `/T` and the thread ID for any other thread. A fork, e.g., for a TCP query, adds `/F` and the ID of the main process.
- The level: `ERROR`, `WARNING`, `INFO`, or the name of the debug option for debug messages, e.g., `DEBUG_API`
- The message

`pihole.log` keeps the format of dnsmasq:

```text
Dec  6 13:11:37 dnsmasq[1529]: query[A] pi.hole from 127.0.0.1
```

FTL keeps all three files open. After rotating them, send [`SIGUSR2`](signals.md#sigusr2) so FTL reopens them. The logrotate configuration Pi-hole installs does this.

!!! warning "Changes in FTL v7.0"
    - FTL writes `pihole.log` itself instead of the embedded dnsmasq. `log-facility` and `log-async` in custom dnsmasq configuration files no longer have an effect.
    - `files.log.dnsmasq = "-"` (log to standard error) is no longer supported. FTL logs a warning and uses the default path instead.
    - `FTL.log` and `webserver.log` are no longer opened anew for every line. A custom logrotate configuration needs a `postrotate` that sends `SIGUSR2`, like the one Pi-hole installs.
    - `webserver.log` uses the same line format as `FTL.log`, and messages about API requests moved there from `FTL.log`.
