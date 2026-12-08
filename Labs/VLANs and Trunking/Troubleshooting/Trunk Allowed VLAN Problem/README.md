---

## Scenario 02 – VLAN Traffic Not Passing Between Switches

**Issue:** Devices in VLAN 20 connected to different switches were unable to communicate

**Objective:** Identify why VLAN 20 traffic was not passing through the trunk connection and restore connectivity

### Step 1 – Identify the Problem

Tested connectivity between two PCs assigned to VLAN 20, with each PC connected to a different switch

**Result:** The ping failed, indicating a problem with VLAN traffic crossing the trunk

### Step 2 – Diagnose the Issue

Used the following command on Switch 1:

```cisco
show interfaces trunk
```

**Finding:** VLAN 20 was missing from the allowed VLAN list on interface Fa0/24. Only VLAN 10 was permitted across the trunk

### Step 3 – Apply the Fix

Update the trunk configuration to allow both VLANs

```cisco
conf t
int fa0/24
switchport trunk allowed vlan 10,20
end
```

Verify configuration using:

```cisco
show interfaces trunk
```

**Result:** VLANs 10 and 20 were both allowed across the trunk connection

### Step 4 – Verify Connectivity

Repeated the ping test between the two VLAN 20 PCs

**Result:** Successful ping responses confirmed that VLAN 20 traffic was passing between the switches again

### Troubleshooting Summary

| Item | Details |
|---|---|
| Problem | VLAN traffic not passing between switches |
| Affected Device | Switch 1 |
| Affected Interface | Fa0/24 |
| Root Cause | VLAN 20 missing from allowed VLAN list |
| Resolution | Allowed VLANs 10 and 20 on trunk |
| Verification | Successful ping |

### What I Learned

- That the allowed VLAN lists control which VLANs can cross a trunk
- To use `show interfaces trunk` to troubleshoot trunk connections
- The ways to modify the allowed VLAN list
- How to verify VLAN connectivity after correcting a trunk configuration

### Screenshots

1. `Step 1 Problem.png` – Failed ping between VLAN 20 devices
2. `Step 2 Diagnosis.png` – Trunk configuration showing VLAN 20 was not allowed
3. `Step 3 Fix.png` – Corrected trunk allowed VLAN configuration
4. `Step 4 Verify.png` – Successful ping after the correction
