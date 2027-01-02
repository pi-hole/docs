### Choosing a node

When the virtual IP address (VIP) or DHCP needs a new owner, each node ranks the eligible
candidates independently. The highest `cluster.priority` wins. Equal priorities are settled by
the lowest node identity in `/etc/pihole/cluster.state`. Names can collide, and the order of
`cluster.members` makes no difference. See [setting a preference](setup.md#choosing-a-preferred-node)
for an example.

The current owner normally keeps serving. With `cluster.preempt` enabled, a node with a strictly
higher priority can reclaim the role. Before voluntarily handing over, the owner must reach the
winning candidate directly for at least three consecutive polls and confirm that it knows the
owner, has quorum, has recently completed a cluster round and can take over the service.
Information relayed through a third node alone cannot trigger a voluntary handover.

Upgrade all nodes before using these settings. While a responding member lacks support or the
nodes disagree on any of the three election switches, FTL uses the original identity-based
rules and keeps the VIP with DHCP failover. Priorities can differ between nodes.

### DHCP failover

With `cluster.dhcp.failover` enabled, one node runs the DHCP server and the others keep theirs
switched off until needed. Only reachable nodes with failover enabled and the ability to serve
DHCP participate. Moving DHCP costs a restart on both nodes. The DNS load and gravity settings
leave DHCP ownership alone.

Imaging a card copies `cluster.state` too, so both machines then carry one identity. The cluster
notices - each running Pi-hole publishes a token it made up at startup, and two members answering with
the same identity from two different tokens are two machines rather than one node listed twice. Both
stand down from DHCP and the virtual address until it is fixed, and say so in the log. Give one of
them a new identity by deleting its `/etc/pihole/cluster.state` and restarting.

Handing over to a node that is already serving happens at once - the wait exists so that one missed
answer does not move DHCP, not to keep two servers running. Taking over needs two consecutive rounds
to agree first, so a single missed answer moves nothing. No node takes over while another still
reports serving: two DHCP servers with separate lease databases on one network is worse than a few
seconds without one. A node that could not actually start a DHCP server - no lease range, no
gateway, a read-only configuration - says so to its peers rather than being elected and then
failing.

If you unplug the serving node, another takes over automatically. By default, the returning
node stays on standby. At startup, FTL checks whether another node is serving before it honors
`dhcp.active` in `pihole.toml`. This check only affects the running configuration. The file keeps
its value until the cluster switches DHCP on or off there.
A plain restart or a reboot of the serving node goes through it as well, and so costs about one
round without DHCP and a second restart. Only a restart FTL does by itself - one a changed setting
asks for, say - keeps `dhcp.active` as it is, as nobody takes over in the few seconds that takes.

How long that takes follows from `cluster.interval`, which is ten seconds by default. The node that
takes over has to see the other one gone for two rounds running before it does anything - one round
is a missed packet, two is an absence - and then it restarts FTL so that dnsmasq is actually serving
the range. Half a minute is the usual figure, and a busy or distant node can make it a little more.
The virtual IP address moves on the same two rounds but without the restart, so it is quicker.

A node that is stopped on purpose - `systemctl stop`, a reboot, a shutdown - tells the others on its
way down, and they take over at once instead of waiting for missed rounds. What is left is the
restart of the node taking DHCP over. A restart FTL does by itself says nothing, as it is back before
anybody would take over.

Clients keep the addresses they have throughout, which is the point: a DHCP lease outlives this by
hours, so nothing on the network has to do anything while it happens.

A node whose own resolver fails to start is treated the same way, and stops serving rather than
waiting to be unplugged: its DNS is down, so it is the last machine that should be handing out leases
naming itself as the DNS server. It gives the virtual address back, switches its own DHCP server off
and restarts, and another node picks both up. That only applies where the cluster switched DHCP on in
the first place - with `cluster.dhcp.failover` off, `dhcp.active` is your setting and stays yours.

#### What happens if the nodes cannot see each other

A node takes DHCP or the virtual IP address only while it reaches enough of the cluster. With three
or more members that is a strict majority of the member list, counting itself and the members the
others still reach. A node cut off from the rest takes nothing, and gives up what it holds after two
rounds - the two the majority waits before taking over - and says so in the log. A switch that died
between two floors, a firewall rule, an access point that isolates its clients from each other: at
most one side holds a majority, so the network gets no second DHCP server and no second holder of
the address. The price is that a cluster of three with two nodes down has neither, as the last
node cannot tell whether the others are gone or merely out of its sight.

Two nodes have no majority to go by. A node there stands down only while the other one is
demonstrably alive - it cannot reach the other, but the other has polled it since, within the last
three rounds - and a peer that died stops polling, so failover is not held up. Only the other
member's own polls count, not those of anything else holding the secret, such as a removed node or
a monitoring script. A poll also says whether its sender serves DHCP or holds the virtual IP
address, so a node that serves keeps both while the other one polls it and serves neither, and
gives them up after two rounds when the other serves or holds the address too. When nothing passes
in either direction, both machines running and something between them not, each of them therefore
takes over: two DHCP servers and two copies of the virtual IP address. Where the two halves are
genuinely separate networks that is what you want. Where the clients can still see both, it is the
one thing the rest of this design works to avoid, and a third node is what prevents it.

That is the case where *nobody* can reach a node. A single broken direction is different and much more
common - a firewall rule someone added on one side, an asymmetric route, a certificate pin that no
longer matches - and there the cluster does not split. Every node publishes what it can see of every
other, so a node that cannot poll the DHCP server itself still learns from a third node that it is
running, that it answers DNS, and which node it is. Both the DHCP election and the address are decided
on that merged view, so a node with one bad link reaches the same answer as everybody else instead of
starting a server of its own. With three nodes it takes at least three broken directions before the
cluster can no longer agree, and at that point it is a partition in all but name.

When the nodes can see each other again, FTL resolves conflicts separately for each role.
If two nodes serve DHCP, the one with the lower identity keeps serving. The same rule applies
if two nodes hold the VIP. Configuration and group management reconcile by timestamp as they
would after any outage. What does not repair itself is any address handed out
twice while the two halves were apart, so a DHCP lease time short enough to turn those over is worth
having.

Two nodes that still both serve DHCP, or both hold the address, for more than a round after they see
each other are a conflict the cluster could not settle - `dhcp.active` pinned through the
environment on one of them, for instance. Each of them says so once: an error in the log, a Pi-hole
diagnosis message, and `dhcp.conflict` or `vip.conflict` in the `node` part of
`/api/cluster/status`.

A member that *answers* but does not accept this node is a different case, and it is treated
differently on purpose. A Pi-hole that is listed but has clustering switched off, holds a different
secret, or is too old to know about clustering at all, is still a Pi-hole - it may well be serving
DHCP under its own settings. So while no member accepts this node and at least one of them answers,
DHCP failover and the virtual IP are left exactly as they are: nothing is taken over and no address
is placed. That is deliberate - a second DHCP server on one range is worse than a virtual address
that is not there - but it does mean a cluster whose other members are not set up yet decides
nothing at all. The warning in the log names it, and the line above it names the member and the
reason. A node that served DHCP before a reboot or a full restart keeps it off until a member
accepts it again, and says so in a Pi-hole diagnosis message.

#### The leases travel with it

The node handing out addresses is the only one writing `/etc/pihole/dhcp.leases`, and its peers
merge that file into a copy of their own. Whichever of them takes over therefore already knows which
client holds which address: a client renewing after a failover is recognized and keeps the address
it has, rather than being refused and offered a different one.

It works because of when the file is read. A Pi-hole that is not serving DHCP never opens it, and a
node taking over restarts FTL, which reads it at startup - so the copy the cluster maintains is
exactly what the new server starts from. Nothing is injected into a running DHCP server.

The copy flows from whoever is actually serving, so it changes direction on its own when DHCP moves.
It is merged rather than written over what a node holds. For every address the serving node has a
lease for, its line is the one kept. A lease only the copy has is dropped once it has expired, once
the serving node released it, or once that client holds another address there. Every other lease
stays, so a node coming back from an outage keeps the leases it handed out itself while it served
and adds the ones its stand-in handed out meanwhile, and whoever serves next starts from
both. A node with `cluster.dhcp.failover` switched off keeps no copy at all: it will never take
over, and a file full of another machine's clients has no business being there.

Such a node also keeps whatever `dhcp.active` its administrator gave it. That is deliberate - the
cluster does not switch off a setting it was told not to manage - but it means a node that runs its
own DHCP server alongside a cluster that runs failover leaves two servers on one range, each with its
own lease database. Both are visible in the cluster status; neither will stand down. If you want one
DHCP server, either switch `cluster.dhcp.failover` on everywhere or switch `dhcp.active` off on the
nodes that should not serve.

!!! info "File system for `/etc/pihole`"
    The cluster uses extended file attributes in `/etc/pihole`. They work on ext4, Btrfs and XFS,
    but not on FAT, exFAT and some network shares.

---

### How the nodes recognize each other's certificates

Pi-hole's certificates are self-signed and name a machine rather than the address a peer reaches it
at, so neither a chain nor a hostname says anything about them. What identifies a peer instead is
the hash of its public key: each node publishes its own in the status answer, and that answer is
signed with the shared secret. Every later connection to that peer has to present the same key or it
is not opened at all.

So there is nothing to distribute and nothing to copy between the nodes. Somebody who sits on the
network can break a connection, but not read one and not pretend to be a node - a signature they
cannot produce is what tells the others which key to expect.

Two cases are worth knowing about:

- **A certificate that is replaced** - reissued, or regenerated after expiry - no longer matches, so
  the connection is refused once, the old key is forgotten, and the next signed answer says what the
  new one is. A line in the log says so. A member that keeps publishing a key it does not serve - a
  proxy in front of it, or something on the path - is polled unpinned so that a renewed key can
  still be learned, and that is all the unpinned connection carries: it is not handed the
  configuration, and its group management and its leases are not taken, until it can be identified
  again. The log and a Pi-hole diagnosis message say so once. `cluster.tls.ca` is the answer for a
  proxy that is meant to be there.
- **Joining is the one connection none of this covers**, because a node that is not a member yet
  holds no secret. The password and the cluster secret cross it, so a join needs the pin out of the
  other node's **Settings > Cluster** page - the connection is then refused unless that node
  presents exactly that key - or `cluster.tls.ca`. With neither, it is refused before anything is
  sent.

`cluster.tls.ca` is for people who run their own CA: point it at the bundle and the chain is verified
as well. With Pi-hole's own certificates it stays empty.

---

### Passwords across the cluster

`cluster.sync.credentials` is on by default: the web interface password, the application passwords
and the two-factor secret travel with the rest of the configuration, so the nodes are
interchangeable down to the login. A node that takes over is the same Pi-hole, with the same
password and the same second factor - synchronizing the password but not the factor would be a
cluster where the factor is skipped by opening a different node instead.

Because the second factor travels too, a cluster that has it on has it on everywhere - so joining a
new node to it needs a token as well as the password. The join card has a field for one; leave it
empty unless the node you are joining asks for it.

The nodes also tell each other the last two-factor code they accepted, so a code logs in once
across the cluster rather than once on every node. A node that accepts one tells the others right
away, so the same code is refused on them a moment later, and within one round on a node it could
not reach at the time.

It is worth knowing what it costs. The nodes authenticate with the shared secret, and with the
password synchronized that file becomes as good as the password on every node: whoever holds it can
set a password they know everywhere. Switched off, the secret can still change what the cluster
keeps in step, but it cannot log in anywhere:

``` bash
pihole-FTL --config cluster.sync.credentials false
```

This setting is not synchronized - each node decides for itself what it accepts, and switching it
off on one node keeps that node's password local without changing the others. Because of that, the
credentials are fingerprinted apart from the rest of the configuration: they can only ever come into
step between two nodes that both accept them, so folding them into the one figure the nodes compare
would have a node that opted out reported as differing from the cluster for good. The cluster page
compares them only where both ends say they accept them, and shows *passwords differ* apart from
*settings differ*.

!!! warning
    Credentials only travel while *every* entry in `cluster.members` is an `https://` one, whatever
    this is set to. The nodes sign what they send, so nobody can change a password in flight - but a
    signature does not keep anybody on the path from reading it, and a password hash read once is a
    password hash for good.

---

### The virtual IP address

`cluster.vip.address` is an address that follows whichever node the clients should be talking to. It
is added to `cluster.vip.interface` and announced with a gratuitous ARP - an unsolicited neighbor
advertisement for IPv6 - so switches and clients stop sending to the previous holder rather than
waiting for their ARP entry to expire. The holder repeats that every round for as long as it holds
the address, three times a round while another node says it holds it too and for a round after: a
client sends to whichever holder it heard from last.

With `cluster.dhcp.failover` on, the address normally follows the DHCP server. Enabling
`cluster.loadAware` or `cluster.avoidGravity` lets FTL elect the VIP holder independently.
Both switches allow a voluntary DNS handover even with `cluster.preempt` off. Clients that use
the VIP follow it. Each node continues answering queries sent to its own address.

When ranking VIP candidates, FTL first favors nodes that are not running gravity if
`cluster.avoidGravity` is on, then nodes that are not overloaded if `cluster.loadAware` is on.
[Priority and node identity](#choosing-a-node) break the remaining ties. If two nodes hold the
address after a network split, the lower identity keeps it.

A voluntary handover requires a confirmed successor configured for the same VIP. The holder
keeps answering if the winning peer cannot take over. After releasing the address, the holder
sends the successor a signed notice to start its usual takeover checks early. Clients may see
a brief interruption while the address moves.

An internal FTL restart normally leaves the address in place. Switching off clustering or
changing `cluster.vip.address` releases the old address.
Setting `cluster.vip.interface` to another interface moves it there within a round.

Pick an address the network is not using and that the DHCP server would not hand out. The web
interface will suggest one: it takes the subnet holding the default route and offers the highest
address in it that nothing Pi-hole has seen is using and no DHCP lease could land on. That is a
suggestion rather than a guarantee - a device that has been switched off since Pi-hole started has
never been seen, and still owns its address.

Before a node claims the address it asks the link whether anybody holds it - an ARP probe, or a
neighbor solicitation for IPv6 - and a host that answers and is not a member keeps it from being
claimed, with an error in the log. A link-local address (`169.254.0.0/16`) and the network or
broadcast address of the node's own subnet are refused as `cluster.vip.address` altogether.

One address serves one segment. Pi-hole hands out a single DHCP range, so a cluster spanning two
segments is outside what this models.

Clients learn about it through DHCP, when Pi-hole is the DHCP server and `cluster.dhcp.failover` is
on. Without a virtual IP address every node is advertised individually, which also works: a client
keeps resolving when the node it was talking to stops answering, it just takes a resolver timeout to
notice.

That second form needs the member list written as addresses: IPv4 clients learn the members written
as IPv4 addresses, IPv6 clients the ones written as IPv6 addresses. A DHCP option carries an
address, so a member written as a name cannot go into one and is left out - and a list of names
alone leaves the clients knowing about the serving node and nothing else, which is the outage
failing over exists to prevent. FTL says so in the log. A virtual IP address has no such limitation
and is the better answer either way.

!!! note
    Adding and removing an address needs `CAP_NET_ADMIN`, and the gratuitous ARP and the probe
    before a claim need `CAP_NET_RAW`. FTL holds both.

!!! warning
    `dns.listeningMode = BIND` and a virtual IP address do not go together. In that mode dnsmasq
    binds the addresses it finds when it starts, so an address that arrives afterwards is not one it
    answers on - the address moves, and DNS on it does not. FTL says so in the log when both are
    set. Use `ALL` or `SINGLE` instead.

!!! note
    FTL removes only an address it added itself. One that was already on the interface when
    clustering started is left alone, so pointing `cluster.vip.address` at a node's existing address
    does not take that address away from it.

!!! tip "The web interface on the virtual IP"
    Each node has a certificate of its own, so a browser opening the web interface on the virtual IP
    sees a different one whenever the address moves. A reverse proxy in front of the nodes, with one
    certificate for the name you use, avoids that. `webserver.domain` stays on each node, so set it
    on every node to the name the proxy sends - a node without a password answers an unknown name
    with *403 Access denied*.

#### When FTL considers a node overloaded

With `cluster.loadAware` enabled, FTL checks the host and times a local DNS lookup once per
cluster round. **Both slow DNS and high resource usage must persist for at least 60 seconds.**
Each sample needs a DNS response time of at least 20 ms and at least one host reading in the
busy range. A busy CPU alone cannot trigger a handover.

| Measurement | Busy | Recovered |
| --- | ---: | ---: |
| Local DNS response time | >= 20 ms | < 10 ms |
| One-minute load average divided by CPU count | >= 1.5 | < 1.0 |
| CPU pressure | >= 25% | < 15% |
| Memory pressure | >= 10% | < 5% |
| I/O pressure | >= 20% | < 10% |

For example, a four-core machine with a load average of 8 has a load per CPU of 2. A local
answer in 2 ms leaves its priority unchanged. If answers take 35 ms and the load stays that
high for a minute, FTL lowers its effective DNS priority to zero. A healthy peer can then take
over even if its configured priority is lower.

FTL asks for the IPv4 address of `pi.hole` on `127.0.0.1` using the configured DNS port.
This measures local service without waiting for an upstream resolver. After the first successful
probe, a timeout counts as 250 ms. Before that, a timeout gives no reading. Where Linux exposes
pressure stall information in `/proc/pressure/{cpu,memory,io}`, FTL reads `some avg10`, the
percentage of time over ten seconds that at least one task was waiting for that resource.

**Recovery takes at least five minutes.** Every sample must include a local answer under 10 ms
and at least one host reading. All available host readings must be in the recovered range.
For example, a 15 ms answer neither triggers overload nor counts toward recovery.
If the DNS reading or all four host readings are missing, FTL cannot establish either condition.

- Both transitions require at least three consecutive qualifying samples. A sample that fails
  the relevant criteria or a gap longer than three polling intervals resets the timer.
  `cluster.interval` defaults to ten seconds. Longer intervals can delay either transition.
- A voluntary move requires the winning peer to meet the recovery thresholds for three
  consecutive direct polls and to be free of any overload demotion. If all nodes are busy,
  the holder keeps the address.
- After taking the VIP from a previously observed holder, the new holder waits ten minutes
  before yielding to load or preemption. This prevents the traffic itself from moving the VIP
  back and forth. Failure handling and gravity avoidance still apply during this cooldown.
- Recovery restores the configured priority. A recovered node can reclaim the VIP from a
  healthy peer only if preemption is enabled and its priority is higher.

The thresholds and time windows are fixed in FTL. The configured priority stays unchanged.

#### DNS during a gravity update

Gravity builds the new database in the background while FTL uses the existing one. Moving the
VIP can take longer than the final list reload. Leave `cluster.avoidGravity` at its default of
`false` to avoid moving the address for every observed update. With `cluster.loadAware` on,
sustained slow DNS under pressure can still trigger a handover during an update.

Enable `cluster.avoidGravity` to let a node running gravity yield the VIP to a confirmed peer
without waiting for a minute of overload. The peer must be outside a gravity run and answer the
local DNS probe in under 250 ms. If load detection is also enabled, the stricter recovery
thresholds apply. A node with no suitable successor keeps answering. An update that starts and
finishes between polls can go unnoticed.

#### Checking the election status

In `GET /api/cluster/status`, inspect `cluster.node.election` for the local node and
`cluster.peers[].election` for its peers. Compare `priority` with `effective_priority`.
The flags `overloaded` and `gravity` explain a temporary demotion, and `cooldown` tells you
whether load-driven handover and automatic failback are on hold.

Check `dns_ms`, `load_per_cpu`, `cpu_pressure`, `memory_pressure` and `io_pressure` against
the table above. A `null` measurement is disabled or unavailable. The `healthy` flag reports
the result of the latest local DNS and load checks. A node must still pass the other
handover checks. With both monitoring switches off, `healthy` is false even on a working
resolver. Use `node.vip.held` and
`node.dhcp.active` under `cluster` to see which services the node actually provides.

---

### What happens when a node comes back

A node that was down missed the changes made while it was away. When it returns, the nodes compare
fingerprints, and where those differ they go setting by setting: every setting carries the time it
was last changed, and each node hands the other the settings it holds a newer version of. Two
different settings changed on two nodes while they were apart both survive. A node that was never
configured at all - a fresh install joining an established cluster - holds nothing worth handing
anybody and adopts the cluster's configuration instead.

Two people changing the same setting on two nodes is the one case that cannot be reconciled. The
later change wins, and the cluster ends up on that value. The `node` part of `/api/cluster/status`
shows when each setting was last changed, under `sync.config.items`, and `sync.config.refused`
names the settings of the last push from a peer that this node kept its own value of, and why: not
newer than its own, pinned through the environment, or rejected by a validator. The log says the
same, once per push.

!!! note
    Because the newer change wins, the nodes have to agree on what time it is. A node whose clock is
    more than two seconds away from its peers is not synchronized with until it agrees again, which
    is said in the log and shown in `/api/cluster/status`. Any working NTP setup is enough.

A change that requires FTL to restart - a new DNS port, a changed cache size - restarts the nodes
one after another rather than all at once, and whichever node holds the virtual IP address goes
last.

#### Nodes on different Pi-hole versions

Upgrading a cluster takes as long as it takes, so its nodes will not all be on the same version for
part of that time, and after a rollback the difference can be permanent. It keeps working: a node
ignores what it does not recognize in another's answer, and takes from a configuration only the
settings it knows.

What it does not do is call them identical. The fingerprint the nodes compare covers the *names* of
the settings as well as their values, and two versions do not define quite the same set - so nodes
on different versions show *settings differ* on the cluster page for as long as that lasts, with a
note that they run different versions. Nothing is stuck and nothing is being retried in a loop;
there is simply no answer that would make two different sets of settings identical. It resolves when
they are on the same version.

For the same reason a node keeps the timestamps of its settings across an upgrade rather than
treating the new version's settings as an edit somebody made. The practical advice is the ordinary
one: upgrade the nodes in one go where you can, and expect the page to say they differ while you are
part way through.

A Pi-hole too old to cluster answers the other nodes but does not accept them, and that is treated as
a node that may be handing out leases under its own settings - because it is, and it publishes nothing
that would say either way. So no node takes DHCP over while a member is refusing it, however many of
the others have been upgraded. That is deliberate: the alternative is a second DHCP server on the
range halfway through your upgrade. It also means DHCP failover does not start working until every
member is on a version that clusters - including a member that is simply switched off from clustering,
or one whose `cluster_secret` does not match. The log says which node it is.

#### Rolling a node back to a Pi-hole without clustering

**Leave the cluster on a node before you roll it back below the version clustering appeared in.**

A Pi-hole that does not know these settings rewrites `pihole.toml` without them, which is what any
downgrade does with settings a newer version added. The member list and the rest of the cluster
configuration are gone from that node, and there is nothing the newer FTL can do about it on its way
out.

One setting is worth knowing about before it happens. `dhcp.active` is not part of what the cluster
keeps in step - each node holds its own - but on a cluster with DHCP failover it is the cluster that
switches it on, on the node it elects to serve. It is an ordinary setting in the file, so it lives
through the rollback while the clustering that decided it does not, and the node comes back serving
DHCP by itself, next to whichever node the remaining cluster elects. Two DHCP servers on one network
hand out conflicting leases.

Leaving first avoids all of it: the node hands DHCP back to a node that can take it, tells the others
to drop it, and switches clustering off before it goes.

---

### How the nodes authenticate

Every request between nodes is signed with HMAC-SHA256 using a key derived from the shared secret,
covering the method, the path, the sender, the intended recipient, a sequence number and the body.
The answers are signed back with a second derived key naming the node that wrote them.

This means the secret itself never travels, a request cannot be replayed or aimed at a different
node than it was signed for, and a node cannot be lied to about who is running DHCP - even on a
plain `http://` cluster or one where TLS verification is off.

A node authenticated this way may read `/api/cluster/...` and hand over a configuration through
`PATCH /api/config`, and nothing else. It never receives a session, so a peer cannot reach the
Teleporter archive, read the full configuration, or use the web interface. The two endpoints that
hand a cluster over - `POST /api/cluster/enroll` and `POST /api/cluster/join` - are closed to it
altogether: they need the web interface password over an encrypted connection.

---

### Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `cluster.enabled` | `false` | Is this Pi-hole part of a cluster? On its own this changes nothing on the machine - the features below are separate switches |
| `cluster.name` | hostname | How this node calls itself in logs and to its peers |
| `cluster.members` | `[]` | The web interface URLs of all nodes, this one included, at most eight |
| `cluster.priority` | `100` | Local preference for DNS and DHCP, from 0 to 65535. Higher values win. |
| `cluster.preempt` | `false` | Allow a higher-priority node to reclaim a role. Synchronized. |
| `cluster.loadAware` | `false` | Let an overloaded node yield the VIP independently of DHCP. Synchronized. |
| `cluster.avoidGravity` | `false` | Let a node running gravity yield the VIP independently of DHCP. Synchronized. |
| `cluster.interval` | `10` | Seconds between rounds. Also how long a peer may take to answer: a fifth of it, and never under two seconds |
| `cluster.tls.ca` | `""` | A CA bundle of your own. Empty means the peers are identified by their public keys, and joining needs the other node's fingerprint |
| `cluster.sync.credentials` | `true` | Let the passwords and the two-factor secret travel with the rest. Only ever while every member is an `https://` one |
| `cluster.dhcp.failover` | `false` | Hand DHCP over when the serving node fails |
| `cluster.vip.address` | `""` | An address that follows whichever node the clients should use, synchronized |
| `cluster.vip.interface` | `""` | The interface it is placed on, local; empty means the one with the default route |
