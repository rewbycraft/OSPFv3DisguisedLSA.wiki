## General OSPF header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.1">OSPF-5340 appendix A.3.1</a>
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Version    |     Type      |         Packet length         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Router ID                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          Area ID                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Checksum             |  Instance ID  |    Reserved   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Version
Version ID. Must be 3.

### Type
| **Type** | **Description** |
|:--------:|:--------------- |
| 1 | <a href="#hello-packet">Hello</a> |
| 2 | <a href="#database-description-packet">Database Description</a> |
| 3 | <a href="#link-state-request-packet">Link State Request</a> |
| 4 | <a href="#link-state-update-packet">Link State Update</a> |
| 5 | <a href="#link-state-acknowledgement-packet">Link State Acknowledgement</a> |

### Packet Length
The length of the OSPF protocol packet in bytes, including the header.

### Router ID
The ID of the source router.

### Area ID
The ID of the area of the source and target router.
In our case, use 0 (backbone).

### Checksum
Default IPv6 checksum (add everything mod 16, one's complement). Consists of:
- "pseudo-header" of IPv6 header fields. **TODO: see section 8.1 in doc**. Use:
    - `Upper-Layer Packet Length` (`payload length`???) = `Packet length`
    - `Next header` = 89
- This OSPF packet header. Use:
    - `Checksum` = 0

### Instance ID
Must be 0.

### Reserved
Fields reserved for extension. **Should** be 0, **must** be ignored.


## Hello Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.2">OSPF-5340 appendix A.3.2</a>\
<a href="#Type">Type</a> = 1
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Interface ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Rtr Priority |                     Options                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|             10                |       RouterDeadInterval      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Designated Router ID                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Backup Designated Router ID                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Neighbor ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            ...                                |
```
### Interface ID
Must be equal for all routers in our network.
Is session dependent.

### Rtr Priority
Router priority. In our case, use 1.

### Options
In our case, use:
`0b0001 0001 0011` = `0x000113`

### Hello Interval
The number of seconds between this router's Hello packets.
In our case, use `10`.

### Router Dead Interval
The number of seconds before declaring a silent router down.
In our case, use 40.

### Designated Router ID
In our case, use 0.0.0.0.

### Backup Designated Router ID
In our case, use 0.0.0.0.

### Neighbor ID
List of all neighbors on this link (should be only one neighbor in our case).


## Database Description Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.3">OSPF-5340 appendix A.3.3</a>\
<a href="#Type">Type</a> = 2
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       0       |                  Options                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|        Interface MTU          |        Database Options       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    DD sequence number                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                                                             -+
|                                                               |
+-                                                             -+
|                            LSA                                |
+-                                                             -+
|                                                               |
+-                                                             -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            ...                                |
```

### Options
See <a href="#options">Options</a> for more info.

### Interface MTU
The size in bytes of the largest IPv6 datagram that can be sent out to the associated interface without fragmentation. **TODO**

### Database Options
Use: `0b0000 0000 0000 0 I M MS`
With:
**I-bit**: Init bit. 1 if it is the first packet.
**M-bit**: More bit. 1 if there are more packet.
**MS-bit**: Master/slave bit. 1 if the router is the master during the exchange.

### DD sequence number
Used to sequence the collection of Database Description packets.
Initial value should be unique, then increments until complete.

### LSA
See <a href="LSA-Headers">LSA Headers</a> for more info.


## Link State Request Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.4">OSPF-5340 appendix A.3.4</a>\
<a href="#Type">Type</a> = 3
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|              0                |           LS Type             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Link State ID                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Advertising Router                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                 ...                           |
```
Each LSA requested is specified by its `LS Type`, `Link State ID` and `Advertising Router`
### LS Type
See <a href="LSA-Headers#ls-type">LSA Headers - LS Type</a> for more info.

### Link State ID
Used for unique identifiability.

### Advertising Router
The originating router.


## Link State Update Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.5">OSPF-5340 appendix A.3.5</a>\
<a href="#Type">Type</a> = 4
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           #LSAs                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                           LSAs                              -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             ...                               |
```
### \#LSAs
The number of LSAs included in the update.

### LSAs
All LSAs. See <a href="LSA-Headers">LSA Headers</a> for more info.


## Link State Acknowledgement Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.6">OSPF-5340 appendix A.3.6</a>
<a href="#Type">Type</a> = 5
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                                                             -+
|                                                               |
+-                                                             -+
|                              LSAs                             |
+-                                                             -+
|                                                               |
+-                                                             -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              ...                              |
```
### LSAs
See <a href="LSA-Headers">LSA Headers</a> for more info.