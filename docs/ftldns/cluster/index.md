### Running several Pi-holes as a cluster

A single Pi-hole is a single point of failure: while it is down, or while you are updating it, the
whole household has no DNS. The usual answer is to run a second one and hand out both addresses over
DHCP, which works but leaves you maintaining two Pi-holes by hand - every blocklist, every local DNS
record and every setting has to be entered twice, and the two drift apart.

Two or more Pi-holes can keep their configuration and group management in step, watch each other
and take over DHCP when one stops answering. You can make changes on any node, even if you
[prefer one node](setup.md#choosing-a-preferred-node) to serve DHCP or hold the virtual IP address
that clients use for DNS.

---

### What a cluster keeps in step

- **The configuration.** Upstream DNS servers, local DNS and CNAME records, cache settings, rate
  limits, the web interface theme - almost everything in `pihole.toml`. A change made in the web
  interface of one node is in force on the others about a fifth of a second later.
- **Group management.** Everything under *Group Management* in the web interface: groups, clients,
  allow and deny entries, adlists and their assignments. Allow and deny entries, groups and clients
  take effect as they arrive. Adlists need the domains behind them, so every node whose adlists
  moved rebuilds its blocking database with `pihole -g` by itself - the node the edit was made on
  included. A Pi-hole on its own leaves that run to you; a clustered one cannot, or the node you
  edited would be the only one not blocking the adlist you just gave it.

    Between taking the adlists and finishing that rebuild, a node blocks **nothing** from them - not
    less, none. The domains it holds are filed under the adlists it had a moment ago, and those rows
    are gone, so nothing matches until the rebuild has run. It still answers every query, and allow
    and deny entries still apply; it is the adlists that are absent. This is not the window
    `pihole -g` has on its own, where the old blocking database stays in place until the new one is
    ready - it arrives without anybody asking for it, so it is worth making large adlist changes
    when a gap of a minute or two on the other nodes does not matter.

    One more thing about that run: `pihole -g` builds the new database in a copy and moves the copy
    into place when it is done, copying group management in once more right before that, so an entry
    added on a node *while its rebuild is running* is kept.

    Group management travels as one unit rather than entry by entry: a node takes a peer's newer set
    whole, so two nodes whose group management was edited while they could not see each other do not
    combine the edits - the later set replaces the other. A node whose own edits are replaced that
    way before any other node had them says so, in the log and as a Pi-hole diagnosis message.
    Settings are different, as each of them travels on its own - see [What happens when a node comes
    back](how-it-works.md#what-happens-when-a-node-comes-back).

    Edit group management through the web interface or the API. A change made to `gravity.db`
    directly - with `sqlite3`, by a tool that writes the database itself, or by copying a database
    in - does not count as an edit: the node it was made on replaces it with the cluster's group
    management and says so, in the log and as a Pi-hole diagnosis message. `pihole -g` putting its
    new database in place is not such a change.

- **The membership.** The list of nodes is itself a synchronized setting, so adding a node is one
  edit on one machine rather than one edit per machine.
- **The credentials**, if you let it. The web interface password, the application passwords and the
  two-factor secret travel with the rest, which is what makes the nodes interchangeable down to the
  login. This is `cluster.sync.credentials`, and it is on by default. Credentials only ever travel
  while *every* member is an `https://` one, whatever the setting says: a signature keeps a peer
  from changing them, not from reading them.

- **Whether blocking is on.** "Disable blocking" and `pihole disable 5m` act on all nodes, whichever
  one you use, and so does enabling it again. This includes pauses for a client or a group and
  domains you allow for a while. Timers live in memory only: a node that restarts takes a running
  one back from the others. If two nodes that cannot see each other set different pauses, the later
  list replaces the other.

    Pauses for a loopback client such as `127.0.0.1` stay on the node they are made on, as that
    address is another machine on each of them. In Docker, clients can appear as the address of the
    bridge (e.g., `172.17.0.1`) on every host. FTL cannot tell these apart, so a pause for that
    address applies to all nodes.

And what it deliberately does *not*:

- **Anything that names one particular machine.** The interface it listens on, the addresses it
  replies with, its certificate, its web interface domain, its file paths, its NTP settings.
- **The DHCP settings**, apart from the static leases. The lease range and the router describe what
  that machine does on its network, and a node that never had a range would otherwise hand its empty
  one to the node that is serving. With `cluster.dhcp.failover` set the same range on every node -
  each of them has to be able to serve it on its own. The static leases in `dhcp.hosts` do travel,
  as the node taking over needs them, and so do the *leases themselves*, from whichever node is
  handing out addresses to the ones that might have to take over.
- **Anything that is an instruction rather than a setting.** `misc.dnsmasq_lines`,
  `misc.etc_dnsmasq_d` and `webserver.advancedOpts` are handed to dnsmasq and to the webserver as
  written, so a node able to set them on its peers would be a node able to run commands on them.
- **Local cluster settings.** Each node has its own name, priority, polling interval, TLS trust
  settings, credential synchronization switch, DHCP failover switch and network interface.
  The cluster synchronizes the member list, the virtual IP address and the three election
  switches (`cluster.preempt`, `cluster.loadAware` and `cluster.avoidGravity`).
- **Anything pinned through the environment.** A setting given as an `FTLCONF_` variable, the way
  the Docker image takes its configuration, cannot be changed by anybody - not by you through the
  web interface and not by a peer. A node that pins one is a node the cluster can never bring into
  line on it, so the cluster page says so rather than leaving you with a difference that never
  resolves.

!!! info
    Each of these is decided by a flag on the individual setting, so `pihole.toml` on each node
    remains the place where you can see and change everything - including the items that never
    travel.

---

### Building a cluster from the web interface

Open **Settings > Cluster** in the web interface of a Pi-hole that is not in one yet - the entry
shows in expert mode. It scans the network as the page loads and shows you both halves of the
answer.

**Start with the Pi-hole you want to keep.** Whichever machine creates the cluster is the one whose
settings and group management the others will take, and a node that joins gives up its own for the
cluster's. If one of these machines is the one you have been curating and the others are fresh
installs, create the cluster *there* and join the fresh ones to it. Doing it the other way round
replaces the curated one, and nothing asks first.

That first Pi-hole has nothing to join, so it presses **Create cluster**. That makes a cluster of
one: FTL generates the shared secret in `/etc/pihole/cluster_secret` and starts answering the scan
so the next node can find it. Only do this once - if the scan already found something, a cluster
exists and creating a second one leaves you with two that ignore each other, which is why the page
offers it only when the scan found none.

**Every node after that** joins instead. The nodes that are already clustered answer on UDP port
4712 with nothing but the port they speak HTTPS on, so the scan fills the address in for you. Pick
one, enter *that* node's web interface password and its fingerprint, and press **Join**.

The password cannot be automatic: it is what proves you are allowed to have the cluster's secret,
its configuration and its passwords, rather than merely being on the same network as it.

The joining node takes the cluster's shared secret, its member list, its configuration and its group
management, and **replaces its own with them** - this is the step that decides which machine's setup
survives, and it is not a merge. It restarts once and comes back as a member; the other nodes learn
about it because the member list is itself synchronized.

That is all of it: the groups, the clients, the domains and the adlists, along with everything on
the settings pages and the web password. Nothing of the joining node's is kept and there is no undo,
so export a Teleporter archive from it first if any of it matters - or create the cluster on that
node instead and join the others to it.

!!! warning
    Both ends of this have to be encrypted: the password of the other node crosses this connection,
    and so does the shared secret coming back. FTL refuses to join, and refuses to hand its secret
    over, on a plain `http://` connection - and it refuses application passwords and the CLI
    password, which exist so a script can read data rather than take a cluster over.

A Pi-hole with no web interface password is asked for none: its API is open because somebody decided
so, and this is part of that API. A password-less cluster works. Demanding a session such a node
cannot create would protect nothing anyway - whoever can reach it can already make it hand the other
nodes whatever they like.

This is also the one connection a cluster cannot authenticate for itself, since the joining node
holds no secret yet, which is what the fingerprint field is for: every node shows its own
fingerprint under **Settings > Cluster**, and a joining node refuses to join through anything that
does not present exactly that certificate. With the field empty the join is refused before anything
is sent - unless `cluster.tls.ca` is set, which checks the certificate against your own CA instead.
The fingerprint has to be carried by hand from one machine to the other, because one that arrived
over the connection it is meant to vouch for would vouch for nothing.

The beacon is only bound while `cluster.enabled` is set, so a Pi-hole that is not in a cluster
neither answers nor is found. It says nothing about the node beyond its HTTPS port.

### Leaving a cluster

**Leave** at the bottom of the same page takes a node back out. The other nodes are handed the
member list without it first, so they stop polling an address that is about to stop answering, and
only then does clustering stop here - the other way round the removal would never leave the machine.
FTL restarts at the end of it.

What the node holds is left alone: the configuration and the group management it took from the
cluster stay, and so does the shared secret, so it can be taken back in later without copying
anything again. If none of the other nodes is reachable at that moment the node still leaves, and
the log says how many were told - the ones that were not keep the entry until somebody removes it
there.

DHCP is the one thing that does move. A node that was handing out addresses gives that up on its way
out, so that the node the cluster elects next is the only one serving - two DHCP servers on one
range is the outcome this whole area is built to avoid. The exception is a node that has nobody to
hand it to: if no remaining member takes part in failover, it keeps serving rather than leaving the
network with no DHCP server at all, and says so in the log.

The node that leaves gives the virtual IP address back, because the address belongs to the cluster
rather than to it. What happens next depends on who is left:

- **Other nodes remain.** They elect a holder among themselves and place the address again within a
  round or two. Clients that were told to resolve there keep working, and there is nothing to do.
- **It was the last node.** Nothing places the address again, so anything pointing at it stops
  resolving. Give those clients another address before you leave.

Do not set the virtual IP address permanently on the machine that is leaving while a cluster
remains: the cluster will place the same address on one of its own nodes, and two machines answering
for one address is the outcome the whole arrangement exists to avoid.

The same is available as `POST /api/cluster/leave`.

---

### Checking on a cluster

``` bash
pihole-FTL --config cluster.enabled
curl -s "http://pi.hole/api/cluster/status?sid=${SID}" | jq .
```

The answer carries this node's own view and its view of every peer: who is reachable, who serves
DHCP, who holds the virtual IP address, how far apart the clocks are, and the fingerprints the nodes
compare to decide who has to catch whom up. Every node also publishes which of the others it
reaches: every node polls every other one, so a link only one end can use shows up as such.

To see why a node handed over the address, check
[its election status](how-it-works.md#checking-the-election-status). A node can still answer DNS
on its own address while a peer holds the virtual IP.

Each node reports its FTL version, and the branch it was built from when that is not `master`. A
member whose FTL does not know the cluster endpoints at all is reported as too old for clustering
rather than as an HTTP error.
