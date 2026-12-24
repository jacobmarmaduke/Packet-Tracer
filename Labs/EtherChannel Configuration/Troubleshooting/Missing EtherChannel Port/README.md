## Scenario 02: Missing EtherChannel Member Port

**Problem:** Fa0/24 on SW2 had been removed from EtherChannel group 1, so only one link was left in the EtherChannel

**Diagnosis:** I ran `show etherchannel summary` on both switches and saw that Fa0/24 wasn't bundled into Port-channel 1 anymore. Only Fa0/23 was still in the bundle

**Fix:** I added Fa0/24 back into group 1 using LACP:

```
en
conf t
int fa0/24
channel-group 1 mode active
end
```

**Verification:** I ran `show etherchannel summary` again and both Fa0/23 and Fa0/24 were bundled into Port-channel 1

### Summary

| Item | Details |
|---|---|
| Problem | Only one link was in the EtherChannel |
| Where | Fa0/24 on SW2 |
| Cause | Port was removed from channel group 1 |
| Fix | Added it back with `channel-group 1 mode active` |
| Result | Both links bundled in Port-channel 1 |


Takeaways:

- Every link you want in the EtherChannel has to be in the channel group
- `show etherchannel summary` shows which ports are connected in the Etherchannel
- LACP will bundle the ports both both sides have to use compatible modes


Screenshots:
- Problem.png: Etherchannel missing port member
- Diagnosis.png: Etherchannel was missing on port Fa0/24 on SW2
- Fix.png: Added Fa0/24 to the Etherchannel on SW2
- Verify.png: Etherchannel formed

