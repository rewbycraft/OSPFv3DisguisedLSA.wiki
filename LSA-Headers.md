## General LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.2">OSFP-5340 appendix A.4.2</a>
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
Each LSA requested is specified by its <a href="#ls-type">LS Type</a>, <a href="#link-state-id">Link State ID</a> and <a href="#advertising-router">Advertising Router</a>.

### LS Age
Size: `16 bits`\
The time in seconds since the LSA was originated.

### LS Type
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.2.1">OSFP-5340 appendix A.4.2.1</a>\
Size: `16 bits`\
Indicates function performed by LSA. Uses the following structure:
```
  0                             1
  0  1  2  3  4  5  6  7  8  9  0  1  2  3  4  5
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
| U|S2|S1|           LSA Function Code          |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
```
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
|:------------------------:|:-----------:|:--------------- |
|  1  | `0x2001` | <a href="#router-lsa-header">Router LSA</a> |
|  2  | `0x2002` | <a href="#network-lsa-header">Network LSA</a> |
|  3  | `0x2003` | <a href="#inter-area-prefix-lsa-header">Inter-Area-Prefix LSA</a> |
|  4  | `0x2004` | <a href="#inter-area-router-lsa-header">Inter-Area-Router LSA</a> |
|  5  | `0x4005` | <a href="#as-external-lsa-header">AS-External LSA</a> |
|  6  | `0x2006` | Group Membership LSA (deprecated) |
|  7  | `0x2007` | <a href="#nssa-lsa-header">Type-7 (NSSA) LSA</a> |
|  8  | `0x0008` | <a href="#link-lsa-header">Link LSA</a> |
|  9  | `0x2009` | <a href="#intra-area-prefix-lsa-header">Intra-Area Prefix LSA</a> |

### Link State ID
Size: `32 bits`\
The ID of the link. Similar to <a href="v3Headers#router-id">Router ID</a>.

### Advertising router
Size: `32 bits`\
The <a href="OSPFv3-Headers#router-id">Router ID</a> of the originating router.

### LS Sequence Number
Size: `32 bits`\
The sequence number of the LSA. By default, this value is incremented after every `Link State Update` message being sent.\
See <a href="LSA-Protocols#ls-sequence-number">LSA Protocol - LS Sequence Number</a> for more info.

### LS Checksum
Size: `16 bits`\
See <a href="LSA-Protocols#checksum-calculation">Checksum Calculation</a> for more info.\
Note that this checksum is different compared to the checksum usesed in the <a href="OSPFv3-Headers#general-ospf-header">General OSPF Header</a>.

### Length
Size: `16 bits`\
The length of the LSA in bytes, including the 20-byte LSA header.


## Prefix LSA Header
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  PrefixLength | PrefixOptions |            Special            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Address Prefix                         |
|                             ...                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### PrefixLength
Size: `8 bits`\
Length of unpadded subnet prefix.

### PrefixOptions
Size: `8 bits`\
We should use `0b##?? 1#00`. **TODO**
```
 0  1  2  3  4  5  6  7
+--+--+--+--+--+--+--+--+
|  |  | N|DN| P| x|LA|NU|
+--+--+--+--+--+--+--+--+
```
**N bit**: Used as a hint on which IP version to use. Can be ignored.\
**DN bit**: Not completely clear, but has something to do with ignoring border router discovery. In our case, should be `0` (<a href="https://tools.ietf.org/html/rfc4576#section-4">OSPF-4576 section 4</a>).\
**P bit**: Propagate bit. Set on NSSA area prefixes that should be readvertised by the translating NSSA area border.\
**x bit**: Depreciated. Should be set to `0`, must never be ignored.\
**LA bit**: Local address bit. If set, then the prefix is an IPv6 interface address of the Advertising router.\
**NU bit**: No unicast bit. If set, then exclude prefix from IPv6 unicast calculations.

### Special
Size: `16 bits`\
By default `0`. Can have one of the followng purposes:
#### Special - Referenced LS Type
Only if <a href="#ls-type">LS Type</a> = `0x4005`.\
If non-zero, an LSA with this <a href="#ls-type">LS Type</a> is to be associated with this LSA.
#### Special - Metric
Only if <a href="#ls-type">LS Type</a> = `0x2009`.

### Address Prefix
Size: `32/64/96/128 bits`\
Subnet prefix padded with zeroes. The size of this field is a multiple of 32 bits, with minimal 32 and maximal 128 bits.\
An encoding of the prefix itself as an even multiple of 32-bit words, padding with zeroes as necessary.


