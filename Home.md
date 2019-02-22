# Headers
## IPv6 header
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Ver  | Traffic Class |              Flow Label               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Payload Length        |  Next Header  |   Hop Limit   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                                                             -+
|                                                               |
+-                        Source Address                       -+
|                                                               |
+-                                                             -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                                                             -+
|                                                               |
+-                     Destination Address                     -+
|                                                               |
+-                                                             -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Ver (4 bits)
Version field. Must be 6.

### Trafic Class (6 + 2 bits)
Use `1100 0000`
Consists of two fields:
#### Differentiated Services (DS) (6 bits)
Use `1100 00`
#### Explicit Congestion Notification (ECN) (2 bits)
Congestion handling bits. For our case, must be 0.

### Flow Label (20 bits)
### Payload Length (16 bits)
### Next Header (8 bits)
### Hop Limit (8 bits)

### Source Address (128 bits)
The IP-address of the source of the packet.

### Destination Address (128 bits)
The IP-address of the destination of the packet.


## General OSPF header
Link: https://tools.ietf.org/html/rfc5340#appendix-A.3.1 \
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

### Version (8 bits)
Version ID. Must be 3.

### Type (8 bits)
1. Hello packet
2. Database Description
3. Link State Request
4. Link State Update
5. Link State Acknowledgement

### Packet Length (16 bits)
The length of the OSPF protocol packet in bytes, including the header.

### Router ID (32 bits)
The ID of the source router.

### Area ID (32 bits)
The ID of the area of the source and target router.
In our case, use 0 (backbone).

