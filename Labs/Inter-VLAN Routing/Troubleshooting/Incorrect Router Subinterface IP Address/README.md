## Scenario 01: Incorrect Router Subinterface IP Address

**Problem:** PC3 in VLAN 20 couldn't ping its default gateway or reach anything in VLAN 10

**Diagnosis:** I ran `show ip interface brief` on R1 and saw that G0/0.20 had the IP 192.168.20.254 instead of 192.168.20.1, so it didn't match the gateway the PCs were using

**Fix:** I changed the IP on the subinterface:

```
conf t
int g0/0.20
ip address 192.168.20.1 255.255.255.0
end
```

I ran `show ip interface brief` again to make sure the new address showed up

**Verification:** I pinged the VLAN 20 gateway and then a PC in VLAN 10 and both worked

### Summary

| Item | Details |
|---|---|
| Problem | VLAN 20 couldn't reach its gateway |
| Where | G0/0.20 on R1 |
| Cause | Wrong IP on the subinterface |
| Fix | Changed it to 192.168.20.1 |
| Result | Gateway and Inter-VLAN pings worked |

Takeaways:

- Each router subinterface is the gateway for its VLAN, so its IP has to match what the PCs use
- A wrong gateway address will block anything leaving the subnet
- `show ip interface brief` is a quick way to spot a bad interface IP
- Test the gateway and Inter-VLAN pings again after any change

Screenshots:
- Problem.png: failed ping
- Diagnosis.png: trunk configuration showing VLAN 20 is not allowed
- Fix.png: corrected config
- Verify.png: successful ping

