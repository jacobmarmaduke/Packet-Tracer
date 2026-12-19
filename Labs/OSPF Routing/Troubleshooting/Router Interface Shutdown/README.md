## Scenario 02: Router Interface Shutdown

**Problem:** R1 lost its OSPF neighbor with R2, so it couldn't reach the remote LAN

**Diagnosis:** I ran `show ip interface brief` on R1 and saw that G0/0 was administratively down. With the interface down, no OSPF neighbor could form

**Fix:** I brought the interface back up:

```
en
conf t
int g0/0
no shutdown
end
```

**Verification:** I ran `show ip interface brief` and G0/0 was up/up. I also ran `show ip ospf neighbor` and R2 was back in the FULL state

### Summary

| Item | Details |
|---|---|
| Problem | R1 lost its OSPF neighbor with R2 |
| Where | G0/0 on R1 |
| Cause | Interface was administratively down |
| Fix | Ran `no shutdown` on the interface |
| Result | R2 back in FULL state |


Takeaways:

- An interface has to be up for OSPF neighbors to form
- `show ip interface brief` shows the interface status
- `no shutdown` turns an administratively down interface back on

Screenshots:
- Problem.png: missing neighbor
- Diagnosis.png: router interface down
- Fix.png: brought interface back up
- Verify.png: restored OSPF neighbor

