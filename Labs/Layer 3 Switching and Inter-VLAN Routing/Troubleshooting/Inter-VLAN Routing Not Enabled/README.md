## Scenario 02: Inter-VLAN Routing Disabled

**Problem:** PC1 in VLAN 10 couldn't ping PC3 in VLAN 20 because the multilayer switch wasn't routing between the VLANs

**Diagnosis:** I ran `show ip route` on the layer 3 switch and saw that `ip routing` was missing

**Fix:** I enabled IP routing:

```
en
conf t
ip routing
end
```

**Verification:** I pinged PC3 (192.168.20.11) from PC1 and got replies once routing was on

### Summary

| Item | Details |
|---|---|
| Problem | PC1 couldn't ping PC3 across VLANs |
| Where | Layer 3 Switch (VLAN 10 and VLAN 20 SVIs) |
| Cause | `ip routing` was not enabled |
| Fix | Turned `ip routing` back on |
| Result | PC1 could ping PC3 |


Takeaways:

- A multilayer switch won't route between VLANs unless `ip routing` is on
- If inter-VLAN pings fail, check that `ip routing` is in the config


Screenshots:
- Problem.png: PC1 could not ping PC3 in another VLAN
- Diagnosis.png: IP routing was not enabled
- Fix.png: Enabled IP routing
- Verify.png: PC1 could ping PCs in the other VLAN
