## Scenario 01: Incorrect ACL Source Address

**Problem:** PC3 could still ping PC1 even though the ACL was supposed to block traffic from PC3

**Diagnosis:** I ran `show access-lists` on R1 and saw that ACL 1 was denying `192.168.20.10`, but PC3's actual address is `192.168.20.11`. The ACL was blocking the wrong host

**Fix:** I removed the old ACL, rebuilt it with the right address, and applied it inbound on G0/1:

```
en
conf t
no access-list 1
access-list 1 deny host 192.168.20.11
access-list 1 permit any
int g0/1
ip access-group 1 in
end
```

**Verification:** I pinged PC1 from PC3 again and it failed, so the ACL was blocking PC3 like it should

### Summary

| Item | Details |
|---|---|
| Problem | PC3 could ping PC1 when it should have been blocked |
| Where | ACL 1 on R1, G0/1 inbound |
| Cause | ACL denied 192.168.20.10 instead of 192.168.20.11 |
| Fix | Rebuilt the ACL with the right host address |
| Result | PC3 blocked |

Takeaways:

- Standard ACL filters based on the source IP address
- Double check the host's actual IP before changing anything
- The ACL has to be applied to an interface in a direction or it will not work

### Screenshots

**Step 1: Problem**

![Step 1 Problem](screenshots/step1-problem.png)

**Step 2: Diagnosis**

![Step 2 Diagnosis](screenshots/step2-diagnosis.png)

**Step 3: Fix**

![Step 3 Fix](screenshots/step3-fix.png)

**Step 4: Verify**

![Step 4 Verify](screenshots/step4-verify.png)
