## Establish connection from A to B
- A sends a <a href="OSPF-Headers#hello-packet">hello packet</a> to B.
- B sends an <a href="OSPP-Headers#link-state-acknowledgement-packet">Link State Acknowledgement Packet</a> to A.

Notes:
- `HelloInterval` and `RouterDeadInterval` must be equal for both A and B.
- Must be established bi-directional.

## Maintain connection from A to B
A sends a <a href="OSPF-Headers#hello-packet">hello packet</a> every `HelloInterval` seconds.

Notes:
- Must be maintained bi-directional.

## Database exchange from A to B
- A sends a series of <a href="OSPF-Headers#database-description-packet">Database Description Packets</a> to B.
- B sends an <a href="OSPP-Headers#link-state-acknowledgement-packet">Link State Acknowledgement Packet</a> to A (also see <a href="LSA-Protocols#check-acknowledgement">this</a>).

