## Scenario 02: EIGRP Neighbor Adjacency Failure

**Problem:** R1 and R2 couldn't form an EIGRP neighbor relationship, so the routers stopped exchanging routes

**Diagnosis:** I ran `show ip eigrp neighbors` on R1 and R2 was missing from the neighbor table. On R2, `show ip protocols` showed it was running EIGRP AS 200 instead of AS 100. Routers have to be in the same AS to become neighbors, so the adjacency never formed

**Fix:** I removed the AS 200 process on R2 and set it up again under AS 100:

```
en
conf t
no router eigrp 200
router eigrp 100
network 10.0.0.0 0.0.0.3
network 10.0.0.4 0.0.0.3
network 192.168.20.0 0.0.0.255
no auto-summary
end
```

**Verification:** I ran `show ip eigrp neighbors` and R2 showed up again in the tables on R1 and R3

### Summary

| Item | Details |
|---|---|
| Problem | R1 and R2 couldn't become EIGRP neighbors |
| Where | EIGRP process on R2 |
| Cause | R2 was in AS 200 and the others were in AS 100 |
| Fix | Recreated the EIGRP config on R2 under AS 100 |
| Result | Neighbors came back |


Takeaways:

- EIGRP routers need the same AS number to become neighbors
- If the AS number doesn't match then no adjacency is formed and no routes are exchanged
- `show ip eigrp neighbors` shows whether the adjacency is up


Screenshots:
- Problem.png: R1 and R2 couldn't become EIGRP neighbors
- Diagnosis.png: R2 had the wrong AS number in the EIGRP process
- Fix.png: corrected the AS number on R2
- Verify.png: R1 and R2 became EIGRP neighbors
