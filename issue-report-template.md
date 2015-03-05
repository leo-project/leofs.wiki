# Template of an issue report
## Purpose
- What purpose of LeoFS do you use?
    - Test
    - Production
    - Others

## Environments
- What version of LeoFS are you using?
- What version of Erlang are you using?
- What kind of virtualization(VMWare/Docker/Xen...) are you using or using Baremetal?
- What operating system(`uname -a`) and processor architecture(`cat /proc/cpuinfo`) and memory(`cat /proc/meminfo`) are you using?

## What happened and How to reproduce if possible
- What did you do?
- What did you expect to see?
- What did you see instead?

## System information
- Attach the result of issueing a status command(`leofs-adm status`).
- Attach the result of issueing a status command to a specific node(`leofs-adm status $nodename`) as necessary.
- Attach command histories.(`history|grep leofs-adm`)
- Attach configuration files(leo_(gateway|storage|manager).conf) as necessary.
- Attach the result of issueing a specific leofs-adm command(dump-ring, whereis, mq-stats,...) as necessary.
- Attach error log files if that exists.
- Attach a erl_crash.dump file if that exists.
- Attach a syslog(dmesg) if something related to erlang are outputed.