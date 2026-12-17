## Scenario 01: Wrong OSPF Network Statement

**Problem:** R1 lost its OSPF neighbor relationship with R2, so the routers could not exchange routes

**Diagnosis:** I ran `show ip protocols` on R1 and saw that the network statement for the link to R2 used `10.0.0.8` instead of `10.0.0.0`. Because of that, the router-to-router interface wasn't running OSPF and no neighbor could form

**Fix:** I removed the bad network statement and added the right one:

```
en
conf t
router ospf 1
no network 10.0.0.8 0.0.0.3 area 0
network 10.0.0.0 0.0.0.3 area 0
end
```

**Verification:** I ran `show ip ospf neighbor` and R2 came back up in the FULL state. I also pinged a PC in the 192.168.20.0/24 LAN and got replies

### Summary

| Item | Details |
|---|---|
| Problem | R1 lost its OSPF neighbor with R2 |
| Where | OSPF network statement on R1 |
| Cause | Network was 10.0.0.8 instead of 10.0.0.0 |
| Fix | Replaced it with `network 10.0.0.0 0.0.0.3 area 0` |
| Result | R2 back in FULL state |

Takeaways:

- `show ip protocols` shows the network statements
- `show ip ospf neighbor` shows if adjacency is up
- The wildcard mask controls which interface addresses get matched

### Screenshots

**Step 1: Problem**

![Step 1 Problem](screenshots/step1-problem.png)

**Step 2: Diagnosis**

![Step 2 Diagnosis](screenshots/step2-diagnosis.png)

**Step 3: Fix**

![Step 3 Fix](screenshots/step3-fix.png)

**Step 4: Verify**

![Step 4 Verify](screenshots/step4-verify.png)
