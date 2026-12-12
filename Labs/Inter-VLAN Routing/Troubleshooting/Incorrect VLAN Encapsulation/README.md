## Scenario 02: Incorrect VLAN Encapsulation

**Problem:** A PC in VLAN 20 couldn't ping its default gateway.

**Diagnosis:** I ran `show running-config` on R1 and saw that G0/0.20 was set to `encapsulation dot1Q 30` instead of 20. The router was expecting VLAN 30 tags on that subinterface, so it ignored the VLAN 20 traffic coming in

**Fix:** I changed the encapsulation to the right VLAN:

```
enable
configure terminal
interface g0/0.20
encapsulation dot1Q 20
end
```

**Verification:** I pinged the VLAN 20 gateway (192.168.20.1) and a PC in VLAN 10 (192.168.10.10). Both worked

### Summary

| Item | Details |
|---|---|
| Problem | VLAN 20 PC couldn't reach its gateway |
| Where | G0/0.20 on R1 (Cisco 1941) |
| Cause | Subinterface was tagged for VLAN 30 |
| Fix | Changed the dot1Q tag from 30 to 20 |
| Result | VLAN 20 connectivity worked again |

Takeaways:

- The number in `encapsulation dot1Q` has to match the VLAN the subinterface is serving
- With the wrong tag, the router won't pick up that VLAN's traffic on the subinterface
- `show running-config` is a good way to catch subinterface mistakes like this

### Screenshots

**Step 1: Problem**

![Step 1 Problem](screenshots/step1-problem.png)

**Step 2: Diagnosis**

![Step 2 Diagnosis](screenshots/step2-diagnosis.png)

**Step 3: Fix**

![Step 3 Fix](screenshots/step3-fix.png)

**Step 4: Verify**

![Step 4 Verify](screenshots/step4-verify.png)
