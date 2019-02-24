## Checksum Calculation
Link: <a href="https://tools.ietf.org/html/rfc2460#section-8.1">OSPG-2460 section 8.1</a>\
The checksum is calculated by adding the following values in mod 16 using one's complement:
- <a href="#ipv6-pseudo-header">IPv6 Pseudo Header</a>
- The full <a href="OSPF-Headers">OSPF Header</a>, including the entire contents.
Note: the checksum field of the <a href="OSPF-Header#general-ospf-header">OSPF Header</a> is set to `0` before the computation.

## IPV6 Pseudo Header
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                                                               +
|                                                               |
+                         Source Address                        +
|                                                               |
+                                                               +
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                                                               +
|                                                               |
+                      Destination Address                      +
|                                                               |
+                                                               +
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Upper-Layer Packet Length                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       0                       |  Next Header  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### Source Address
Size: `128 bits`\
The IPv6 address of the source.\
Also see <a href="IPv6-Header#source-address"> IPv6 Header - Source Address</a>

### Destination Address
Size: `128 bits`\
The IPv6 address of the final destination.
If the packet contains a Routing header, then the `Destination Adress` is used.\
Also see <a href="IPv6-Header#destination-address"> IPv6 Header - Destination Address</a>

### Upper-Layer Packet Length
The length of the upper-layer header and data (e.g. TCP header + TCP data). If a protocol carries its own length, then that length is used.  Otherwise, the <a href="IPv6-Header#payload-length">Payload Length</a> from the IPv6 header is used.

### Next Header
Size: `8 bits`\
Identifies the upper-layer protocol. Must be <a href="IPv6-Header#next-header">89</a>.

[//]: # (Differs from the <a href="IPv6-Header#next-header">Next Header</a> value in the IPv6 header if there are extension headers between the IPv6 header and the upper-layer header.)



Default IPv6 checksum (add everything mod 16, one's complement). Consists of:
- "pseudo-header" of IPv6 header fields. **TODO: see section 8.1 in doc**. Use:
    - `Upper-Layer Packet Length` (`payload length`???) = `Packet length`
    - `Next header` = 89
- This OSPF packet header. Use:
    - `Checksum` = 0