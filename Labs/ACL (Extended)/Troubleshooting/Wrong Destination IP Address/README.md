## Scenario 02: Wrong Destination IP Address

**Problem:** PC2 could still ping PC4 because the extended ACL had the wrong destination IP address

**Diagnosis:** I ran `show access-lists` on R1 and saw that the deny statement for PC2 pointed at `192.168.30.10` instead of PC4's real address `192.168.30.11`

**Fix:** I removed the bad line and added it back with the right destination:

```
en
conf t
ip access-list extended BLOCK-PC1-PC2-TO-PC4
no 20
20 deny ip host 192.168.10.12 host 192.168.30.11
end
```

**Verification:** I pinged PC4 from PC2 again and it failed. I also checked the match counters in `show access-lists` and the corrected deny rule was matching traffic

### Summary

| Item | Details |
|---|---|
| Problem | PC2 could ping PC4 when it should have been blocked |
| Where | ACL BLOCK-PC1-PC2-TO-PC4 on R1 |
| Cause | Deny rule had 192.168.30.10 as the destination instead of 192.168.30.11 |
| Fix | Replaced line 20 with the right destination address |
| Result | PC2 blocked from PC4 |


Takeaways:

- An extended ACL has to have the right destination as well as the right source
- You should check the destination address when a deny rule isn't blocking anything
- `show access-lists` shows the entries and the match counters


Screenshots:
- Problem.png: PC2 could ping PC4
- Diagnosis.png: the ACL had the wrong destination IP address
- Fix.png: removed the wrong destination IP address and add the correct one
- Verify.png: PC2 not able to ping PC4 and ACL has the correct destination IP address

