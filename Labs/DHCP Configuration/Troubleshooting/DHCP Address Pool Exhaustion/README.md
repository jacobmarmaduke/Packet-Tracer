## Scenario 02: DHCP Address Pool Exhaustion

**Problem:** PC1 couldn't get an IP address from DHCP because the whole address range had been excluded

**Diagnosis:** I ran `show running-config` on R1 and saw that the entire usable range (`192.168.10.1` to `192.168.10.254`) was excluded from DHCP. With every address excluded, the DHCP pool had nothing left to give out

**Fix:** I removed the bad exclusion and set the correct one:

```
en
conf t
no ip dhcp excluded-address 192.168.10.1 192.168.10.254
ip dhcp excluded-address 192.168.10.1 192.168.10.10
end
```

**Verification:** I renewed PC1's DHCP lease and it got a valid address in the 192.168.10.0/24 network

### Summary

| Item | Details |
|---|---|
| Problem | PC1 couldn't get an IP from DHCP |
| Where | DHCP pool LAN1 on R1 |
| Cause | Whole address range was excluded |
| Fix | Removed the exclusion |
| Result | PC1 got an address |


Takeaways:

- Excluded addresses can't be handed out to clients
- If the whole usable range is excluded, clients get nothing
- `show running-config` are good ways to check what's available in a DHCP pool, you can also use `show ip dhcp pool`


Screenshots:
- Problem.png: DHCP request failed
- Diagnosis.png: entire address range was excluded
- Fix.png: removed exclusion and set new one
- Verify.png: DHCP request success

