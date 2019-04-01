## General notes
- If not specified, then the IPv6 destination address must be `ff02::5` (reserved address for OSPF-flooding).
- In the described interactions, the router `A` will be the router which wants to take the action described, and a router `B` will be on the receiving side of the link (if there is a need for such a router).


## Establish connection
Describes how a new router `A` establishes a new connection in the network. This process is repeated for <b>every</b> new established link.
- The new router `A` floods a <a href="OSPFv3-Headers#hello-packet">Hello Packet</a>.
- Directly connected routers flood a <a href="OSPFv3-Headers#hello-packet">Hello Packet</a> with the <a href="OSPFv3-Headers#neighbor-id">Active Neighbor</a> field set to the <a href="OSPFv3-Headers#router-id">Router ID</a> of `A`.
- For every of these <a href="OSPFv3-Headers#hello-packet">Hello Packets</a> received by `A` from a directly connected router (defined in config), update the database (see <a href="#update-database">Update Database</a>)

Notes:
- `HelloInterval` and `RouterDeadInterval` must be equal for all routers in the (stub) network.


## Maintain Connection
Every router floods a <a href="OSPFv3-Headers#hello-packet">Hello Packet</a> every `HelloInterval` seconds.

Notes:
- `HelloInterval` (default is 10 sec) and `RouterDeadInterval` (default is 40 sec) must be equal for all routers in the (stub) network.
- Must be maintained bi-directional.
- Other routers assume that this router is down after not receiving a <a href="OSPFv3-Headers#hello-packet">Hello Packet</a> for `RouterDeadInterval` seconds.


## Update Database
Describes how two routers exchange their databases. Note that <b>all</b> messages do <b>not</b> use the flooding IPv6 address, but the address of the actual destination router as destination address (including the update packets).
- `A` send an empty <a href="OSPFv3-Headers#database-description-packet">Database Description Packet</a> and use the flags for <a href="OSPFv3-Headers#database-options">init, more, and master</a>.
- `<optional>` `B` sends a similar <a href="OSPFv3-Headers#database-description-packet">Database Description Packet</a>.
- For this session, the router with the lowest <a href="OSPFv3-Headers#dd-sequence-number">DD Sequence Number</a> will be the master. The slave session will be destroyed, if there is any.
- The slave router sends it's entire database in one or more <a href="OSPFv3-Headers#database-description-packet">Database Description Packets</a> (only the LSA headers).
- The master now does the same.
- The master sends a <a href="OSPFv3-Headers#link-state-request-packet">LS Request Packet</a> containing the headers of all packets it doesn't have (i.e. not in it's database, or other packets are newer).
- The slave acknowledges with an empty <a href="OSPFv3-Headers#database-description-packet">Database Description Packet</a>.
- The slave sends a <a href="OSPFv3-Headers#link-state-request-packet">LS Request Packet</a> with containing the headers of all packets it doesn't have.
- The slave sends a <a href="OSPFv3-Headers#link-state-update-packet">LS Update Packet</a> containing the detailed information of the packets specified by the <a href="OSPFv3-Headers#link-state-request-packet">LS Request Packet</a> previously send by the master.
- The master does the same.
- Both `A` and `B` send a <a href="OSPFv3-Headers#link-state-acknowledgement-packet">LS Acknowledgement Packet</a> containing the headers the received data.

Notes:
- The last <a href="OSPFv3-Headers#link-state-acknowledgement-packet">LS Acknowledgement Packet</a> can be queued and send later instead of directly.
- Acknowledgment Packets from multiple requests can be combined or split into multiple Acknowledgement Packets.


## Flooding LS Updates
Describes link states updates after initialization.
- Router `A` sends a <a href="OSPFv3-Headers#link-state-update-packet">LS Update Packet</a> to all known neighbors.
- All other routers acknowledge and propagate the packet as described in <a href="LSA-Protocol#check-acknowledgement">LSA Protocols - Check Acknowledgement</a>.
Special case (fight back mechanism): see <a href="LSA-Protocol#receiving-self-originated-lsas">LSA Protocol - Receiving Self Originated LSAs</a>.
