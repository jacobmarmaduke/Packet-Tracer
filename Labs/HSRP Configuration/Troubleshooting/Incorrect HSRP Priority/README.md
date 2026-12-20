## Scenario 01: Incorrect HSRP Priority

**Problem:** R2 became the Active HSRP router instead of R1 because its priority was higher

**Diagnosis:** I ran `show standby` on R2 and saw that its priority was 120, higher than R1's 110. R2 also had preemption turned on, so it took over the Active role

**Fix:** I set R2's priority back to 100 and turned off preemption:

```
en
conf t
int g0/1
no standby 1 preempt
standby 1 priority 100
end
```

**Verification:** I ran `show standby brief` on both routers and R1 was Active again with R2 as Standby

### Summary

| Item | Details |
|---|---|
| Problem | R2 became Active instead of R1 |
| Where | HSRP priority on R2 |
| Cause | R2 priority was 120 and R1's was 110, with preempt on |
| Fix | Set R2 back to priority 100 and removed preempt |
| Result | R1 Active, R2 Standby |

Takeaways:

- HSRP priority decides which router is preferred as Active
- The higher priority wins, and with preempt on it can take over from the current Active router
- `show standby` and `show standby brief` shows the priority and the state of the router


Screenshots:
- Problem.png: R2 shows as the active router
- Diagnosis.png: R2 had the higher priority and preempt on
- Fix.png: removed preempt and change priority
- Verify.png: R2 back as standby

