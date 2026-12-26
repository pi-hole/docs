## Disable systemd-resolved port 53

Modern releases of Ubuntu (17.10+) and Fedora (33+) include [`systemd-resolved`](https://manpages.ubuntu.com/manpages/bionic/man8/systemd-resolved.service.8.html) which is configured by default to implement a caching DNS stub resolver. This will prevent pi-hole from listening on port 53.

The stub resolver should be disabled with:

```bash
sudo sh -c 'mkdir -p /etc/systemd/resolved.conf.d && printf "[Resolve]\nDNSStubListener=no\n" | tee /etc/systemd/resolved.conf.d/no-stub.conf'
```

This will not change the nameserver settings, which point to the stub resolver thus preventing DNS resolution. Change the `/etc/resolv.conf` symlink to point to `/run/systemd/resolve/resolv.conf`, which is automatically updated to follow the ubuntu system's [`netplan`](https://netplan.io/) or fedora system's [`sysconfig`](https://docs.fedoraproject.org/en-US/fedora-coreos/sysconfig-network-configuration):

```bash
sudo sh -c 'rm -f /etc/resolv.conf && ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf'
```

After making these changes, you should restart systemd-resolved using:

```bash
systemctl restart systemd-resolved
```

Note that it is also possible to disable `systemd-resolved` entirely. However, this can cause problems with name resolution in VPNs ([see bug report](https://bugs.launchpad.net/network-manager/+bug/1624317)).
It also disables the functionality of netplan since systemd-resolved is used as the default renderer ([see `man netplan`](https://manpages.ubuntu.com/manpages/bionic/man5/netplan.5.html#description)).
If you choose to disable the service, you will need to manually set the nameservers, for example by creating a new `/etc/resolv.conf`.

Users of older Ubuntu releases (circa 17.04) will need to disable `dnsmasq`.

## Set Pi-hole as System DNS Server

Once pi-hole is installed, you'll want to configure your clients to use it ([see here](https://discourse.pi-hole.net/t/how-do-i-configure-my-devices-to-use-pi-hole-as-their-dns-server/245)). If you used the symlink above, your docker host will either use whatever is served by DHCP, or whatever static setting you've configured. If you want to explicitly set your docker host's nameservers you can edit the netplan(s) found at `/etc/netplan`, then run `sudo netplan apply`.

<!-- markdownlint-disable code-block-style -->
!!! warning "**Important: Catch-22 situation**"
    When Pi-hole is used as the host's DNS server and Pi-hole is down, the host will lack DNS resolution. This can lead to a situation where you might be unable to spin-up the Pi-hole container.
<!-- markdownlint-enable code-block-style -->
Example netplan:

```yaml
network:
    ethernets:
        ens160:
            dhcp4: true
            dhcp4-overrides:
                use-dns: false
            nameservers:
                addresses: [127.0.0.1]
    version: 2
```

For Fedora users, you can run the following commands to edit the sysconfig(s) found at `/etc/NetworkManager/system-connections` via nmcli.

Example sysconfig nmcli commands:

1. Add Connection:

    ```bash
    nmcli connection add type ethernet ifname ens160 con-name ens160-night autoconnect yes
    ```

2. Configure DNS:

    ```bash
    nmcli connection modify ens160-night ipv4.method auto ipv4.ignore-auto-dns yes ipv4.dns "127.0.0.1"
    ```

3. Activate Connection:

    ```bash
    nmcli connection up ens160-night
    ```

## Common Issues

- A good way to test things are working right is by loading this page: [http://pi.hole/admin/](http://pi.hole/admin/)
- Port conflicts?  Stop your server's existing DNS / Web services.
    - Don't forget to stop your services from auto-starting again after you reboot.
    - Ubuntu users see below for more detailed information.
    - If only ports 80 and/or 443 are in use, you have two options:
        - Change the container's port mapping by adjusting the Docker `-p` flags or the `ports:` section in the compose file. For example, change `- "80:80/tcp"` to `- "8080:80/tcp"` to expose the container’s internal HTTP port 80 as 8080 on the host.
        - Or, when running the container in `network_mode: host`, where port mappings are not available, change the ports used by the Pi-hole web server using the `FTLCONF_webserver_port` environment variable.<br>
          Example:<br>
          `FTLCONF_webserver_port: '8080o,[::]:8080o,8443os,[::]:8443os'`<br>
          This makes the web interface available on HTTP port 8080 and HTTPS port 8443 for both IPv4 and IPv6.
        - **Note:** This only applies to web interface ports (80 and 443). DNS (53), DHCP (67), and NTP (123) ports must still be handled via Docker port mappings or host networking.
- Docker's default network mode `bridge` isolates the container from the host's network. This is a more secure setting, but requires setting the Pi-hole DNS option _Interface settings_ to "Permit all origins" (Settings > DNS, shown in Expert mode), or `FTLCONF_dns_listeningMode: 'ALL'`.
- If you're using a Red Hat based distribution with an SELinux Enforcing policy, add `:z` to line with volumes.

## Docker fails to start after a host reboot

When publishing container ports on a specific host IP address,
Docker may attempt to start the container before that address
has been assigned to the host's network interface.

For example, a Compose configuration may contain the following
port mappings (replace the example address with your host's
actual LAN address):

```yaml
ports:
  - "192.0.2.10:53:53/tcp"
  - "192.0.2.10:53:53/udp"
```

If the address is not available during container startup, Docker
may report an error similar to:

```text
failed to bind host port 192.0.2.10:53/tcp:
cannot assign requested address
```

This differs from an `address already in use` error, which
indicates a conflicting port binding.

The failure occurs while Docker configures container networking,
before Pi-hole itself can start. Consequently, the Pi-hole logs
may not contain information about the failed startup attempt.

A Docker restart policy such as `unless-stopped` may not recover
a container from this type of startup failure automatically.
See the related [Moby issue](https://github.com/moby/moby/issues/39559).

### Diagnose the startup failure

Check the container state and the Docker startup error:

```bash
docker inspect pihole --format '{{json .State}}'
```

Check whether the configured host address is currently assigned:

```bash
ip -4 address show
```

Check for existing DNS listeners:

```bash
sudo ss -lntup '( sport = :53 )'
```

Adjust the container name and example addresses to match your
installation.

### Recover the existing container

Once the configured address is available and the required ports
are not occupied by another service, start the existing container:

```bash
docker start pihole
```

Check the container state and recent logs:

```bash
docker inspect pihole --format '{{json .State}}'
docker logs --tail 50 pihole
```

Verify DNS resolution from a client that is intended to use
Pi-hole. If `dig` is available, test both UDP and TCP:

```bash
dig @192.0.2.10 example.org A +time=3 +tries=1
dig @192.0.2.10 example.org A +tcp +time=3 +tries=1
```

Replace `192.0.2.10` with the actual Pi-hole address. Confirm
that the responses contain the expected records.

Starting an existing container does not require recreating it
or removing its persistent data.

### Reduce the risk of recurrence

#### 1. Check host address and network readiness

Reserve the Pi-hole host's address in your router's DHCP settings or configure a static
address using your distribution's network configuration tools. Make sure the address
matches the one in your Compose file or Docker port mappings. Do not assign an address
that is already in use.

On a host using systemd, identify which network manager is active:

```bash
systemctl is-active NetworkManager.service systemd-networkd.service
```

Check the matching wait-online service. For NetworkManager:

```bash
systemctl is-enabled NetworkManager-wait-online.service
```

For systemd-networkd:

```bash
systemctl is-enabled systemd-networkd-wait-online.service
```

If the matching service is installed but disabled, enable it for subsequent boots.
Use **only** the command for your active network manager:

```bash
sudo systemctl enable NetworkManager-wait-online.service
```

or:

```bash
sudo systemctl enable systemd-networkd-wait-online.service
```

Other network managers may have their own wait-online mechanisms. Check your
distribution's documentation rather than enabling an unrelated service.

See [systemd's network target documentation](https://wiki.freedesktop.org/Software/systemd/NetworkTarget/).
Even when `network-online.target` is reached, the particular address needed by
Pi-hole may not yet be assigned. Check whether Docker is ordered after that target:

```bash
systemctl show docker.service -p After -p Wants
```

The following optional recovery mechanism waits for the actual address rather
than assuming that the network target guarantees its availability.

#### 2. Create an optional boot-time recovery script

[Docker recommends using its restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/).
Keep your normal restart policy. The following example is a fallback for the
specific address-binding failure above, not a replacement for Docker's normal
container supervision.

This example is for a Linux host using systemd, a system-wide (rootful) Docker
Engine, IPv4, and an existing Pi-hole container with the `unless-stopped` policy.
It is not intended for rootless Docker, IPv6 bindings, or containers managed by
another orchestrator. Use a container name and address that match your installation.

First, check the container name, restart policy and published ports:

```bash
sudo docker inspect pihole --format '{{.Name}} {{.HostConfig.RestartPolicy.Name}} {{json .HostConfig.PortBindings}}'
```

If `/usr/local/sbin/pihole-startup-recovery` already exists, review it before
changing anything. Otherwise, create it using `sudoedit /usr/local/sbin/pihole-startup-recovery`
(or your preferred editor), and save the following contents. Replace the two
values at the top with your own container name and IPv4 address.

```sh
#!/bin/sh
set -eu

CONTAINER=pihole
HOST_IP=192.0.2.10

container_state() {
    docker inspect --type container \
        --format '{{.HostConfig.RestartPolicy.Name}}|{{.State.Status}}|{{.State.Error}}' "$CONTAINER"
}

needs_recovery() {
    case "$1" in
        unless-stopped\|exited\|*'failed to bind host port'*'cannot assign requested address'*) return 0 ;;
        *) return 1 ;;
    esac
}

address_ready() {
    ip -o -4 address show | awk -v target="$HOST_IP" '
        { split($4, address, "/"); if (address[1] == target) found=1 }
        END { exit !found }
    '
}

state=$(container_state)
if ! needs_recovery "$state"; then
    echo "No matching startup failure; leaving $CONTAINER unchanged."
    exit 0
fi

attempt=0
while ! address_ready; do
    if [ "$attempt" -ge 30 ]; then
        echo "Host address $HOST_IP unavailable after 60 seconds." >&2
        exit 1
    fi
    sleep 2
    attempt=$((attempt + 1))
done

# Recheck in case Docker or an administrator changed the container while waiting.
state=$(container_state)
if ! needs_recovery "$state"; then
    echo "Container state changed; leaving $CONTAINER unchanged."
    exit 0
fi

docker start "$CONTAINER"
```

Set the script's ownership and permissions so only root can modify it:

```bash
sudo chown root:root /usr/local/sbin/pihole-startup-recovery
sudo chmod 0755 /usr/local/sbin/pihole-startup-recovery
```

The script checks the exact IPv4 address for up to 60 seconds and only attempts
to start an exited container with the expected restart policy and matching
Docker error. It leaves running or normally stopped containers alone and does
not attempt to recover unrelated failures such as port conflicts. If the error
is not recorded in the container state, manual diagnosis and recovery are needed.
It starts the existing container once; it does not recreate it or change bindings.

#### 3. Run the fallback once at boot

Create `/etc/systemd/system/pihole-startup-recovery.service` using
`sudoedit /etc/systemd/system/pihole-startup-recovery.service`
(if that file already exists, review it first):

```ini
[Unit]
Description=Recover Pi-hole after a host address binding failure
Wants=network-online.target
Requires=docker.service
After=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/pihole-startup-recovery
TimeoutStartSec=90s
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Reload systemd and enable the fallback for subsequent boots:

```bash
sudo systemctl daemon-reload
sudo systemctl enable pihole-startup-recovery.service
```

This does not restart Docker or Pi-hole. The fallback runs after Docker at boot;
it is not a timer or a watchdog. It does not keep retrying a failed container.

#### 4. Verify the setup

When Pi-hole is already running, test the service without stopping the container:

```bash
sudo systemctl start pihole-startup-recovery.service
systemctl status pihole-startup-recovery.service
sudo journalctl -u pihole-startup-recovery.service -n 30 --no-pager
```

The log should report that there was no matching startup failure, and the
container should remain running. An `active (exited)` service status is normal
for this one-shot service; it is not evidence that DNS is working.

After the next planned reboot, inspect the service log for the current boot:

```bash
sudo journalctl -b -u pihole-startup-recovery.service --no-pager
sudo docker inspect pihole --format '{{json .State}}'
```

From a client, repeat the UDP and TCP `dig` checks in the recovery section
above using the actual Pi-hole address. A running container by itself does not
prove that DNS resolution works.

If the service times out or Docker still fails to start the container, check the
address, Docker's recorded error and port listeners as described above before
attempting manual recovery. Do not deliberately introduce a DNS outage to test
this fallback on a production network.

#### 5. Pause recovery during maintenance

Before intentionally stopping Pi-hole for maintenance, disable the fallback:

```bash
sudo systemctl disable --now pihole-startup-recovery.service
```

This stops the recovery service, not the Pi-hole container itself. It also
prevents an automatic recovery attempt on the next boot. Once maintenance is
complete and Pi-hole is running normally, re-enable the service for future boots:

```bash
sudo systemctl enable pihole-startup-recovery.service
```

Leave the service disabled if Pi-hole should remain stopped. If you permanently
remove the fallback, leave it disabled and remove the two files created above,
then run `sudo systemctl daemon-reload`.

Avoid changing the port bindings to all host interfaces solely
to work around this error without considering which networks
can reach the DNS service.

If other services depend on Pi-hole for DNS, consider the impact
of a temporary Pi-hole outage. An independent redundant resolver
can improve availability. However, using an unfiltered public
resolver may bypass Pi-hole filtering and may not resolve local
DNS records.

## Note on Watchtower

We have noticed that a lot of people use Watchtower to keep their Pi-hole containers up to date. For the same reason we don't provide an auto-update feature on a bare metal install, you _should not_ have a system automatically update your Pi-hole container. Especially unattended. As much as we try to ensure nothing will go wrong, sometimes things do go wrong - and you need to set aside time to _manually_ pull and update to the version of the container you wish to run. The upgrade process should be along the lines of:

- **Important**: Read the release notes. Sometimes you will need to make changes other than just updating the image.
- Pull the new image.
- Stop and _remove_ the running Pi-hole container
    - If you care about your data (logs/customizations), make sure you have it volume-mapped or it will be deleted in this step.
- Recreate the container using the new image.

To exclude the Pi-hole container from Watchtower's auto-update system take a look at [Full Exclude](https://containrrr.dev/watchtower/container-selection/#full_exclude) in Watchtower's docs.

Pi-hole is an integral part of your network, don't let it fall over because of an unattended update in the middle of the night.
