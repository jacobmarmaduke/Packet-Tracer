## Scenario 01: Incorrect DHCP Default Gateway

**Problem:** PC1 got an IP address from DHCP but couldn't reach anything on another network because it was handed the wrong default gateway

**Diagnosis:** I ran `show running-config` on R1 and saw that DHCP pool LAN1 was giving out `192.168.10.254` as the default gateway instead of `192.168.10.1`

**Fix:** I fixed the gateway in the DHCP pool:

```
en
conf t
ip dhcp pool LAN1
default-router 192.168.10.1
end
```

**Verification:** I renewed PC1's DHCP lease and it picked up the correct gateway. I then pinged the router and a PC in the 192.168.20.0/24 network, and both worked

### Summary

| Item | Details |
|---|---|
| Problem | PC1 couldn't reach other networks |
| Where | DHCP pool LAN1 on R1 |
| Cause | Pool gave out 192.168.10.254 as the default gateway |
| Fix | Changed the default router to 192.168.10.1 |
| Result | Ping to the router and other LAN worked |


Takeaways:

- The DHCP pool tells clients which default gateway to use
- A wrong gateway will block anything leaving the subnet/VLAN


Screenshots:
- Problem.png: failed ping
- Diagnosis.png: wrong default gateway configured from DHCP pool
- Fix.png: corrected DHCP pool information
- Verify.png: successful ping

