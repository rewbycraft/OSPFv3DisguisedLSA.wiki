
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
Link: https://sites.google.com/site/amitsciscozone/home/important-tips/ipv6/ospf \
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
|  3  | `0x2003` | Inter-Area Prefix LSA |
|  4  | `0x2004` | Inter-Area Router LSA |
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
<a href="https://en.wikipedia.org/wiki/Fletcher%27s_checksum">Fletcher's checksum</a> of the complete contents of the LSA, including the header, excluding the age field.\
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

### Length
The length in bytes of the LSA. Includes the 20-byte LSA header.


