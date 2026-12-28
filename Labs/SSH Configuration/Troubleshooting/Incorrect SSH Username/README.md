## Scenario 01: Incorrect SSH Username

**Problem:** PC1 couldn't SSH into R1 with the `admin` username because the router had a different username configured

**Diagnosis:** I ran `show running-config` on R1 and saw that the configured username was `networkadmin` instead of `admin`. Since the SSH login checks the local accounts, there was no `admin` account for it to match

**Fix:** I removed the wrong username and added `admin` back:

```
en
conf t
no username networkadmin
username admin secret LAB123!
end
```

**Verification:** From PC1 I connected to R1 with:

```
ssh -l admin 192.168.10.1
```

I entered the SSH password, then ran `en` and the enable password to get to privileged EXEC mode (`R1#`)

### Summary

| Item | Details |
|---|---|
| Problem | SSH login with admin failed |
| Where | Local username on R1 |
| Cause | Username was `networkadmin` instead of `admin` |
| Fix | Removed `networkadmin` and added `admin` |
| Result | SSH login worked and I reached `R1#` |


Takeaways:

- The username in the SSH command has to match a configured account
- `show running-config` shows which usernames are configured


Screenshots:
- Problem.png: SSH login failed
- Diagnosis.png: wrong username on R1
- Fix.png: removed wrong username and added correct username
- Verify.png: SSH login successful