## Router LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.3">OSFP-5340 appendix A.4.3</a>\
<a href="#ls-type">LS Type</a> = `0x2001`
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
Size: `8 bits`
```
 0 1 2 3  4 5 6 7
+-+-+-+--+-+-+-+-+
|  0  |Nt|x|V|E|B|
+-+-+-+--+-+-+-+-+
```
**Nt bit**: if set, then this router is an NSSA border router.\
**x bit**: deprecated. Should be set to `0` **and ignored when received**.\
**V bit**: if set, then the router is an endpoint of one or more fully adjacent virtual links.\
**E bit**: if set, then the router is an AS boundary router.\
**B bit**: if set, then the router is an area border router.

### Options
Size: `24 bits`\
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.2">OSFP-5340 appendix A.2</a>\
See <a href="OSPFv3-Headers#options">OSPF Headers - Options</a> for more info.

### Type
Size: `8 bits`

| **Type** | **Description** |
|:--------:|:--------------- |
|  1  | Point-to-point connection to another router |
|  2  | Connection to a transit network             |
|  3  | Reserved                                    |
|  4  | Virtual link                                |

### Metric
Size: `16 bits`\
Cost of using this router interface for outbound traffic.

### Interface ID
Size: `32 bits`\
See <a href="OSPFv3-Headers#interface-id">OSPF Headers - Interface ID</a> for more info.

### Neighbor Interface ID
Size: `32 bits`\
The <a href="OSPFv3-Headers#interface-id">Interface ID</a> of the neighbor which is connected to the link described by the LSA.

### Neighbor Router ID
Size: `32 bits`\
The <a href="OSPFv3-Headers#router-id">Router ID</a> of the neighbor which is connected to the link described by the LSA.

### ...
The fields `Type` through `Neighbor Router ID` might be repeated multiple times.


## Network LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.4">OSFP-5340 appendix A.4.4</a>\
<a href="#ls-type">LS Type</a> = `0x2002`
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
### Options
Size: `24 bits`\
See <a href="OSPFv3-Headers#options">OSPF Headers - Options</a> for more info.

### Attached Router
Size: `32 bits`\
The <a href="OSPFv3-Headers#router-id">router ID</a> of each of the routers attached to the link.

### ...
The `Attached Router` field might be repeated several times (not completely sure).


## Inter-Area-Prefix LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.5">OSFP-5340 appendix A.4.5</a>\
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.1">OSFP-5340 appendix A.4.1</a>\
<a href="#ls-type">LS Type</a> = `0x2003`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      0        |                  Metric                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           Prefix LSA                          |
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### Metric
Size: `24 bits`\
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-C.2">OSFP-5340 appendix C.2</a>\
The cost of the route.

### Prefix LSA
Size: `32/64/96/128 bits`\
See <a href="#prefix-lsa-header">Prefix LSA Header</a> for more info.\
The <a href="#special">Special</a> field should be `0`.


## Inter-Area-Router LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.6">OSFP-5340 appendix A.4.6</a>\
<a href="#ls-type">LS Type</a> = `0x2004`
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
Size: `24 bits`\
See <a href="OSPFv3-Headers#Options">OSPF Headers - Options</a> for more info.

### Metric 
Size: `24 bits`\
The cost of the route. Expressed in the same units as the interface costs in <a href="#router-LSA-header">Router LSA</a>.

### Destination Router ID
Size: `32 bits`\
The <a href="OSPFv3-Headers#router-id">Router ID</a> of the target router of the link.


## AS-External LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.7">OSFP-5340 appendix A.4.7</a>\
<a href="#ls-type">LS Type</a> = `0x4005`\
Originated by AS boundary routers and describe destinations external to the AS. Describes a route to a single IPv6 address prefix.\
Can be used to describe a default route. In that case, set `PrefixLength` to `0`.
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Sub Options  |                Metric                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           Prefix LSA                          |
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                                                             -+
|                                                               |
+-                Forwarding Address (Optional)                -+
|                                                               |
+-                                                             -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                External Route Tag (Optional)                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|              Referenced Link State ID (Optional)              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### Sub Options
Size: `16 bits`
```
 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+
|    0    |E|F|T|
+-+-+-+-+-+-+-+-+
```
**E bit**: Type of external metric. If set, then the metric is of `Type 2`. If not set, then `Type 1`.
The default type used in other LSAs is `Type 1`.\
**F bit**: Forwarding bit. If set, then a Forwarding address has been included in the LSA.\
**T bit**: Tag bit. If set, then an External Route Tag has been included in the LSA.

### Metric
Size: `24 bits`\
The cost of this route. Interpretation depends on the _E bit_ in <a href="#sub-options">Sub Options</a>

