---

## Scenario 02: VLAN Traffic Not Passing Between Switches

**Problem:** Two PCs in VLAN 20, each connected to a different switch, couldn't ping each other.

### Diagnosis

I ran `show interfaces trunk` on Switch 1 and saw that VLAN 20 was missing from the allowed VLAN list on Fa0/24. Only VLAN 10 was allowed across the trunk, so VLAN 20 traffic couldn't get to the other switch.

**Fix**

I updated the trunk to allow both VLANs:

```
conf t
int fa0/24
switchport trunk allowed vlan 10,20
end
```

I ran `show interfaces trunk` again to confirm VLANs 10 and 20 were both allowed

### Verification

I repeated the ping test between the two VLAN 20 PCs and got replies, so VLAN 20 traffic was passing between the switches again.


| Item | Details |
|---|---|
| Problem | VLAN 20 PCs on different switches couldn't ping |
| Where | Fa0/24 trunk on Switch 1 |
| Cause | VLAN 20 wasn't allowed on the trunk |
| Fix | Added VLAN 20 to the allowed list |
| Result | Ping worked |
### Takeaways

- You can control which VLANs are allowed to cross a trunk.
- `show interfaces trunk` is the go-to command for troubleshooting trunk links.
- If two hosts in the same VLAN on different switches can't ping, check the trunk's allowed VLAN list.
- Always re-test after a change instead of assuming it worked.

### Screenshots

**Step 1: Problem**

![Step 1 Problem](screenshots/step1-problem.png)

**Step 2: Diagnosis**

![Step 2 Diagnosis](screenshots/step2-diagnosis.png)

**Step 3: Fix**

![Step 3 Fix](screenshots/step3-fix.png)

**Step 4: Verify**

![Step 4 Verify](screenshots/step4-verify.png)
