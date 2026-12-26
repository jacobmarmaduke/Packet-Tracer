## Scenario 01: Missing EIGRP Network Statement

**Problem:** PCs on R2's LAN couldn't ping PCs on R1's LAN because R1 wasn't advertising its LAN through EIGRP

**Diagnosis:** I ran `show ip protocols` on R1 and saw that `192.168.10.0/24` was missing from the EIGRP network statements

**Fix:** I added the missing network statement on R1:

```
en
conf t
router eigrp 100
network 192.168.10.0 0.0.0.255
end
```

**Verification:** On R2, `show ip route` showed the route to 192.168.10.0/24 with the `D` code for EIGRP. I also pinged 192.168.10.10 from a PC on R2's LAN and got replies

### Summary

| Item | Details |
|---|---|
| Problem | R2's LAN couldn't reach R1's LAN |
| Where | EIGRP network statements on R1 |
| Cause | 192.168.10.0/24 wasn't in the EIGRP config |
| Fix | Added `network 192.168.10.0 0.0.0.255` |
| Result | Route showed up on R2 and the ping worked |


Takeaways:

- A router has to advertise its LAN or the other routers won't learn it
- `show ip route` shows if the EIGRP routes actually showed up


Screenshots:
- Problem.png: PCs in R2's LAN couldn't ping PCs in R1's LAN
- Diagnosis.png: R1 was missing an EIGRP network statement
- Fix.png: added network statement
- Verify.png: PCs in R2's LAN could ping PCs in R1's LAN and the missing EIGRP network statement was added to R2's IP routing table

