---

## Scenario 01: VLAN Connectivity Failure

**Problem:** PC1 couldn't ping PC2, even though both were supposed to be in VLAN 10


**Diagnosis:** I ran `show vlan brief` on Switch 1 and saw that Fa0/1 was in VLAN 20 instead of VLAN 10. That put PC1 in a different VLAN than PC2, so they couldn't talk to each other


**Fix:** I moved the port to the right VLAN:

```
conf t
int fa0/1
switchport access vlan 10
end
```

I ran show vlan brief again to confirm Fa0/1 was now in VLAN 10

**Verification:** I pinged between the two PCs again and got replies

| Item | Details |
|---|---|
| Problem | PC1 couldn't reach PC2 in the same VLAN |
| Device | Switch 1 |
| Interface | Fa0/1 |
| Cause | Port assigned to the wrong VLAN (20 instead of 10) |
| Resolution | Reassigned Fa0/1 to VLAN 10 |
| Verification | Successful ping |


Takeaways:
- If two hosts in the same subnet can't ping each other, check the switch port VLAN assignments early
- `show vlan brief` shows which ports are in which VLAN
- Always re-test after a change instead of assuming it worked

Screenshots:
- Step 1 Problem.png: failed ping
- Step 2 Diagnosis.png: VLAN assignments
- Step 3 Fix.png: corrected config
 -Step 4 Verify.png: successful ping
