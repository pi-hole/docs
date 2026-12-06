FTL writes three log files:

| File | Setting | Content |
| --- | --- | --- |
| `/var/log/pihole/FTL.log` | [`files.log.ftl`](configfile.md#ftl) | FTL itself |
| `/var/log/pihole/webserver.log` | [`files.log.webserver`](configfile.md#webserver) | The web server and the API |
| `/var/log/pihole/pihole.log` | [`files.log.dnsmasq`](configfile.md#dnsmasq) | The embedded dnsmasq, e.g., queries and DHCP |

FTL keeps all three files open. After rotating them, send [`SIGUSR2`](signals.md#sigusr2) so FTL reopens them. The logrotate configuration Pi-hole installs does this.

!!! warning "Changes in FTL v7.0"
    - FTL writes `pihole.log` itself instead of the embedded dnsmasq. `log-facility` and `log-async` in custom dnsmasq configuration files no longer have an effect.
    - `files.log.dnsmasq = "-"` (log to standard error) is no longer supported. FTL logs a warning and uses the default path instead.
    - `FTL.log` and `webserver.log` are no longer opened anew for every line. A custom logrotate configuration needs a `postrotate` that sends `SIGUSR2`, like the one Pi-hole installs.
    - `webserver.log` uses the same line format as `FTL.log`, and messages about API requests moved there from `FTL.log`.
