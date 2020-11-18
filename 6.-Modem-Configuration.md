# systemd service

A `systemd` service has been [written and provided](https://github.com/ncsuseniordesign-project4/TI-IoT-Pocket-Gateway/tree/main/systemd) which can be used to configure the cellular modem. The `systemd` service as written is configured for use with the [Things Mobile](https://www.thingsmobile.com/private/thingsmobile) network. This configuration is controlled by the [`qmi-network.conf`](https://github.com/ncsuseniordesign-project4/TI-IoT-Pocket-Gateway/blob/main/systemd/qmi-network.conf) and can be adjusted for other networks as needed. For example, the [Hologram](https://www.hologram.io/) network can be used by using this `qmi-network.conf`:

```
APN=hologram
```

# Configuration Notes

The kernel output shows that the modem exposes four serial ports, `/dev/ttyUSB0` through `/dev/ttyUSB3`, of which `/dev/ttyUSB2` and `/dev/ttyUSB3` provide access for sending manual AT commands (the `ttyUSB` ports may be different depending on the order the USB devices were initialized in, verify via `dmesg` or `lsusb`). The kernel output also shows that the cellular modem is registered with the Qualcomm MSM interface (QMI) driver, `qmi_wwan`. This driver then creates the `wwan0` network interface for the cellular modem as well as the QMI device at `/dev/cdc-wdm0`.

As the cellular modem was set up by the Linux kernel using QMI the tools provided by Debian’s `libqmi-utils` package are used to configure and start the cellular network connection. Specifically, the `qmicli` and `qmi-network` tools are used by the custom systemd service. As these tools use QMI they mostly remove the need to manually send AT commands to configure the, provided that the GPRS PDP context for the cellular modem is configured correctly.

## GPRS PDP Context

Should the GPRS PDP context need to be configured manually it can be done by using the `AT+CGATT`, `AT+CGDCONT`, `AT+GCACT` commands. For example, to manually configure the GPRS PDP context when using the Hologram network, the following commands can be used:

* `AT+CGATT=1`
* `AT+CGDCONT=1,"IP","hologram","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0`
* `AT+GCACT=1,1`

The exact values to set depend on the network in use. Once the GPRS PDP context is set up correctly the modem status LED should now be blinking every three seconds. Depending on the network it may also be necessary to establish a network connection manually via AT commands before fully switching over to using the QMI interface. This is required of the Hologram network, for example, and can be achieved via the following commands:

* `AT+CFUN=1`
* `AT+CNMP=38`
* `AT+CMNB=1`
* `AT+CSTT="hologram"`
* `AT+CIICR`
* `AT+CIFSR`

After the final command is executed an IP address should be returned. It will now be possible to use the systemd service provided in the GitHub repo. Note that the above AT commands can also be added to the systemd service when using the Hologram network to remove the need for sending the AT commands manually. As not all cellular networks used, for example the Things Mobile network, require such configuration the above AT commands have been omitted from the systemd service.

### Cellular Modem Debugging

When working with the cellular modem it may be necessary to use AT commands to debug and test the network status. This section shows examples of how to check the signal quality, scan for networks, identify usable networks, then finally understand the output from the systemd service. Things Mobile and Google Fi SIM cards were used, where Things Mobile provided a successful network connection and Google Fi did not.

The following output shows a signal quality report and operators when using a Things Mobile SIM card, which shows a good signal of `23` (via the `at+csq` command) which according to the AT Command manual means the signal is within the range of -110 to -54 dBm. The `at+cops=?` command displays the available operators, showing that the Verizon Wireless network is set as the current operator and AT&T is available. This was determined via the AT Command manual which states the format of the `at+cops=?` response is `(<status>, <operator>, <mode>, <format>, <network access technology>)`, where a status of `2` represents the current operator and `1` is an available operator. The response also shows that the modem is using LTE Cat-M1 as specified by a value of `7` for the network access technology.

```
Welcome to minicom 2.7
OPTIONS: I18n
Compiled on Apr 22 2017, 09:14:19.
Port /dev/ttyUSB2, 01:07:49
Press CTRL-A Z for help on special keys
at+csq
+CSQ: 23,99
OK
at+cops=?
+COPS: (2,"Verizon Wireless","VZW","311480",7),(1,"AT&T","AT&T","310410",7),(1,"313 100","313 100","313100",7),,(0,1,2,3,4),(0,1,2)
OK
```

The following output shows a signal quality report and operators when using a Project Fi SIM card. While the `at+csq` output shows a good signal quality the `at+cops=?` output shows that Project FI is a forbidden operator due to a value of `3` for the status. This shows that a Project Fi SIM is not supported, at least ‘out of the box’.

```
Welcome to minicom 2.7
OPTIONS: I18n
Compiled on Apr 22 2017, 09:14:19.
Port /dev/ttyUSB2, 01:26:55
Press CTRL-A Z for help on special keys
at+csq
+CSQ: 23,99
OK
at+cops=?
+COPS: (1,"AT&T","AT&T","310410",7),(3,"313 100","313 100","313100",7),(3,"Google Fi","Google F","311480",7),,(0,1,2,3,4),(0,1,2)
OK
```

With the AT command output showing the cellular modem has good signal quality and a usable operator when using the Things Mobile SIM card the QMI commands and udhcpc (Linux DHCP client) were used to fully establish a network connection. The following log output shows the cellular modem connecting to the network using QMI via the tooling provided by Debian’s `libqmi-utils` package.

```
● sim7000A.service - SIM7000A Connection Service
   Loaded: loaded (/etc/systemd/system/sim7000A.service; disabled; vendor preset: enabled)
   Active: active (running) since Thu 2020-04-16 18:20:31 UTC; 1 weeks 6 days ago
  Process: 1944 ExecStartPre=/usr/local/bin/sim7000A-qmi-start (code=exited, status=0/SUCCESS)
 Main PID: 1978 (udhcpc)
    Tasks: 1 (limit: 4915)
   CGroup: /system.slice/sim7000A.service
           └─1978 /sbin/udhcpc -f -i wwan0
Apr 16 18:20:30 beaglebone sim7000A-qmi-start[1944]: Saving state at /tmp/qmi-network-state-cdc-wdm0... (CID: 1)
Apr 16 18:20:31 beaglebone sim7000A-qmi-start[1944]: Saving state at /tmp/qmi-network-state-cdc-wdm0... (PDH: 2197774928)
Apr 16 18:20:31 beaglebone sim7000A-qmi-start[1944]: Network started successfully
Apr 16 18:20:31 beaglebone systemd[1]: Started SIM7000A Connection Service.
Apr 16 18:20:31 beaglebone udhcpc[1978]: udhcpc (v1.22.1) started
Apr 16 18:20:31 beaglebone uchcpc[1984]: wwan0: deconfigured
Apr 16 18:20:31 beaglebone udhcpc[1978]: Sending discover...
Apr 16 18:20:31 beaglebone udhcpc[1978]: Sending select for 10.193.198.64...
Apr 16 18:20:31 beaglebone udhcpc[1978]: Lease of 10.193.198.64 obtained, lease time 7200
Apr 16 18:20:31 beaglebone uchcpc[1992]: wwan0: bound: IP=10.193.198.64/255.255.255.128 router=10.193.198.65 domain="" dns="212.9.0.135 212.9.0.136" lease=7200
```

As can be seen the cellular modem received an IP address of `10.193.198.64`. The `ping` command was used to verify that the network connection worked. The following output shows Google was reachable via the cellular connection.

```
debian@beaglebone:/var/lib/cloud9$ ping -c 4 -I wwan0 www.google.com
PING www.google.com (216.58.201.228) from 10.193.198.64 wwan0: 56(84) bytes of data.
64 bytes from fra02s18-in-f4.1e100.net (216.58.201.228): icmp_seq=1 ttl=47 time=211 ms
64 bytes from fra02s18-in-f4.1e100.net (216.58.201.228): icmp_seq=2 ttl=47 time=252 ms
64 bytes from fra02s18-in-f4.1e100.net (216.58.201.228): icmp_seq=3 ttl=47 time=219 ms
64 bytes from fra02s18-in-f4.1e100.net (216.58.201.228): icmp_seq=4 ttl=47 time=251 ms
--- www.google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3001ms
rtt min/avg/max/mdev = 211.915/233.825/252.453/18.229 ms 
```