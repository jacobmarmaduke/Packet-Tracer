## Scenario 01: Missing ACL Entry

**Problem:** PC2 could still ping PC4 even though the extended ACL was supposed to block both PC1 and PC2

**Diagnosis:** I ran `show access-lists` on R1 and saw that the deny rule for PC2 was missing from the ACL, only PC1 was being blocked

**Fix:** I added the missing deny statement back:

```
en
conf t
ip access-list extended BLOCK-PC1-PC2-TO-PC4
20 deny ip host 192.168.10.12 host 192.168.30.11
end
```

**Verification:** I pinged PC4 from PC2 again and it failed. I also checked the match counters in `show access-lists` and the deny rule was matching traffic

### Summary

| Item | Details |
|---|---|
| Problem | PC2 could ping PC4 when it should have been blocked |
| Where | ACL BLOCK-PC1-PC2-TO-PC4 on R1 |
| Cause | The deny rule for PC2 wasn't there |
| Fix | Added `20 deny ip host 192.168.10.12 host 192.168.30.11` |
| Result | PC2 blocked from PC4 |


Takeaways:

- An extended ACL matches on both source and destination addresses
- `show access-lists` shows the entries and the match counters


Screenshots:
- Problem.png: PC2 could ping PC4
- Diagnosis.png: the ACL did not included PC2
- Fix.png: added PC2 to the ACL
- Verify.png: PC2 not able to ping PC4 and ACL includes PC2 