### Prefix LSA
Size: `32/64/96/128 bits`\
See <a href="#prefix-lsa-header">Prefix LSA Header</a> for more info.\
The <a href="#special">Special</a> should be <a href="#special---referenced-ls-type">Referenced LS Type</a>.

### Forwarding address (optional)
Size: `128 bits`\
Included if and only if _bit F_ has been set.\
Data traffic for the advertised destination will be forwarded to this IPv6 address. It **MUST NOT** be set to the IPv6 Unspecified Address (0:0:0:0:0:0:0:0) or an IPv6 Link-Local Address (prefix FE80/10). Must advertise a global IPv6 address.

### External Router Tag (optional)
Size: `32 bits`\
Included if and only if the _T bit_ has been set.\
A 32-bit field that **MAY** be used to communicate additional information between AS boundary routers.

### Reference Link State ID (optional)
Size: `32 bits`\
Included if and only if <a href="#special---referenced-ls-type">Referenced LS Type</a> is non-zero.\
Additional information concerning the advertised external route can be found in the LSA having <a href="#ls-type">LS Type</a> equal to <a href="#special---referenced-ls-type">Referenced LS Type</a>, `Link State ID` equal to `Referenced Link State ID`, and `Advertising Router` the same as in the <a href="#as-external-lsa-header">AS-external LSA</a> link-state header. Is not used by the OSPF protocol, but can be used to communicate information between AS boundary routers.


## NSSA LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.8">OSFP-5340 appendix A.4.8</a>\
<a href="#ls-type">LS Type</a> = `0x2007`\
Originated by AS boundary routers within an NSSA. Describe destinations external to the AS that may or may not be propogated outside the NSSA. Is exactly the same as an <a href="">AS External LSA</a>.


## Link-LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.9">OSFP-5340 appendix A.4.9</a>\
<a href="#ls-type">LS Type</a> = `0x0008`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Rtr Priority  |                Options                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                                                             -+
|                                                               |
+-                Link-local Interface Address                 -+
|                                                               |
+-                                                             -+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          #prefixes                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                          Prefix LSA                         -+
|                                                               |
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                          Prefix LSA                         -+
|                                                               |
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### Rtr Priority
Size: `16 bits`\
See <a href="OSPFv3-Headers#rtr-priority">OSFP Headers - Rtr Priority</a> for more info.

### Options
Size: `24 bits`\
See <a href="OSPFv3-Headers#options">OSFP Headers - Options</a> for more info.

### Link-local Interface Address
Size: `128 bits`\
The originating router's link-local interface address on the link.

### \#prefixes
Size: `32 bits`\
The number of IPv6 address prefixes.

### Prefix LSA
Size: `32/64/96/128 bits`\
See <a href="#prefix-lsa-header">Prefix LSA Header</a> for more info.\
The <a href="#special">Special</a> field should be `0`.

### ...
The `Prefix LSA` field might be repeated several times.


## Intra-Area-Prefix LSA Header
Link: <a href="https://tools.ietf.org/html/rfc5340#appendix-A.4.10">OSFP-5340 appendix A.4.10</a>\
<a href="#ls-type">LS Type</a> = `0x2009`
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          #Prefixes            |      Referenced LS Type       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Referenced Link State ID                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|               Referenced Advertising Router                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                          Prefix LSA                         -+
|                                                               |
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+-                          Prefix LSA                         -+
|                                                               |
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
### \#Prefixes
Size: `16 bits`\
The number of `Prefix LSA` entries.

### Referenced LS Type, Link State ID and Advertising Router
Size: `16 + 32 + 32 bits`\
Identify the <a href="#router-lsa-header">Router LSA</a> or <a href="#network-lsa-header">Network LSA</a> with which the the <a href="#prefix-lsa-header">Prefix LSA</a> should be associated.\
If `Referenced LS Type` = `0x2002` (<a href="#network-lsa">Network LSA</a>):
- `Reference Link State ID` = <a href="OSPFv3-Headers#interface-id">Interface ID</a> of the link's <a href="OSPFv3-Headers#designated-router-id">Designated Router</a>.
- `Referenced Advertising Router` = <a href="OSPFv3-Headers#designated-router-id">Designated Router</a>'s <a href="OSPFv3-Headers#router-id">Router ID</a>.

### Prefix LSA
Size: `32/64/96/128 bits`\
See <a href="#prefix-lsa-header">Prefix LSA Header</a> for more info.\
The <a href="#special">Special</a> field should be <a href="#special---metric">Metric</a>.

### ...
The `Prefix LSA` field might be repeated several times.
