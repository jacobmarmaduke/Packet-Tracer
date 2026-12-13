## Scenario 01: Incorrect Static Route

**Problem:** PC1 couldn't ping PC3 because R1 had the wrong next-hop address in its static route

**Diagnosis:** I ran `show ip route` on R1 and saw that the route to 192.168.20.0/24 pointed to 10.0.0.3 instead of 10.0.0.2, which is R2's actual address

**Fix:** I removed the bad route and added the correct one:

```
en
conf t
no ip route 192.168.20.0 255.255.255.0 10.0.0.3
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
```

**Verification:** I pinged PC3 (192.168.20.11) from PC1 and got replies. I also ran `show ip route` again to confirm the corrected route

### Summary

| Item | Details |
|---|---|
| Problem | PC1 couldn't ping PC2 across the two LANs |
| Where | Static route on R1 (Cisco 1941) |
| Cause | Next hop was 10.0.0.3 instead of 10.0.0.2 |
| Fix | Replaced the route with the right next hop |
| Result | Ping worked |

Takeaways:

- A static route needs the right next-hop address to work
- `show ip route` is a way to see all the routes
- A route can be in the config and still point to an address that is not on the network

Screenshots:
- Problem.png: failed ping
- Diagnosis.png: incorrect static route
- Fix.png: corrected config
- Verify.png: successful ping
