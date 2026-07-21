# Network Assessment Report

## Student Information

.Name|Olanya Joel
.Student ID|cybertierTwo 01
.Date|20 July 2026
.Class/Section|Cyber Class/IT

## Network Information


|Assigned Network|192.168.100.0/24|
|Subnet Mask|255.255.255.0|
|Network Address|192.168.100.0|
|Broadcast Address|192.168.100.255|
|Usable IP Range|192.168.100.1 – 192.168.100.254|
|Number of Usable Hosts|254|
|Number of Hosts Discovered|15|

\---

## 1\. Host Discovery

**Command:**

```
nmap -sn -R --script=nbstat -T4 --min-parallelism 30 -oA host\\\_discovery\\\_results 192.168.100.0/24
```

**Scan Summary:** Nmap 7.99 initiated Mon Jul 20 15:57:12 2026. Scanned 256 IP addresses; completed in 10.68 seconds; **15 hosts up**.

**Discovered Hosts:**

|#|IP Address|MAC Address|Vendor / Manufacturer|Ping Method|
|-|-|-|-|-|
|1|192.168.100.1|B8:5D:C3:13:03:BB|Huawei Technologies|arp-response|
|2|192.168.100.8|1E:9E:18:0E:8B:3E|—|arp-response|
|3|192.168.100.21|14:AC:60:ED:F0:C9|Cloud Network Technology Singapore PTE.|arp-response|
|4|192.168.100.27|AA:93:1F:F8:74:57|—|arp-response|
|5|192.168.100.34|14:AC:60:DE:B9:43|Cloud Network Technology Singapore PTE.|arp-response|
|6|192.168.100.36|C0:B5:D7:6D:45:BD|Chongqing Fugui Electronics|arp-response|
|7|192.168.100.40|—|—|localhost-response|
|8|192.168.100.45|14:AC:60:EE:15:21|Cloud Network Technology Singapore PTE.|arp-response|
|9|192.168.100.49|7A:A5:29:87:EE:E1|—|arp-response|
|10|192.168.100.76|A8:93:4A:F8:99:F5|Chongqing Fugui Electronics|arp-response|
|11|192.168.100.137|0E:80:4F:21:68:55|—|arp-response|
|12|192.168.100.152|DE:A9:20:15:CD:12|—|arp-response|
|13|192.168.100.162|2A:AD:89:72:FE:07|—|arp-response|
|14|192.168.100.169|B0:72:BF:CD:7C:FF|Murata Manufacturing|arp-response|
|15|192.168.100.193|5E:FD:BB:1C:79:82|—|arp-response|

*Note: 192.168.100.40 was identified via localhost-response, indicating it is the scanning host itself.*

\---

## 2\. Port Scan

**Target:** 192.168.100.1
**Command:**

```
nmap -sV -p- -T5 -Pn --min-parallelism 50 --max-rtt-timeout 500ms --open -oA port\\\_scan\\\_results 192.168.100.1
```

**Scan Summary:** Nmap 7.99 initiated Mon Jul 20 15:57:39 2026. 1 IP address (1 host up) scanned in 234.05 seconds.

**Host Details:**

|Field|Value|
|-|-|
|IP Address|192.168.100.1|
|MAC Address|B8:5D:C3:13:03:BB|
|Vendor|Huawei Technologies|
|Ping Result|arp-response|

**Port Scan Results (Open Ports):**

|Port|Protocol|State|Service|Reason|Extra Info|
|-|-|-|-|-|-|
|53|tcp|open|domain|syn-ack|generic dns response: NOTIMP|
|80|tcp|open|http|syn-ack|—|
|27998|tcp|open|unknown|syn-ack|—|
|37443|tcp|open|unknown|syn-ack|—|

**Additional details:**

* 65,527 ports scanned were **closed** (all replied with `reset`).
* 4 ports scanned were **filtered** (all replied with `no-response`).

\---

## 3\. Observations \& Notes

* The device at **192.168.100.1** (Huawei Technologies) is almost certainly the network's gateway/router, given it holds the `.1` address, runs a DNS service (port 53), and exposes an HTTP admin interface (port 80).
* Two unidentified open ports (**27998, 37443**) on the gateway could not be fingerprinted by service/version detection and warrant manual follow-up (e.g., banner grabbing) to determine what they are running.
* Three devices share the vendor prefix **Cloud Network Technology Singapore PTE.** (192.168.100.21, .34, .45), suggesting a batch of similar networked devices (commonly associated with IP camera / IoT hardware manufacturers).
* Two devices share the vendor **Chongqing Fugui Electronics** (192.168.100.36, .76), a Foxconn-affiliated manufacturer, again suggesting similar device types.
* 192.168.100.40 responded as the scanning host itself (localhost-response) rather than via ARP.
* 5 of the 15 discovered hosts had no resolvable MAC vendor, meaning the manufacturer OUI could not be matched.

