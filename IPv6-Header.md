## IPv6 Header
Link: <a href="https://en.wikipedia.org/wiki/IPv6_packet">Wikipedia - IPv6 packet</a>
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

### Ver
Size: `4 bits`\
Version field. Must be 6.

### Trafic Class
Size: `6+2 bits`\
Use `0b1100 0000`.
Consists of two fields:
#### Differentiated Services (DS)
Size: `6 bits`\
Use `0b1100 00`
#### Explicit Congestion Notification (ECN)
Size: `2 bits`\
Congestion handling bits. For our case, must be `0b00`.

### Flow Label
Size: `20 bits`\
Ignored when 0. Otherwise it serves as a hint to routers and switches with multiple outbound paths that these packets should stay on the same path.

### Payload Length
Size: `16 bits`\
Specifies the size of the payload in octets, including any extension headers.\
Must be 0 when a _Hop-by-Hop_ extension header carries a <a href="https://en.wikipedia.org/wiki/IPv6_packet#Jumbogram">Jumbo Payload</a>.

### Next Header
Link: <a href="https://en.wikipedia.org/wiki/List_of_IP_protocol_numbers">Wikipedia - List of IP protocol numbers</a>\
Size: `8 bits`\
Specifies the type of the next header. Important values:

| **Values** | **Header** |
|:----------:|:---------- |
| 0  | Hop-by-Hop Options Header |
| 6  | TCP |
| 17 | UDP |
| 59 | No next header |
| 89 | OSPF |

### Hop Limit
Size: `8 bits`\
The maximum amount of nodes in the router. it is decremented at every hop if it is non-zero, and ignored if equal to 0.

### Source Address
Size: `128 bits`\
The IPv6-address of the source of the packet.

### Destination Address
Size: `128 bits`\
The IPv6-address of the destination of the packet.
