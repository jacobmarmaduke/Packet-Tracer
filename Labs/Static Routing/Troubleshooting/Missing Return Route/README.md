## Scenario 02: Missing Return Route

**Problem:** PC1 couldn't ping PC3 because R2 didn't have a route back to PC1's LAN

**Diagnosis:** I ran `show ip route` on R2 and saw that the route to 192.168.10.0/24 was missing. The pings from PC1 were reaching PC3, but R2 had no way to send the replies back

**Fix:** I added the missing static route:

```
en
conf t
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
```

**Verification:** I pinged PC3 (192.168.20.11) from PC1 and got replies. I also ran `show ip route` on R2 again to confirm the new route

### Summary

| Item | Details |
|---|---|
| Problem | PC1 couldn't ping PC3 across the two LANs |
| Where | Static route on R2 |
| Cause | No return route to 192.168.10.0/24 |
| Fix | Added the route with 10.0.0.1 as the next hop |
| Result | Ping worked |

Takeaways:

- Static routing needs routes in both directions (routers have to know how to reach the destination and how to send the replies back)
- `show ip route` is the best way to spot a missing route

Screenshots:
- Problem.png: failed ping
- Diagnosis.png: missing return static route
- Fix.png: corrected config
- Verify.png: successful ping

- 
