# VLANs and Trunking – Troubleshooting

## Case 01 – VLAN Connectivity Failure

**Issue:** PC1 unable to communicate with PC2 in the same VLAN

**Objective:** Identify the cause of the connectivity issue and restore communication between devices

### Step 1 – Identify the Problem

Tested connectivity between two PCs that were expected to communicate within VLAN 10

**Result:** The ping failed, indicating a connectivity issue

### Step 2 – Diagnose the Issue

Used the following command to inspect VLAN assignments:

```cisco
show vlan brief
```

**Finding:** Interface Fa0/1 was assigned to VLAN 20 instead of VLAN 10

### Step 3 – Apply the Fix

Reassigned the switch port to the correct VLAN

```cisco
conf t
int fa0/1
switchport access vlan 10
end
```

Verified the configuration using:

```cisco
show vlan brief
```

**Result:** Fa0/1 was correctly assigned to VLAN 10

### Step 4 – Verify Connectivity

Repeated the ping test between the two PCs

**Result:** Successful ping responses confirmed that connectivity was restored

### Troubleshooting Summary

| Item | Details |
|---|---|
| Problem | VLAN connectivity failure |
| Affected Device | Switch |
| Affected Interface | Fa0/1 |
| Root Cause | Incorrect VLAN assignment |
| Resolution | Reassigned interface to VLAN 10 |
| Verification | Successful ping |

### What I Learned

- How incorrect VLAN assignments affect network connectivity
- How to use `show vlan brief` to investigate VLAN membership
- How to correct switch port VLAN assignments
- How to verify connectivity after applying a fix

### Screenshots

1. `Step 1 Problem.png` – Failed connectivity test
2. `Step 2 Diagnosis.png` – VLAN assignment investigation
3. `Step 3 Fix.png` – Corrected switch configuration
4. `Step 4 Verify.png` – Successful connectivity test
