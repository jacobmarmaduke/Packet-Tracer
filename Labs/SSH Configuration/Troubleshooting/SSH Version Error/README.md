## Scenario 02: SSH Version Error

**Problem:** R1 was set to SSH version 1.5 instead of the more secure version 2. SSH logins still worked, but the router was using the older version

**Diagnosis:** I ran `show ip ssh` on R1 and saw that it was running SSH version 1.5

**Fix:** I set the router back to SSH version 2:

```
en
conf t
ip ssh version 2
end
```

**Verification:** I ran `show ip ssh` again and it showed version 2, then connected to R1 from PC1 with:

```
ssh -l admin 192.168.10.1
```

### Summary

| Item | Details |
|---|---|
| Problem | R1 was using SSH version 1.5 |
| Where | SSH config on R1 |
| Cause | Wrong SSH version was configured |
| Fix | Set `ip ssh version 2` |
| Result | Version 2 confirmed and SSH login worked |


Takeaways:

- SSH version 2 is more secure than version 1.5
- `show ip ssh` shows the SSH status and version


Screenshots:
- Problem.png: R1 using SSH version 1.5
- Diagnosis.png: `show ip ssh` shows version 1.5
- Fix.png: set SSH to version 2
- Verify.png: `show ip ssh` confims version 2

