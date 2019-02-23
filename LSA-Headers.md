
## General LSA Header
Link: https://tools.ietf.org/html/rfc5340#appendix-A.4.2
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
Link: https://tools.ietf.org/html/rfc5340#appendix-A.4.2.1 \
Indicates function performed by LSA. Uses the following structure:
```
  0                             1
  0  1  2  3  4  5  6  7  8  9  0  1  2  3  4  5
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
| U|S2|S1|           LSA Function Code          |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
```
Here:\
**Flag U**: How to handle unknown LSA. If set, then treat the LSA as if it had link-local flooding scope. If not set, then store and flood LSA.\
**Flag S1 and S2**: Flooding scope of LSA.

| **S2** | **S1** | **Description**     |
|:------:|:------:|:------------------- |
|    0   |    0   | Link-local flooding |
|    0   |    1   | Area scope flooding |
|    1   |    0   | AS scope flooding   |
|    1   |    1   | Reserved            |

**LSA Function Code**

| **LSA Function<br>Code** | **LS Type** | **Description** |
|:---:|:--------:|:--------------------- |
|  1  | `0x2001` | Router LSA            |
|  2  | `0x2002` | Network LSA           |
|  3  | `0x2003` | Inter-Area-Prefix LSA |
|  4  | `0x2004` | Inter-Area-Router LSA |
|  5  | `0x4005` | AS-External LSA       |
|  6  | `0x2006` | Group Membership LSA  |
|  7  | `0x2007` | Type-7 (NSSA) LSA     |
|  8  | `0x0008` | Link LSA              |
|  9  | `0x2009` | Intra-Area Prefix LSA |

### Link State ID
The ID of the originating router.

### Advertising router
The Router ID (see General Header, Router ID) of the originating router.

### LS Sequence Number
The sequence number of the LSA. By default, this value is incremented after every `Link State Update` message being sent.

### LS Checksum
Link: https://tools.ietf.org/html/rfc905 (annex B)\
<a href="https://en.wikipedia.org/wiki/Fletcher%27s_checksum">Fletcher's checksum</a> of the complete contents of the LSA, including the header, excluding the age field. Note that all calculations are in **one's complement notation**. Also, the initial value of the checksum field is 0.
```
uint8_t[] msg = ...;
int L = msg.length;
int n = position of the first octet of the checksum parameter.
uint8_t C1 = 0, C2 = 0;
for (int i = 0; i < L; i++) {
    C0 = (C0 + msg[i]) mod 255;
    C1 = (C1 + C0) mod 255;
}
uint8_t X = -C1 + (L - n  ) * C0
uint8_t Y =  C1 - (L - n+1) * C0
return (u_int16) (X << 8) | Y;
```
See the note in <a href="https://tools.ietf.org/html/rfc905">annex B.4.3</a> over checking the checksum.

### Length
The length in bytes of the LSA. Includes the 20-byte LSA header.


## Router LSA Header
Link: https://tools.ietf.org/html/rfc5340#appendix-A.4.3 \
`LS Type` = `0x2001`
```
 0                    1                   2                   3
 0 1 2 3  4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Pre-options  |            Options                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     Type      |       0       |           Metric              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Interface ID                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Neighbor Interface ID                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Neighbor Router ID                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            ...                                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     Type      |       0       |          Metric               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Interface ID                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Neighbor Interface ID                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Neighbor Router ID                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           ...                                 |
```
### Pre-options
The first 8 bits before the options:
```
 0 1 2 3  4 5 6 7
+-+-+-+--+-+-+-+-+
|  0  |Nt|x|V|E|B|
+-+-+-+--+-+-+-+-+
```
**Nt bit**: if set, then this router is an NSSA border router.\
**x bit**: deprecated. Should be set to 0 **and ignored when received**.\
**B bit**: if set, then the router is an area border router.\
**E bit**: if set, then the router is an AS boundary router.\
**V bit**: if set, then the router is an endpoint of one or more fully adjacent virtual links.

### Options
Link: https://tools.ietf.org/html/rfc5340#appendix-A.2 \
See <a href="../OSPF-Headers#options">OSPF Headers - Options</a> for more info.

### Type
| **Type** | **Description** |
|:---:|:------------------------------------------ |
|  1  | Point-topoint connection to another router |
|  2  | Connection to a transit network            |
|  3  | Reserved                                   |
|  4  | Virtual link                               |

### Metric
Cost of using this router interface for outbound traffic.

### Interface ID
See <a href="../OSPF-Headers#interface-id">OSPF Headers - Interface ID</a> for more info.

### Neighbor Interface ID
The <a href="../OSPF-Headers#interface-id">interface ID</a> of the neighbor which is connected to the link described by the LSA.

### Neighbor Router ID
The <a href="../OSPF-Headers#router-id">router ID</a> of the neighbor which is connected to the link described by the LSA.


## Network LSA
Link: https://tools.ietf.org/html/rfc5340#appendix-A.4.4 \
`LS Type` = `0x2002`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       0       |                  Options                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Attached Router                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                              ...                              |
```
### Attached Router
The <a href="../OSPF-Headers#router-id">router ID</a> of each of the routers attached to the link.

### Options
See <a href="../OSPF-Headers#options">OSPF - Options</a> for more info.


## Inter-Area-Prefix-LSA
Link: https://tools.ietf.org/html/rfc5340#appendix-A.4.5 \
Link: https://tools.ietf.org/html/rfc5340#appendix-A.4.1 \
`LS Type` = `0x2003`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      0        |                  Metric                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| PrefixLength  | PrefixOptions |              0                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Address Prefix                         |
|                              ...                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### Metric
Link: https://tools.ietf.org/html/rfc5340#appendix-C.2 \
The cost of the route.

### PrefixLength
Length of unpadded subnet prefix.

### PrefixOptions
We should use `###? 1#00`
```
 0  1  2  3  4  5  6  7
+--+--+--+--+--+-+--+--+
|  |  |  |DN| P|x|LA|NU|
+--+--+--+--+--+-+--+--+
```
**NU bit**: No unicast bit. If set, then exclude prefix from IPv6 unicast calculations.\
**LA bit**: Local address bit. If set, then the prefix is an IPv6 interface address of the Advertising router.\
**x bit**: Depreciated. Should be set to 0, must never be ignored.\
**P bit**: Propagate bit. Set on NSSA area prefixes that should be readvertised by the translating NSSA area border.\
**DN bit**: Not completely clear, but has something to do with ignoring border router discovery. In our case, should be 0 (https://tools.ietf.org/html/rfc4576#section-4).

### Address Prefix
Subnet prefix. Padded with zeroes.\
An encoding of the prefix itself as an even multiple of 32-bit words, padding with zeroes as necessary. This encoding consumes ((PrefixLength + 31) / 32) 32 bit words.


## Inter-Area-Router-LSA
`LS Type` = `0x2004`
These LSAs describe routes to AS boundary routers in other areas.
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       0       |                   Options                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       0       |                   Metric                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Destination Router ID                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Options
See <a href="../OSPF-Headers#Options">OSPF Headers - Options</a> for more info.

### Metric 
The cost of the route. Expressed in the same units as the interface costs in <a href="#router-LSA-header">Router LSA</a>.

