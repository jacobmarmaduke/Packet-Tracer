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
| Problem | VLAN 20 PCs on different switches couldn't ping |
| Where | Fa0/24 trunk on Switch 1 |
| Cause | VLAN 20 wasn't allowed on the trunk |
| Fix | Added VLAN 20 to the allowed list |
| Result | Ping worked |


Takeaways:
- If two hosts in the same subnet can't ping each other, check the switch port VLAN assignments early
- `show vlan brief` shows which ports are in which VLAN
- Always re-test after a change instead of assuming it worked

Screenshots:
- Problem.png: failed ping
- Diagnosis.png: VLAN assignments
- Fix.png: corrected config
- Verify.png: successful ping
