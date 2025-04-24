# Partitions
Information on the standard Discovery partitions can be found [here](https://rc.northeastern.edu/partitions/). 
We'll describe the NetSI-specific partitions in this table; you can also get this information by running `scontrol show partition` in a Discovery shell:

| Partition Name | Default Allotted Time | Number of Nodes | Number of CPUs | RAM limit (unsure of this info!!) |
|----------------|-----------------------|-----------------|----------------|-----------------------------------|
| `netsi_gpu` | 1 day | 3 | 120 | not sure!! |
| `netsi_largemem` | 1 day | 3 | 256 | at least 5 TB? |
| `netsi_standard` | 1 day | 64 | 1984 | between 256 and 512 GB according to when it yelled at me | 
