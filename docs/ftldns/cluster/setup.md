### Setting up a cluster by hand

Everything [the web interface](index.md#building-a-cluster-from-the-web-interface) does can be done
from the command line, which is what a configuration-management tool or a scripted install wants.

#### 1. Create the shared secret

The nodes authenticate to each other with one shared secret rather than with individual passwords.
FTL creates it the first time clustering is switched on, so switch it on on the node you are
starting from and then read it:

``` bash
pihole-FTL --config cluster.enabled true
# ...and give FTL a moment to restart and write the file before reading it
sleep 10
sudo cat /etc/pihole/cluster_secret
```

FTL restarts to take that setting and writes the secret on the way up, so the file does not exist
until it has come back - reading it in the same breath finds nothing. With no member list yet it
gets no further than that, which is what step 2 is for.

Copy that file to every other node, keeping its ownership and permissions:

``` bash
sudo install -o pihole -g pihole -m 600 cluster_secret /etc/pihole/cluster_secret
```

A secret of your own works as well if it has at least 32 characters. FTL replaces a shorter one with
a new one, which then matches no other node.

!!! warning
    Every node of a cluster holds the same secret, and that secret is what lets a node change the
    others' settings. Treat it like a password: it belongs on the machines that are part of the
    cluster and nowhere else. It is never sent over the network - see
    [How the nodes authenticate](how-it-works.md#how-the-nodes-authenticate).

#### 2. Tell each node about the others

The member list is the same on every node, this one included - FTL recognizes its own entry and
skips it:

``` bash
pihole-FTL --config cluster.enabled true
pihole-FTL --config cluster.members '[ "https://192.168.0.5", "https://192.168.0.6" ]'
pihole-FTL --config cluster.name pi-hole-living-room
```

!!! warning
    Some of these settings restart FTL, and a `pihole-FTL --config` write that
    lands while it is restarting is lost - the command says nothing about it. If
    you are running them from a script, read each value back before writing the
    next, or leave a few seconds between them.

Both halves can go missing, and they look nothing alike from the outside. A node that lost the
member list says so itself: `cluster: enabled but no members configured, not starting`. A node that
lost `cluster.enabled` says nothing about itself at all - the other nodes report it as unreachable
with "clustering off there, or `/etc/pihole/cluster_secret` differs", which reads like a network or
secret problem on a machine whose configuration looks perfectly correct. Check
`pihole-FTL --config cluster.enabled` on the node itself before looking anywhere else.

Writing the setting back is not enough on its own: the cluster thread only starts when FTL does, so
a node that came up without one of them needs restarting once the value is in place.

The defaults give every node the same priority. You can also
[choose a preferred node](#choosing-a-preferred-node).

A cluster holds at most eight nodes. Every node polls every other one, so what a round costs the
network grows with the square of the size, and FTL keeps room for that many - a longer list is
refused rather than quietly cut short.

Addresses are the safer entry, but names work as well, with one caveat: see
[the virtual IP address](how-it-works.md#the-virtual-ip-address) for what a named member means for DHCP clients. A name is resolved once and the address it
answered on is then used directly, so a cluster does not ask the resolver again every time it polls,
and a node whose name stops resolving keeps working. When a node cannot resolve a name at all - a
container name outside Docker's own DNS, for instance - the other nodes tell it where that member
answered them, and it uses that instead. The name still travels in SNI and is still what the
certificate is checked against, so where the connection goes changes and who is accepted at the end
of it does not. `/api/cluster/status` shows the address each member was last reached at.

At this point the nodes are talking to each other, and within a round or two they are in step.

!!! warning
    The newest version of each setting wins, and so does the newest group management. In a cluster
    built this way nobody has changed anything yet - none of the commands above is a setting the
    cluster carries - so there is no "newest" to go on, and the nodes settle on one of them
    arbitrarily in the first round they can all see each other. That applies to every setting and to
    group management alike. Only blocking always starts enabled, even if it was disabled on one of
    the nodes before.

A node that holds no version of anything - a fresh install on which nothing has been changed since
clustering started there - only settles that way with nodes that hold none either. Where a member
holds one, it waits for that member and takes the settings and the group management from there, so a
fresh install added this way to an established cluster ends up with the cluster's setup.

If one of these machines is the one you have been curating and the others are fresh installs, do not
leave that to chance: create the cluster on the curated node
[from the web interface](index.md#building-a-cluster-from-the-web-interface) and join the others to it.

#### 3. Switch on what you want

The configuration and group management are kept in step from the moment a node is part of a
cluster - there is nothing to switch on for that. The other two features are separate, because
both of them change what the machine does on the network:

``` bash
# hand DHCP over when the serving node fails
pihole-FTL --config cluster.dhcp.failover true

# ...and let the clients keep talking to one address. This one is the same
# everywhere by definition, so it travels to the other nodes on its own -
# set it once, on any of them
pihole-FTL --config cluster.vip.address 192.168.0.9
```

`cluster.dhcp.failover` is per machine, because whether a particular Pi-hole may take DHCP over is a
statement about that machine and its network. `cluster.vip.interface` is per machine too, and can
almost always be left alone: with nothing set, FTL uses the interface holding the route to the
default gateway.

#### Choosing a preferred node

Suppose you want a bare-metal server to handle DNS and two Raspberry Pis to take over if it
goes down. Set `cluster.vip.address` as shown above and give clients that address for DNS.
Queries sent to an individual node's address always go to that node.

Set `cluster.priority` **on each node**. Higher values win when a role is vacant. For example,
leave the server at the default of `100`, run the following command on the first Raspberry Pi
and use `10` on the second.

``` bash
pihole-FTL --config cluster.priority 50
```

By default, the Raspberry Pi that took over keeps serving when the server returns. To let the
server reclaim the role and let a busy DNS server step aside, run these commands **once on any
node**. Both settings are synchronized.

``` bash
pihole-FTL --config cluster.preempt true
pihole-FTL --config cluster.loadAware true
```

Preemption also applies to DHCP failover. Moving DHCP restarts FTL on both nodes.
[Load detection](how-it-works.md#when-ftl-considers-a-node-overloaded) moves only the virtual IP.
Leave `cluster.avoidGravity` off unless you want a gravity run alone to trigger a
[DNS handover](how-it-works.md#dns-during-a-gravity-update).

---

#### A local resolver such as unbound

`dns.upstreams` is synchronized, so every node uses the same list. An entry like
`127.0.0.1#5335` points each node at its own unbound, and a node whose resolver stops still
keeps the virtual IP: FTL does not look at upstreams when it decides which node holds it.
List each node's resolver by its LAN address instead, e.g., `192.168.1.10#5335` and
`192.168.1.11#5335`, with each unbound listening on that address and accepting the other node.
Then whichever node holds the virtual IP can still resolve.

### Trying it out with Docker

The quickest way to see a cluster work is three containers on one host. They reach each other over
the bridge network by name, so nothing has to be free on the host. Create the shared secret once:

``` bash
openssl rand -base64 32 | tr -d '\n' > cluster_secret
```

``` yaml title="docker-compose.yml"
services:
  pihole-1:
    image: pihole/pihole:latest
    container_name: pihole-1
    hostname: pihole-1
    volumes:
      - ./cluster_secret:/etc/pihole/cluster_secret:ro
      - pihole-1-etc:/etc/pihole
    environment:
      FTLCONF_webserver_api_password: cluster
      FTLCONF_cluster_enabled: 'true'
      FTLCONF_cluster_name: pihole-1
      # the same list on every node - each one skips its own entry
      FTLCONF_cluster_members: 'http://pihole-1;http://pihole-2;http://pihole-3'
      FTLCONF_cluster_interval: '5'
    ports:
      - "8081:80"
    restart: unless-stopped

  pihole-2:
    image: pihole/pihole:latest
    container_name: pihole-2
    hostname: pihole-2
    volumes:
      - ./cluster_secret:/etc/pihole/cluster_secret:ro
      - pihole-2-etc:/etc/pihole
    environment:
      FTLCONF_webserver_api_password: cluster
      FTLCONF_cluster_enabled: 'true'
      FTLCONF_cluster_name: pihole-2
      FTLCONF_cluster_members: 'http://pihole-1;http://pihole-2;http://pihole-3'
      FTLCONF_cluster_interval: '5'
    ports:
      - "8082:80"
    restart: unless-stopped

  pihole-3:
    image: pihole/pihole:latest
    container_name: pihole-3
    hostname: pihole-3
    volumes:
      - ./cluster_secret:/etc/pihole/cluster_secret:ro
      - pihole-3-etc:/etc/pihole
    environment:
      FTLCONF_webserver_api_password: cluster
      FTLCONF_cluster_enabled: 'true'
      FTLCONF_cluster_name: pihole-3
      FTLCONF_cluster_members: 'http://pihole-1;http://pihole-2;http://pihole-3'
      FTLCONF_cluster_interval: '5'
    ports:
      - "8083:80"
    restart: unless-stopped

volumes:
  pihole-1-etc:
  pihole-2-etc:
  pihole-3-etc:
```

Change something on the third node and watch it appear on the first:

``` bash
docker exec pihole-3 pihole-FTL --config dns.blockTTL 42
sleep 1
docker exec pihole-1 pihole-FTL --config dns.blockTTL
```

Take a node down, change something, and watch it catch up when it returns:

``` bash
docker stop pihole-3
docker exec pihole-1 pihole-FTL --config dns.cache.size 7777
docker start pihole-3
sleep 20
docker exec pihole-3 pihole-FTL --config dns.cache.size
```

!!! note
    DHCP failover and the virtual IP address are not part of this setup: a bridge network carries
    neither DHCP broadcasts nor a floating address. For those, run one container per host on the
    real network with `network_mode: host`, `NET_ADMIN` and `NET_RAW`, and set
    `FTLCONF_cluster_dhcp_failover`, `FTLCONF_cluster_vip_address` and
    `FTLCONF_cluster_vip_interface`.
