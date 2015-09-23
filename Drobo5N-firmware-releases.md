# 3.1.1 <sub><sup>[zip](http://files.drobo.com/webrelease/5N/Drobo-5N-firmware-3.1.1.zip) [notes](http://files.drobo.com/webrelease/5N/Release-Notes-firmware-5N-3.1.1.pdf)</sup></sub>

No `/usr/bin/esa`.

```
# uname -a
Linux shockwave 3.2.27 #1 SMP Tue Dec 10 22:48:37 PST 2013 armv7l GNU/Linux
# timeout -t 1 telnet localhost 5000 | grep -A1 mVersion
    <mVersion>3.1.1 [8.35.45]</mVersion>
    <mReleaseDate>Dec 10 2013,22:25:23</mReleaseDate>
# cat "/sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model"
5N             1
```

# 3.2.0 <sub><sup>[zip](http://files.drobo.com/webrelease/5N/Drobo-5N-firmware-3-2-0.zip) [notes](http://files.drobo.com/webrelease/5N/Release-Notes-firmware-5N-3.2.0.pdf)</sup></sub>

```
# uname -a
Linux shockwave 3.2.27 #1 SMP Tue Jan 20 22:32:55 PST 2015 armv7l GNU/Linux
# esa version
nasd built 22:21:13 Jan 20 2015 svn 72385
# timeout -t 1 telnet localhost 5000 | grep -A1 mVersion
    <mVersion>3.2.0 [8.45.72385]</mVersion>
    <mReleaseDate>Jan 20 2015,22:11:47</mReleaseDate>
# cat "/sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model"
5N             1
```

# 3.2.1 <sub><sup>[zip](http://files.drobo.com/webrelease/5N/Drobo-5N-firmware-3.2.1.zip) [notes](http://files.drobo.com/webrelease/5N/Release-Notes-firmware-5N-3.2.1.pdf)</sup></sub>

```
# uname -a
Linux Drobo5N 3.2.27 #1 SMP Wed Mar 25 11:27:02 PDT 2015 armv7l GNU/Linux
# esa version
nasd built 11:16:34 Mar 25 2015 svn 73840
# timeout -t 1 telnet localhost 5000 | grep -A1 mVersion
    <mVersion>3.2.1 [8.55.73840]</mVersion>
    <mReleaseDate>Mar 25 2015,11:07:33</mReleaseDate>
# cat "/sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model"
5N             1
```

# 3.2.2 <sub><sup>[zip](http://files.drobo.com/webrelease/5N/Drobo-5N-firmware-3.2.2.zip) [notes](http://files.drobo.com/webrelease/5N/Release-Notes-firmware-5N-3.2.2.pdf)</sup></sub>

```
# uname -a
Linux shockwave 3.2.27 #1 SMP Thu Mar 26 12:23:45 PDT 2015 armv7l GNU/Linux
# esa version
nasd built 12:12:41 Mar 26 2015 svn 73889
# timeout -t 1 telnet localhost 5000 | grep -A1 mVersion
    <mVersion>3.2.2 [8.57.73889]</mVersion>
    <mReleaseDate>Mar 26 2015,12:03:14</mReleaseDate>
# cat "/sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model"
5N             1
```

# 3.2.3 <sub><sup>[zip](http://files.drobo.com/webrelease/5N/Drobo5N_Firmware_3-2-3.zip) [notes](http://files.drobo.com/webrelease/5N/Release-Notes-firmware-5N-3.2.3.pdf)</sup></sub>

```
# uname -a
Linux Drobo5N 3.2.27 #1 SMP Wed May 27 10:54:24 PDT 2015 armv7l GNU/Linux
# esa version
nasd built 10:35:16 May 27 2015 svn 74717
# esa vxver 
3.2.3 8.62.74717
# timeout -t 1 telnet localhost 5000 | grep -A1 mVersion
    <mVersion>3.2.3 [8.62.74717]</mVersion>
    <mReleaseDate>May 27 2015,10:18:13</mReleaseDate>
# cat "/sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model"
5N             1
```

# 3.3.0 <sub><sup>[zip](http://files.drobo.com/webrelease/5N/Drobo5N_Firmware_3-3-0.zip) [notes](http://files.drobo.com/webrelease/5N/Release-Notes-firmware-5N-3.3.0.pdf)</sup></sub>

```
# uname -a
Linux Drobo5N 3.2.27 #1 SMP Fri Sep 11 15:49:38 PDT 2015 armv7l GNU/Linux
# esa version
nasd built 15:30:06 Sep 11 2015 svn 76511
# esa vxver 
3.3.0 8.75.76511
# timeout -t 1 telnet localhost 5000 | grep -A1 mVersion
    <mVersion>3.3.0 [8.75.76511]</mVersion>
    <mReleaseDate>Sep 11 2015,15:17:33</mReleaseDate>
# cat "/sys/devices/dri_dnas_primary/dnas_adp_1/host0/target0:0:0/0:0:0:0/model"
5N             1
```