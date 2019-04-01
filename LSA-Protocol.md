## Checksum Computation
Link: <a href="https://tools.ietf.org/html/rfc905#annex-B">OSFP-905 annex B</a>\
See: <a href="LSA-Headers#ls-checksum">LSA Header - LS Checksum</a>\
The checksum is calculated by a <a href="https://en.wikipedia.org/wiki/Fletcher%27s_checksum">Fletcher's checksum</a> of the full LSA (header + content), excluding the <a href="LSA-Headers#ls-age">LS Age</a> field. Note that all calculations are done in **one's complement notation**. Also, the initial value of the checksum field is `0`.

### Creation Algorithm
```
uint16_t compute_checksum(uint8_t msg[], int length)
{
    msg.checksum = 0;
    int n = position of the first octet of the checksum parameter.
    int C1 = 0, C2 = 0;
    for (int i = 2; i < length; i++) {
        C0 = (C0 + msg[i]) mod 255;
        C1 = (C1 + C0) mod 255;
    }
    uint8_t X = (-C1 + (length - n  ) * C0) mod 255
    uint8_t Y = ( C1 - (length - n+1) * C0) mod 255
    return (u_int16_t) (X << 8) | Y;
}
```

### Checking Algorithm
```
bool is_valid(uint8_t msg[], int length)
{
    int n = position of the first octet of the checksum parameter.
    uint8_t C1 = 0, C2 = 0;
    for (int i = 2; i < length; i++) {
        C0 = (C0 + msg[i]) mod 255;
        C1 = (C1 + C0) mod 255;
    }
    return C0 == 0 && C1 == 0;
}
```


## LSA Flooding
Link: <a href="https://tools.ietf.org/html/rfc2328#section-13">OSPF-2328 section 13</a>\
Here is described how the flowing of an LSA works. If an LSA is discarded, then the routine stops immediately.
1. If the checksum is invalid, then discard LSA.
2. If <a href="LSA-Headers#ls-type">LS Type</a> is unknown, then discard LSA.
3. If <a href="LSA-Headers#ls-type">LS Type</a> = <a href="LSA-Headers#as-external-lsa-header">5</a>, and area is stub, then discard LSA.
4. If <a href="LSA-Headers#ls-age">LS Age</a> = `MaxAge`, no instance in the link state database, and none of the router's neighbors are in states `Exchange` or `Loading`, then acknowledge and discard LSA.
5. If no instance in the database or the received LSA is more recent, then:
    1. There is an instance in the database and this instance was added/updated less than `MinLSArrival` seconds ago, then discard LSA.
    2. Otherwise, flood LSA.
    3. Remove current database copy from all neighbors Link state retransmission lists.
    4. Install new LSA in the link state database. Might schedule routing update.
    5. Acknowledge LSA by sending <a href="OSPFv3-Headers#link-state-acknowledgement-packet">Link State Acknowledge</a> back <a href="#check-acknowledgement">if needed</a>.
    6. If LSA was originated by the receiving router, then activate fight back if needed.
6. Else, if there is an instance of the LSA on the neighbor's link state request list, then send an error message back and stop processing all waiting packets.
7. Else, if the received LSA is the same instance as in the database (see <a href="#lsa-priority-and-equality">LSA Priority and Equality</a> section below), then:
    1. If an acknowledgment is expected from this source, treat it as an acknowledgment.
    2. Acknowledge LSA by sending <a href="OSPFv3-Headers#link-state-acknowledgement-packet">Link State Acknowledge</a> back <a href="#check-acknowledgement">if needed</a>.
8. Else, (database instance is more recent) if the database instance has <a href="LSA-Headers#ls-age">LS Age</a> = `MaxAge` (sequence number is wrapping), then discard LSA without acknowledging it.
9. Else, if the database instance has not yet been sent in a Link State Update within the last `MinLSArrival` seconds, send the database instance back in a <a href="OSPFv3-Headers#link-state-update-packet">Link State Update</a> directly to the sending neighbor. 


## LS Sequence Number
Link: <a href="https://tools.ietf.org/html/rfc2328#page-120">OSPF-2328 section 12.6.1</a>
- The sequence number `-N` = `0x80000000` is reserved. The smallest and oldest sequence number is therefore `-N + 1` = `0x80000001` = `InitialSequenceNumber`.
- When attempting to increment `0x7fffffff` = `MaxSequenceNumber`, the current instance of LSA must first be flushed from the routing domain. Do not database instance on the neighbor's Link State Retransmission List, and do not acknowledge the received LSA.


## LSA Priority and Equality
Link: <a href="https://tools.ietf.org/html/rfc2328#page-146">OSPF-2328 section 13.1</a>\
An LSA is regarded newer if (in order):
1. `LS sequence number` is newer.
2. `LS Checksum` is higher
3. `this.LA Age` = `MaxAge` and `other.LS Age` != `MaxAge`
4. `other.LS age` - `this.LS age` > `MaxAgeDiff`\
If none of these hold, then the two LSAs are regarded equal.


## Install LSA
Link: <a href="https://tools.ietf.org/html/rfc2328#page-147">OSPF-2328 section 13.2</a>\
Only install when at least one of the following holds:
- The LSAs Option fields have changed.
- One of the LSA instances has <a href="LSA-Headers#ls-age">LS Age</a> set to `MaxAge`, and the other does not.
- The length field of the LSA header has changed.
- The body of the LSA (anything outside the LSA header) has changed. This includes <a href="LSA-Headers#ls-sequence-number">LS Sequence Number</a> and <a href="LSA-Headers#ls-checksum">LS Checksum</a>.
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
      <br><a href="OSPFv3-Headers#designated-router-id">Designated Router</a>
      <br>Otherwise do nothing.</td>
    <td>Send delayed <a href="OSPFv3-Headers#link-state-acknowledgement-packet">ack</a></td>
  </tr>
  <tr>
    <td>LSA is a duplicate and was
      <br>treated as an implied ack</td>
    <td>Send delayed <a href="OSPFv3-Headers#link-state-acknowledgement-packet">ack</a></td>
    <td>No ack sent</td>
  </tr>
  <tr>
    <td>LSA is a duplicate and was
      <br>not treaded as implied ack</td>
    <td>Send direct <a href="OSPFv3-Headers#link-state-acknowledgement-packet">ack</a></td>
    <td>Send direct <a href="OSPFv3-Headers#link-state-acknowledgement-packet">ack</a></td>
  </tr>
  <tr>
    <td>LSAs <a href="LSA-Headers#ls-age">LS age</a> is equal to `MaxAge`,
      <br>there is no current instance of
      <br>the LSA in the database, and none
      <br>of the router's neighbors are in
      <br> thestates `Exchange` or `Loading`</td>
    <td>Send direct <a href="OSPFv3-Headers#link-state-acknowledgement-packet">ack</a></td>
    <td>Send direct <a href="OSPFv3-Headers#link-state-acknowledgement-packet">ack</a></td>
  </tr>
</table>


## Receiving self-originated LSAs
If the LSA is newer than the last instance, then advance the LSAs <a href="LSA-Headers#ls-sequence-number">LS Sequence Number</a> one past the received sequence number, and originate a new instance of the LSA.
