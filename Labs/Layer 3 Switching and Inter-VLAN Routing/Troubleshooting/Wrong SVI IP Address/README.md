## Scenario 01: Incorrect SVI IP Address

**Problem:** PC3 and PC4 couldn't ping its default gateway because the VLAN 20 SVI had the wrong IP address

**Diagnosis:** I ran `show ip interface brief` on the layer 3 switch and saw that VLAN 20 had `192.168.20.254` instead of `192.168.20.1`. And since the PCs in VLAN 20 use .1 as their gateway, nothing was answering at that address

**Fix:** I put the right IP back on the VLAN 20 interface:

```
en
conf t
int vlan 20
ip address 192.168.20.1 255.255.255.0
end
```

**Verification:** I pinged the default gateway from PC3 and got replies. I also ran `show ip interface brief` again and Vlan20 had the right address and was up/up

### Summary

| Item | Details |
|---|---|
| Problem | PC3 couldn't reach its default gateway |
| Where | Vlan20 on CORE-SW |
| Cause | SVI had 192.168.20.254 instead of 192.168.20.1 |
| Fix | Set the SVI back to 192.168.20.1 |
| Result | Gateway ping worked |


Takeaways:

- For a Layer 3 switch, the SVI is the default gateway for its VLAN
- `show ip interface brief` is a quick way to check SVI addresses
- A wrong gateway address will block anything leaving the subnet


Screenshots:

- Problem.png: PCs in VLAN 20 couldn't ping their default gateway 192.168.20.1
- Diagnosis.png: The SVI for VLAN 20 had the wrong ip address 
- Fix.png: Changed the ip address for the SVI of VLAN 20
- Verify.png: PCs in VLAN 20 could ping their default gateway
