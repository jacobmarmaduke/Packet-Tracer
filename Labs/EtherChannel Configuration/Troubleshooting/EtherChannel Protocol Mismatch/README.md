## Scenario 01: EtherChannel Protocol Mismatch

**Problem:** The EtherChannel between SW1 and SW2 wouldn't form because the two switches were using different protocols

**Diagnosis:** I ran `show running-config` and `show etherchannel summary` on both switches. SW1 was set to LACP `mode active` and SW2 was set to PAgP `mode desirable`

**Fix:** I removed the EtherChannel config on SW2 and recreated it with LACP to match SW1:

```
en
conf t
interface range fa0/23-24
no channel-group 1
channel-group 1 mode active
end
```

**Verification:** I ran `show etherchannel summary` on both switches and both links were bundled into Port-channel 1. I also pinged between PCs across the switches and got replies

### Summary

| Item | Details |
|---|---|
| Problem | EtherChannel between SW1 and SW2 wouldn't form |
| Where | Fa0/23-24 on SW2 |
| Cause | SW1 used LACP and SW2 used PAgP |
| Fix | Changed SW2 to LACP (`mode active`) |
| Result | Port-channel 1 came up with both links bundled |


Takeaways:

- Both switches have to use the same EtherChannel protocol
- LACP uses `active` or `passive`, and PAgP uses `desirable` or `auto`
- `show etherchannel summary` shows whether the ports actually bundled


Screenshots:
- Problem.png: Etherchannel could not form
- Diagnosis.png: SW2 was using PAgP not LACP
- Fix.png: changed SW2 to use LACP
- Verify.png: Etherchannel formed

