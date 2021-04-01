## TrueNAS Decommission

### Day 1: 4/1/2021
1. First step to decommissioning TrueNAS was removing the ISCSI adapters and removing the vSAN adapters from the three nested ESXI machines.
2. This ended pretty painlessly, now I just simply decommissioned the datastores, shut down the trueNAS box, and deleted it from the disk.