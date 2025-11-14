# meminfo

![version](https://img.shields.io/badge/version-1.0.0-blue)
![bash](https://img.shields.io/badge/language-bash-green)
![loc](https://img.shields.io/badge/lines_of_code-~10-informational)
![powered-by](https://img.shields.io/badge/powered_by-awk_&_bash-critical)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

`meminfo` is a small utility script that formats the default `/proc/meminfo` output into a human-readable, gigabyte-based display.  
Linux exposes memory statistics in kilobytes, which makes quick inspection inconvenient. This script reformats those values into gigabytes for easier interpretation.

## Features

- Reads directly from `/proc/meminfo`
- Converts all numeric memory values from kB to GB
- Produces clean, aligned output suitable for terminals or logs
- Requires only standard shell and `awk` (no external dependencies)

## Usage

To install, either add this directory to your path, or copy the script to /usr/bin

```bash
sudo cp ./meminfo /usr/bin
```

Then you can just run the script directly:

```bash
meminfo
```
