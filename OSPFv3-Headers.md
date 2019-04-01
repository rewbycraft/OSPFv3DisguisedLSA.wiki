## General OSPF header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.1">OSPF-5340 appendix A.3.1</a>
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Version    |     Type      |         Packet length         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           Router ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            Area ID                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |  Instance ID  |    Reserved   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### Version
Size: `8 bits`\
Version ID. Must be `3`.

### Type
Size: `8 bits`

| **Type** | **Packet** |
|:--------:|:---------- |
| 1 | <a href="#hello-packet">Hello</a> |
| 2 | <a href="#database-description-packet">Database Description</a> |
| 3 | <a href="#link-state-request-packet">Link State Request</a> |
| 4 | <a href="#link-state-update-packet">Link State Update</a> |
| 5 | <a href="#link-state-acknowledgement-packet">Link State Acknowledgement</a> |

### Packet Length
Size: `16 bits`\
The length of the OSPF protocol packet in bytes, including the header.

### Router ID
Size: `32 bits`\
The ID of the source router.

### Area ID
Size: `32 bits`\
The ID of the area of the source and target router.
In our case, use `0` (backbone).

### Checksum
Size: `16 bits`\
Link: <a href="https://tools.ietf.org/html/rfc2460#section-8.1">OSPF-2460 section 8.1</a>\
Checksum field used for error checking. See <a href="OSPFv3-Protocol#checksum-calculation">OSPFv3 Protocol - Checksum Calculation</a> for more info.

### Instance ID
Size: `8 bits`\
Must be `0`.

### Reserved
Size: `8 bits`\
Fields reserved for extension. **Should** be `0`, **must** be ignored.


## Hello Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.2">OSPF-5340 appendix A.3.2</a>\
<a href="#Type">Type</a> = `1`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Interface ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Rtr Priority |                     Options                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|        HelloInterval          |       RouterDeadInterval      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Designated Router ID                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Backup Designated Router ID                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Neighbor ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              ...                              |
```
### Interface ID
Size: `32 bits`\
Must be equal for all routers in our network.
Is session dependent.

### Rtr Priority
Size: `8 bits`\
Router priority. In our case, use `1`.

### Options
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.2">OSPF-5340 appendix A.2</a>\
Size: `24 bits`
```
 0                   1                     2
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5  6 7 8  9 0 1 2 3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+--+-+-+--+-+-+-+-+--+
|              0              |AF|*|*|DC|R|N|x|E|V6|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+--+-+-+--+-+-+-+-+--+
```
**AF bit**: Must be set if it supports IPv6.\
**\* bit**: Reserved for migration of OSPFv2 protocol.\
**DC bit**: Describes handling of demand circuits. (?)\
**R bit**: Router bit. Set if, then the originator is an active router.\
**N bit**: Set if the router is attached to an NSSA.\
**x bit**: Deprecated. Must be `0`, must not be read.\
**E bit**: Describes AS-external LSA flooding. (?)\
**V6**: If not set, then this router should be excluded from IPv6 routing calculations.\
In our case, use:
`0b0001 0001 0011` = `0x000113`

### Hello Interval
Size: `16 bits`\
The number of seconds between this router's Hello packets.
In our case, use `10`.

### Router Dead Interval
Size: `16 bits`\
The number of seconds before declaring a silent router down.
In our case, use `40`.

### Designated Router ID
Size: `32 bits`\
In our case, use `0.0.0.0`.

### Backup Designated Router ID
Size: `32 bits`\
In our case, use `0.0.0.0`.

### Neighbor ID
Size: `32 bits`\
List of all neighbors on this link (should be only one neighbor in our case).

### ...
The `Neighbor ID` field might be repeated several times (not completely sure).


## Database Description Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.3">OSPF-5340 appendix A.3.3</a>\
<a href="#Type">Type</a> = `2`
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
|                              LSAs                             |
|                              ...                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              ...                              |
```
### Options
Size: `24 bits`\
See <a href="#options">Options</a> for more info.

### Interface MTU
Link: <a href="https://tools.ietf.org/html/rfc1191#page-17">OSPF-1191 table 7-1</a>\
Size: `16 bits`\
The size in bytes of the largest IPv6 datagram that can be sent out to the associated interface without fragmentation.

### Database Options
Size: `16 bits`
```
 0                   1
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+--+
|            0            |I|M|MS|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+--+
```
**I-bit**: Init bit. If set, then it is the first packet.\
**M-bit**: More bit. If set, then there are more packet.\
**MS-bit**: Master/slave bit. If set, then the router is the master during the exchange.

### DD sequence number
Size: `32 bits`\
Used to sequence the collection of Database Description packets.
Initial value should be unique, then increments until complete.

### LSAs
Contains the <a href="LSA-Headers">LSA Headers</a> describing the database, so without sub-LSA headers.

### ...
The `LSAs` field might be repeated several times.


## Link State Request Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.4">OSPF-5340 appendix A.3.4</a>\
<a href="#Type">Type</a> = `3`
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
|                              ...                              |
```
### LS Type
Size: `16 bits`\
See <a href="LSA-Headers#ls-type">LSA Headers - LS Type</a> for more info.

### Link State ID
Size: `32 bits`\
See <a href="LSA-Headers#link-state-id">LSA Headers - Link State ID</a> for more info.

### Advertising Router
Size: `32 bits`\
The <a href="#router-id">Router ID</a> of the originating router.

### ...
This entire header might be repeated several times.


## Link State Update Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.5">OSPF-5340 appendix A.3.5</a>\
<a href="#Type">Type</a> = `4`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             #LSAs                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              LSAs                             |
|                              ...                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              ...                              |
```
### \#LSAs
Size: `32 bits`\
The number of LSAs included in the update.

### LSAs
All LSAs. See <a href="LSA-Headers">LSA Headers</a> for more info.

### ...
The `LSAs` field might be repeated several times.


## Link State Acknowledgement Packet
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.3.6">OSPF-5340 appendix A.3.6</a>\
<a href="#Type">Type</a> = `5`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              LSAs                             |
|                              ...                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              ...                              |
```
### LSAs
See <a href="LSA-Headers">LSA Headers</a> for more info.

### ...
The `LSAs` field might be repeated several times.
