# meminfo

![version](https://img.shields.io/badge/version-1.0.0-blue)
![bash](https://img.shields.io/badge/language-bash-green)

`meminfo` is a small utility script that formats the default `/proc/meminfo` output into a human-readable, gigabyte-based display.  
Linux exposes memory statistics in kilobytes, which makes quick inspection inconvenient. This script reformats those values into gigabytes for easier interpretation.

## Features

- Reads directly from `/proc/meminfo`
- Converts all numeric memory values from kB to GB
- Produces clean, aligned output suitable for terminals or logs
- Requires only standard shell and `awk` (no external dependencies)

## Usage

Run the script directly:

```bash

meminfo

```

## Output Example

MemTotal:            46.95 GB
MemFree:             0.89 GB
MemAvailable:        42.31 GB
Buffers:             0.01 GB
Cached:              40.77 GB
SwapCached:          0.01 GB
Active:              4.95 GB
Inactive:            38.66 GB
Active(anon):        2.75 GB
Inactive(anon):      0.12 GB
Active(file):        2.20 GB
Inactive(file):      38.54 GB
SwapTotal:           0.50 GB
SwapFree:            0.15 GB
Dirty:               1.33 GB
AnonPages:           2.83 GB
Mapped:              0.54 GB
Shmem:               0.03 GB
KReclaimable:        1.25 GB
Slab:                1.64 GB
SReclaimable:        1.25 GB
SUnreclaim:          0.39 GB
KernelStack:         0.01 GB
PageTables:          0.02 GB
CommitLimit:         23.98 GB
Committed_AS:        9.84 GB
VmallocTotal:        32768.00 GB
VmallocUsed:         0.12 GB
Percpu:              0.04 GB
DirectMap4k:         39.71 GB
DirectMap2M:         8.20 GB
DirectMap1G:         2.00 GB


