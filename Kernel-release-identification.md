This page summarizes differences of the different Drobo 5N kernel configs.

## Firmware 3.1.1

| command  | result |
| -------- | ------ |
| Dashboard > Status > System Information | `3.1.1 [8.35.45]` |
| `uname -a` | `Linux shockwave 3.2.27 #1 SMP Tue Dec 10 22:48:37 PST 2013 armv7l GNU/Linux` |
| `md5sum /proc/config.gz` | `b39cf8ba89a95acfc4a1e3c8169bcb1e` |
| `zcat /proc/config.gz | md5sum` | `10249af6f1e7df26482001b6f2eb5985` |
| `esa version` | N/A |
| `esa vxver` | N/A |
| `cat /sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model` | `5N             1` (13 spaces between `5N` and `1`) |

## Firmware 3.2.0

| command  | result |
| -------- | ------ |
| Dashboard > Status > System Information | `3.2.0 [8.45.72385]` |
| `uname -a` | `Linux shockwave 3.2.27 #1 SMP Tue Jan 20 22:32:55 PST 2015 armv7l GNU/Linux` |
| `md5sum /proc/config.gz` | `27eefe84d8527afff9be248c0591e8ba` |
| `zcat /proc/config.gz | md5sum` | `964c7f4d4491d4e269e7f17c659febd5` |
| `esa version` | `nasd built 22:21:13 Jan 20 2015 svn 72385` |
| `esa vxver` | `An error occurred executing the specified command` |
| `cat /sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model` | `5N             1` (13 spaces between `5N` and `1`) |

## Firmware 3.2.1

| command  | result |
| -------- | ------ |
| Dashboard > Status > System Information | `3.2.1 [8.55.73840]` |
| `uname -a` | `Linux shockwave 3.2.27 #1 SMP Wed Mar 25 11:27:02 PDT 2015 armv7l GNU/Linux` |
| `md5sum /proc/config.gz` | `27eefe84d8527afff9be248c0591e8ba` |
| `zcat /proc/config.gz | md5sum` | `964c7f4d4491d4e269e7f17c659febd5` |
| `esa version` | `nasd built 11:16:34 Mar 25 2015 svn 73840` |
| `esa vxver` | `An error occurred executing the specified command` |
| `cat /sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model` | `5N             1` (13 spaces between `5N` and `1`) |

## Firmware 3.2.2

| command  | result |
| -------- | ------ |
| Dashboard > Status > System Information | `3.2.2 [8.57.73889]` |
| `uname -a` | `Linux shockwave 3.2.27 #1 SMP Thu Mar 26 12:23:45 PDT 2015 armv7l GNU/Linux` |
| `md5sum /proc/config.gz` | `27eefe84d8527afff9be248c0591e8ba` |
| `zcat /proc/config.gz | md5sum` | `964c7f4d4491d4e269e7f17c659febd5` |
| `esa version` | `nasd built 12:12:41 Mar 26 2015 svn 73889` |
| `esa vxver` | `An error occurred executing the specified command` |
| `cat /sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model` | `5N             1` (13 spaces between `5N` and `1`) |

## Firmware 3.2.3

| command  | result |
| -------- | ------ |
| Dashboard > Status > System Information | `3.2.3 [8.62.74717]` |
| `uname -a` | `Linux Drobo5N 3.2.27 #1 SMP Wed May 27 10:54:24 PDT 2015 armv7l GNU/Linux` |
| `md5sum /proc/config.gz` | `27eefe84d8527afff9be248c0591e8ba` |
| `zcat /proc/config.gz | md5sum` | `964c7f4d4491d4e269e7f17c659febd5` |
| `esa version` | `nasd built 10:35:16 May 27 2015 svn 74717` |
| `esa vxver` | `3.2.3 8.62.74717` |
| `cat /sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model` | `5N             1` (13 spaces between `5N` and `1`) |

## Firmware 3.3.0

| command  | result |
| -------- | ------ |
| Dashboard > Status > System Information | `3.3.0 [8.75.76511]` |
| `uname -a` | `Linux Drobo5N 3.2.27 #1 SMP Fri Sep 11 15:49:38 PDT 2015 armv7l GNU/Linux` |
| `md5sum /proc/config.gz` | `191c922beadf2b6f986aaa59f612ae40` |
| `zcat /proc/config.gz | md5sum` | `ec6f4a2d7341be9be03665845d786221` |
| `esa version` | `nasd built 15:30:06 Sep 11 2015 svn 76511` |
| `esa vxver` | `3.3.0 8.75.76511` |
| `cat /sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model` | `5N            1` (13 spaces between `5N` and `1`) |

## Getting the firmware version from `nasd`

```
timeout -t 1 nc 127.0.0.1 5000 2> /dev/null | while read line; do
  if (echo ${line} | grep -q mVersion); then
    echo ${line} | sed 's|.*<mVersion>\(.*\)</mVersion>.*|\1|g'
    break;
  fi
done
```
