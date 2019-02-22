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
