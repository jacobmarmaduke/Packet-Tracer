## Scenario 02: ACL Applied in the Wrong Direction

**Problem:** PC3 could still ping PC2 because ACL 1 was applied outbound on R1's G0/1 instead of inbound

**Diagnosis:** I ran `show ip interface g0/1` on R1 and it showed ACL 1 was set as the outgoing access list

**Fix:** I took the ACL off the outbound direction and applied it inbound:

```
en
conf t
int g0/1
no ip access-group 1 out
ip access-group 1 in
end
```

**Verification:** I pinged PC1 from PC3 again and it failed, so the ACL was blocking PC3. I also ran `show ip interface g0/1` to confirm ACL 1 was now applied inbound

### Summary

| Item | Details |
|---|---|
| Problem | PC3 could ping PC2 when it should have been blocked |
| Where | ACL 1 on R1, G0/1 |
| Cause | ACL was applied outbound instead of inbound |
| Fix | Removed it from outbound and applied it inbound |
| Result | PC3 blocked |

Takeaways:

- The direction decides which traffic the ACL actually checks
- An inbound ACL filters traffic as it comes into the interface
- `show ip interface` can show which direction an ACL is applied in

### Screenshots

**Step 1: Problem**

![Step 1 Problem](screenshots/step1-problem.png)

**Step 2: Diagnosis**

![Step 2 Diagnosis](screenshots/step2-diagnosis.png)

**Step 3: Fix**

![Step 3 Fix](screenshots/step3-fix.png)

**Step 4: Verify**

![Step 4 Verify](screenshots/step4-verify.png)