### Checksum (16 bits)
Default IPv6 checksum (add everything mod 16, one's complement). Consists of:
- "pseudo-header" of IPv6 header fields. **TODO: see section 8.1 in doc**. Use:
    - `Upper-Layer Packet Length` (`payload length`???) = `Packet length`
    - `Next header` = 89
- This OSPF packet header. Use:
    - `Checksum` = 0

### Instance ID (8 bits)
Must be 0.

### Reserved (8 bits)
Fields reserved for extension. **Should** be 0, **must** be ignored.


## Hello Packet (type 1)
Link: https://tools.ietf.org/html/rfc5340#appendix-A.3.2 \
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Interface ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Rtr Priority |                     Options                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|        10                     |       RouterDeadInterval      |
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

### Rtn Priority
Return priority. In our case, use 1.

### Options
In our case, use:
`0001 0001 0011` = `0x000113`

### Hello Interval
The number of seconds between this router's Hello packets.
In our case, use 10.

### Router Dead Interval
The number of seconds before declaring a silent router down.
In our case, use 40.

### Designated Router ID
In our case, use 0.0.0.0.

### Backup Designated Router ID
In our case, use 0.0.0.0.

### Neighbor ID
List of all neighbors on this link. (should be only one neighbor in our case).


## Database Description Packet (type 2)
Link: https://tools.ietf.org/html/rfc5340#appendix-A.3.3 \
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

### Options (24 bits)
Same as Hello packet.

### Interface MTU (16 bits)
The size in bytes of the largest IPv6 datagram that can be sent out to the associated interface without fragmentation. **TODO**

### Database Options (16 bits)
Use: `0000 0000 0000 0 I M MS`
With:
**I-bit**: Init bit. 1 if it is the first packet.
**M-bit**: More bit. 1 if there are more packet.
**MS-bit**: Master/slave bit. 1 if the router is the master during the exchange.

### DD sequence number (32 bits)
Used to sequence the collection of Database Description packets.
Initial value should be unique, then increments until complete.

### LSA
LSA, see _General LSA Header_ and _LSA_ sections.


## Link State Request Packet (type 3)
link: https://tools.ietf.org/html/rfc5340#appendix-A.3.4 \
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
link: https://sites.google.com/site/amitsciscozone/home/important-tips/ipv6/ospf \
Indicates function performed by LSA. Uses the following structure:
```
  0                             1
  0  1  2  3  4  5  6  7  8  9  0  1  2  3  4  5
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
| U|S2|S1|           LSA Function Code          |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
```
Here:\
**Flag U**: How to handle unknown LSA. If 1, then treat the LSA as if it had link-local flooding scope. If 0, then store and flood LSA.\
**Flag S1 and S2**: Flooding scope of LSA.\

| **S2** | **S1** | **Description**     |
|:------ |:------ |:------------------- |
|    0   |    0   | Link-local flooding |
|    0   |    1   | Area scope flooding |
|    1   |    0   | AS scope flooding   |
|    1   |    1   | Reserved            |

**LSA Function Code**\

| **LSA Function<br>Code** | **LS Type** | **Description** |
|:---:|:--------:|:--------------------- |
|  1  | `0x2001` | Router LSA            |
|  2  | `0x2002` | Network LSA           |
|  3  | `0x2003` | Inter-Area Prefix LSA |
|  4  | `0x2004` | Inter-Area Router LSA |
|  5  | `0x4005` | AS-External LSA       |
|  6  | `0x2006` | Group Membership LSA  |
|  7  | `0x2007` | Type-7 (NSSA) LSA     |
|  8  | `0x0008` | Link LSA              |
|  9  | `0x2009` | Intra-Area Prefix LSA |


### Link State ID
Used for unique identifiability.

### Advertising Router
The originating router.


## Link State Update Packet (type 5)
link: https://tools.ietf.org/html/rfc5340#appendix-A.3.5 \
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
All LSAs. See LSA header for more info.

## Link State Acknowledgement Header
link: https://tools.ietf.org/html/rfc5340#appendix-A.3.6 \
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                                                             -+
|                                                               |
+-                                                             -+
|                              LSA                              |
+-                                                             -+
|                                                               |
+-                                                             -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              ...                              |
```


## General LSA Header
link: https://tools.ietf.org/html/rfc5340#appendix-A.4.2 \
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           LS Age              |           LS Type             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Link State ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Advertising Router                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    LS Sequence Number                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|        LS Checksum            |             Length            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
Each LSA is uniquely identifiable by the Link State ID, LS type and Advertising Router.

### LS Age
The time in seconds since the LSA was originated.

### LS Type
The field for indicating the type of LSA.
**TODO**

### Link State ID
The ID of the originating router.

### Advertising router
The Router ID (see General Header, Router ID) of the originating router.

### LS Sequence Number
The sequence number of the LSA. By default, this value is incremented after every `Link State Update` message being sent.

### LS checksum
Fletcher checksum of the complete contents of the LSA, including the header, excluding the age field.


### Length
The length in bytes of the LSA. Includes the 20-byte LSA header.


# LSA
## LSA Flooding
link: https://tools.ietf.org/html/rfc2328#section-13 \
Here is described how the flowing of an LSA works. If an LSA is discarded, then the routine stops immediately.
1. If the checksum is invalid, then discard LSA.
2. If `LS Type` is unknown, then discard LSA.
3. If `LS Type` = 5 (AS-external-LSA), and area is stub, then discard LSA.
4. If `LS Age` = `MaxAge`, no instance in link state database, and none of the router's neighbors are in states `Exchange` or `Loading`, then acknowledge and discard LSA.
5. If no instance in the database or the received LSA is more recent, then:
    1. There is an instance in the database and this instance was added/updated less than `MinLSArival` seconds ago, then discard LSA.
    2. Otherwise, flood LSA.
    3. Remove current database copy from all neighbors' Link state retransmission lists.
    4. Install new LSA in the link state database. Might schedule routing update.
    5. Possibly acknowledge LSA by sending Link State Acknowledge packed back (see _Send acknowledgement_ section below).
    6. If LSA was originated by the receiving router, then activate fight back if needed.
6. Else, if there is an instance of the LSA on the neighbor's link state request list, then send an error message back and stop processing all waiting packets.
7. Else, if the received LSA is the same instance as in the database (see _LSA Priority and Equality_ section below), then:
    1. If an acknowledgment is expected from this source, treat it as an acknowledgment.
    2.  Possibly acknowledge LSA by sending Link State Acknowledge packed back (see _Send acknowledgement_ section below).
8. Else, (database instance is more recent) if the database instance has `LS age` = `MaxAge` (sequence number is wrapping), then discard LSA without acknowledging it.\
9. Else, if the database instance has not yet been sent in a Link State Update within the last `MinLSArival` seconds, send the database instance back in a Link State Update Packet directly to the sending neighbor. 

## LS sequence number
link: https://tools.ietf.org/html/rfc2328#section-12 (section 12.1.6)\
- The sequence number `-N = 0x80000000` is reserved. The smallest and oldest sequence number is therefore `-N + 1 = 0x80000001 = InitialSequenceNumber`.
- When attempting to increment `0x7fffffff = MaxSequenceNumber`, the current instance of LSA must first be flushed from the routing domain. Do not database instance on the neighbor's Link State Retransmission List, and do not acknowledge the received LSA.


## LSA Priority and Equality
link: https://tools.ietf.org/html/rfc2328#section-13 (section 13.1)\
An LSA is regarded newer if (in order):
1. `LS sequence number` is newer.
2. `LS Checksum` is higher
3. `this.LA Age` = `MaxAge` and `other.LS Age` != `MaxAge`
4. `other.LS age` - `this.LS age` > `MaxAgeDiff`\
If none of these hold, then the two LSAs are regarded equal.


## Install LSA
link: https://tools.ietf.org/html/rfc2328#section-13 (section 13.12\
Only install when at least one of the following holds:
- The LSAs Option fields have changed.
- One of the LSA instances has `LS Age` set to `MaxAge`, and the other does not.
- The length field of the LSA header has changed.
- The body of the LSA (anything outside the LSA header) has changed. This includes `LS Sequence Number` and `LS Checksum`.
If the LSAs are different, (according to the rules above), then the routing table will be updated.

## Check Acknowledgement
<table>
  <tr>
    <td></td>
    <td colspan="2"><b>Action taken</b></td>
  </tr>
  <tr>
    <td><b>Circumstances</b></td>
    <td><b>Backup</b></td>
    <td><b>All other states</b></td>
  </tr>
  <tr>
    <td>Flooded back to receiving
      <br>interface</td>
    <td>No ack sent</td>
    <td>No ack sent</td>
  </tr>
  <tr>
    <td>LSA was newer than database,
      <br>but not flooded back to
      <br>the receiving interface</td>
    <td>Send delayed ack if received from
      <br>`Designated Router`
      <br>Otherwise do nothing.</td>
    <td>Send delayed ack</td>
  </tr>
  <tr>
    <td>LSA is a duplicate, and was
      <br>treated as an implied ack</td>
    <td>Send delayed ack</td>
    <td>No ack sent</td>
  </tr>
  <tr>
    <td>LSA is a duplicate, and was
      <br>not treaded as implied ack</td>
    <td>Send direct ack</td>
    <td>Send direct ack</td>
  </tr>
  <tr>
    <td>LSAs `LS age` is equal to `MaxAge`,
      <br>there is no current instance of
      <br>the LSA in the database, and none
      <br>of the router's neighbors are in
      <br> thestates `Exchange` or `Loading`</td>
    <td>Send direct ack</td>
    <td>Send direct ack</td>
  </tr>
</table>


## Receiving self-originated LSAs
If the LSA is newer than the last instance, then advance the LSAs `LS Sequence Number` one past the received sequence number, and originate a new instance of the LSA.
