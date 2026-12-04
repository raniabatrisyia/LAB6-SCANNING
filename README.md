# Lab 6: Scanning

| | |
|---|---|
| **Name** | RANIA BATRISYIA BINTI ABDUL RAHIM |
| **Student ID** | 52215125343 |
| **Class** | L01-B04 |
| **Course** | IKB21004 / IKB21403 Vulnerability Analysis |
| **Lab** | Lab 6 – Scanning (Individual) |

> **Scope and authorisation.** Active scanning in Labs A and B was limited to my own Kali Linux machine (`localhost`) and `scanme.nmap.org` (`45.33.32.156`), a host that the Nmap Project provides specifically for practice scans. Lab C was carried out offline using the files supplied for the lab: `packet1.pcap`, `packet2.pcap` and `Network_Scan.nessus`. No other systems were scanned.

## Table of Contents

1. [Introduction and Environment](#1-introduction-and-environment)
2. [Lab A – Nmap](#2-lab-a--nmap)
3. [Lab B – Metasploit Port Scanning](#3-lab-b--metasploit-port-scanning)
4. [Lab C – File Analysis and Vulnerability Assessment](#4-lab-c--file-analysis-and-vulnerability-assessment)
   - [Question 1 – packet1.pcap](#question-1--packet1pcap)
   - [Question 2 – packet2.pcap](#question-2--packet2pcap)
   - [Question 5 – Nessus and Ghostcat](#question-5--nessus-and-ghostcat)
5. [Summary of Findings](#5-summary-of-findings)
6. [General Conclusion](#6-general-conclusion)
7. [Limitations](#7-limitations)
8. [References](#8-references)

---

## 1. Introduction and Environment

Scanning is the phase of a vulnerability assessment where information about a target is collected directly: which hosts respond, which ports are open, and which services and versions are running behind those ports. This lab covered that phase from three angles:

- **Lab A** used Nmap with several scan options against a local web server and an authorised external host.
- **Lab B** used the Metasploit Framework's TCP SYN port scanner against the same external host so that its results could be compared with Nmap.
- **Lab C** analysed files produced by captures and scans: two packet captures and a Nessus scan export.

| Item | Value |
|---|---|
| Operating system | Kali Linux |
| Tools | Nmap 7.99, Metasploit Framework v6.5.3-dev, Wireshark, `tshark`, `xxd`, Nessus Essentials, dCode |
| Local test service | Python `http.server` on TCP port `8000` |
| External target | `scanme.nmap.org` (`45.33.32.156`) |
| Lab files | `packet1.pcap`, `packet2.pcap`, `Network_Scan.nessus` |

---

## 2. Lab A – Nmap

### 2.1 Preparing Kali Linux

**Goal:** make sure the system's package information is current before starting.

```bash
sudo apt update
```

![apt update](images/labA-01-apt-update.png)

*Figure A1 – `sudo apt update` fetched 77.7 MB of package information and reported 1298 upgradable packages.*

**Explanation:** The update completed without errors, which confirmed that the machine had a working network connection and an up-to-date package index. Upgrading the packages was not required for this lab, so only the index was refreshed.

### 2.2 Setting up a local web server

**Goal:** run a service on my own machine that can be scanned safely.

```bash
mkdir lab
cd lab
mkdir http-server
cd http-server
pwd
```

![Creating the working directory](images/labA-02-mkdir.png)

*Figure A2 – Creating and entering the `lab/http-server` directory.*

![pwd output](images/labA-03-pwd.png)

*Figure A3 – `pwd` confirms the working directory is `/home/kali/lab/http-server`.*

**Explanation:** The `mkdir` commands returned "File exists" because the folders had been created in an earlier session. This had no effect on the lab, and `pwd` confirms that the correct directory was used.

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
ls
python3 -m http.server 8000
```

![Creating index.html](images/labA-04-index-html.png)

*Figure A4 – Creating a simple `index.html` page.*

![ls output](images/labA-05-ls.png)

*Figure A5 – `ls` confirms that `index.html` exists.*

![Starting the HTTP server](images/labA-06-http-server.png)

*Figure A6 – The server reports "Serving HTTP on 0.0.0.0 port 8000".*

**Explanation:** `python3 -m http.server 8000` serves the current folder over HTTP on port 8000. The address `0.0.0.0` means the server listens on all network interfaces of the machine, not only on the loopback address. This terminal was left running while the scans were performed from a second terminal. During scanning, the server log recorded several `404` and `501` responses and a `ConnectionResetError`. These were caused by Nmap's probes requesting pages that do not exist and closing connections abruptly, which shows that scanning leaves visible traces on the target.

### 2.3 Scanning port 8000 with different options

**Goal:** compare how the output changes when different Nmap options are used on the same port.

#### Basic port scan

```bash
nmap -p 8000 localhost
```

![nmap -p 8000](images/labA-07-nmap-basic.png)

*Figure A7 – `8000/tcp open http-alt`, completed in 0.08 seconds.*

**Explanation:** The port is reported as **open**, meaning a service is accepting TCP connections on it. The service name `http-alt` is taken from Nmap's list of well-known ports. It is an assumption based on the port number, not a confirmation of the actual software.

**Lecturer's question – What is the output?** Port 8000/tcp is open and labelled `http-alt`, which shows that the Python HTTP server is reachable on port 8000.

#### Service and version detection (`-sV`)

```bash
nmap -sV -p 8000 localhost
```

![nmap -sV](images/labA-08-nmap-sv.png)

*Figure A8 – `8000/tcp open http SimpleHTTPServer 0.6 (Python 3.14.7)`, completed in 6.48 seconds.*

**Explanation:** With `-sV`, Nmap sends probes to the open port and analyses the responses. This allowed it to identify the real software, **SimpleHTTPServer 0.6 running on Python 3.14.7**. The scan took 6.48 seconds compared with 0.08 seconds for the basic scan. The extra time is the cost of interacting with the service. In a real assessment, version information is valuable because it can be matched against known vulnerabilities.

#### Verbose scan (`-v`)

```bash
nmap -v -p 8000 localhost
```

![nmap -v](images/labA-09-nmap-v.png)

*Figure A9 – Verbose output showing "Initiating SYN Stealth Scan", "Discovered open port 8000/tcp on 127.0.0.1" and "Raw packets sent: 1 (44B) | Rcvd: 2 (88B)".*

**Explanation:** The result is the same (port 8000 open), but `-v` displays what Nmap is doing during the scan. It shows that the default scan type is a **SYN stealth scan**, and that only one packet was sent and two were received to determine the port state. Verbose mode is useful for understanding and troubleshooting a scan rather than for obtaining new results.

#### TCP connect scan (`-sT`)

```bash
nmap -sT -p 8000 localhost
```

![nmap -sT](images/labA-10-nmap-st.png)

*Figure A10 – `8000/tcp open http-alt`, completed in 0.03 seconds.*

**Explanation:** `-sT` completes the full TCP three-way handshake (SYN, SYN/ACK, ACK), the same way a normal application connects. The port state is the same, but because a complete connection is made, this technique is more likely to be logged by the target than a SYN scan.

#### Comparison of the four scans

| Command | Function | Result for port 8000 |
|---|---|---|
| `nmap -p 8000 localhost` | Basic port scan | Open, `http-alt` (service guessed from port number) |
| `nmap -sV -p 8000 localhost` | Service and version detection | Open, `SimpleHTTPServer 0.6 (Python 3.14.7)` |
| `nmap -v -p 8000 localhost` | Verbose output | Open, with details of the SYN scan process |
| `nmap -sT -p 8000 localhost` | TCP connect scan | Open, using a full TCP handshake |

**Question – Is there any difference between the outputs?** Yes. All four scans agree that port 8000 is open, but they differ in the amount of detail and the method used. The basic scan only gives the port state and an assumed service name. `-sV` identifies the actual software and version. `-v` explains the scanning process. `-sT` reaches the same result through a full TCP connection, which is easier for the target to detect.

### 2.4 Exploring Nmap's features

```bash
nmap --help
```

![nmap --help part 1](images/labA-11-nmap-help-1.png)

*Figure A11 – Target specification, host discovery, scan techniques, port specification, version detection and script scan options.*

![nmap --help part 2](images/labA-12-nmap-help-2.png)

*Figure A12 – OS detection, timing and performance, firewall/IDS evasion and output options.*

![nmap --help part 3](images/labA-13-nmap-help-3.png)

*Figure A13 – Miscellaneous options (including `-A`) and usage examples.*

**Explanation:** The help page groups Nmap's options by purpose. Examples relevant to this lab include `-sS` / `-sT` (scan techniques), `-sV` (version detection), `-O` (OS detection), `-A` (OS detection, version detection, scripts and traceroute combined), `-T<0-5>` (timing templates), `--max-retries` and `--host-timeout` (performance limits), and `-oN` / `-oX` / `-oA` (saving results for a report). Reviewing these options helped me choose suitable settings for the external scans in the next section.

### 2.5 Scanning an external target: scanme.nmap.org

**Goal:** scan an authorised external host using the first 100 ports and then ports 1–1000, and compare the results.

#### Ports 1–100

```bash
nmap -p 1-100 scanme.nmap.org
```

![Scanning ports 1-100](images/labA-14-scanme-1-100.png)

*Figure A14 – Ports 22 (ssh) and 80 (http) open, 64 closed, 34 filtered. Completed in 656.08 seconds with repeated "RTTVAR has grown" and "retransmission cap hit (10)" warnings.*

**Explanation:** Two services are exposed: **SSH on port 22** (remote administration) and **HTTP on port 80** (web server). The remaining ports fall into two categories:

- **Closed (64):** the host replied with a TCP reset, meaning it is reachable but nothing is listening on those ports.
- **Filtered (34):** no reply was received, which usually indicates that a firewall is dropping the packets, so Nmap cannot determine whether those ports are open.

The scan took almost 11 minutes. The warnings show that many probes were not answered in time, so Nmap repeatedly increased its timeout and resent packets before giving up. This is typical behaviour when a target filters a large number of ports.

#### Ports 1–1000

To avoid the same long delay, I adjusted the timing and retry options for the larger scan.

```bash
nmap -n -T4 --max-retries 1 --host-timeout 120s -p 1-1000 scanme.nmap.org
```

![Scanning ports 1-1000](images/labA-15-scanme-1-1000.png)

*Figure A15 – Ports 22 (ssh) and 80 (http) open, 245 closed, 753 filtered. Completed in 17.18 seconds.*

| Option | Purpose |
|---|---|
| `-n` | Skips DNS resolution |
| `-T4` | Uses a faster timing template |
| `--max-retries 1` | Limits each probe to one retransmission |
| `--host-timeout 120s` | Stops scanning the host after 120 seconds |
| `-p 1-1000` | Scans TCP ports 1 to 1000 |

**Explanation:** The same two ports were found open, along with 245 closed and 753 filtered ports. With the adjusted options, a range ten times larger finished in 17.18 seconds instead of 656.08 seconds. The trade-off is accuracy: limiting retries means that a slow or lossy response could cause an open port to be missed, so these settings are better suited to quick checks than to thorough assessments.

#### Comparison

| Criteria | Ports 1–100 | Ports 1–1000 |
|---|---|---|
| Ports scanned | 100 | 1,000 |
| Open ports | 2 (22, 80) | 2 (22, 80) |
| Closed ports | 64 | 245 |
| Filtered ports | 34 | 753 |
| Scan options | Default | `-n -T4 --max-retries 1 --host-timeout 120s` |
| Duration | 656.08 s | 17.18 s |

**Question – What is the difference between scanning the first 100 ports and ports 1–1000?** The main difference is coverage. The 1–1000 scan examined ten times more ports, so it reported far more closed and filtered ports. However, it did not reveal any additional open services: both scans found only SSH (22) and HTTP (80). The difference in duration was not caused by the port range itself but by the scan options. The adjusted timing and retry settings made the larger scan much faster than the default settings used for the smaller one.

### 2.6 Lab A conclusion

Port 8000 on the local machine was reported as open in every scan. The options only changed how much detail was obtained and how visible the scan was. On `scanme.nmap.org`, SSH and HTTP were the only exposed services in both port ranges, and the large number of filtered ports showed that the host is protected by packet filtering. This lab showed that the choice of scan type and timing options directly affects the detail, speed and visibility of the results.

---

## 3. Lab B – Metasploit Port Scanning

**Goal:** use Metasploit's TCP SYN port scanner on the same target used in Lab A (`45.33.32.156`, `scanme.nmap.org`) and compare the results with Nmap.

### 3.1 Starting Metasploit

```bash
sudo msfconsole
```

![msfconsole](images/labB-01-msfconsole.png)

*Figure B1 – Metasploit Framework v6.5.3-dev loaded (2,684 exploits, 1,352 auxiliary modules, 2,604 payloads).*

**Explanation:** Metasploit was started with `sudo` because the SYN scanner crafts raw packets, which requires administrator privileges.

### 3.2 Finding and selecting the SYN scanner

```
search portscan
use auxiliary/scanner/portscan/syn
```

![search portscan](images/labB-02-search-portscan.png)

*Figure B2 – Matching modules, including `portscan/ftpbounce`, `portscan/xmas`, `portscan/ack`, `portscan/tcp` and `portscan/syn` (TCP SYN Port Scanner).*

![use syn module](images/labB-03-use-syn.png)

*Figure B3 – Selecting `auxiliary/scanner/portscan/syn`.*

**Explanation:** The search lists several port scanning techniques. The SYN scanner was selected as required by the lab. It sends a SYN packet to each port and treats a SYN/ACK reply as an open port, without completing the TCP handshake.

### 3.3 Configuring the module

```
set RHOSTS 45.33.32.156
set PORTS 1-1000
set THREADS 20
show options
```

![set RHOSTS](images/labB-04-set-rhosts.png)

*Figure B4 – `RHOSTS => 45.33.32.156`.*

![set PORTS](images/labB-05-set-ports-1000.png)

*Figure B5 – `PORTS => 1-1000`.*

![set THREADS](images/labB-06-set-threads.png)

*Figure B6 – `THREADS => 20`.*

![show options](images/labB-07-show-options-1000.png)

*Figure B7 – `show options` confirms the configuration. The default `TIMEOUT` is 500 ms.*

| Option | Value | Meaning |
|---|---|---|
| `RHOSTS` | `45.33.32.156` | Target host (`scanme.nmap.org`, the same target as Lab A) |
| `PORTS` | `1-1000` | Ports to scan |
| `THREADS` | `20` | Number of concurrent scanning threads, as required by the lecturer |

**Explanation:** Using the same target and port range as Lab A allows a direct comparison between the two tools. Checking `show options` before running the module confirms that the settings were applied correctly.

### 3.4 Scan 1: ports 1–1000

```
run
```

![run 1-1000](images/labB-08-run-1000.png)

*Figure B8 – `[+] TCP OPEN 45.33.32.156:80`, followed by "Scanned 1 of 1 hosts (100% complete)".*

**Explanation:** Metasploit reported **port 80 (HTTP)** as open. A `pcaprub` warning appeared above the result. It is a Ruby library warning and did not stop the module from completing or reporting the open port. Port 22 was not reported, even though Nmap found it open.

### 3.5 Scan 2: ports 1–100

```
set PORTS 1-100
show options
run
```

![set PORTS 1-100](images/labB-09-set-ports-100.png)

*Figure B9 – `PORTS => 1-100`.*

![show options 1-100](images/labB-10-show-options-100.png)

*Figure B10 – Updated options: `PORTS 1-100`, `RHOSTS 45.33.32.156`, `THREADS 20`.*

![run 1-100](images/labB-11-run-100.png)

*Figure B11 – "Scanned 1 of 1 hosts (100% complete)" with no open ports reported.*

**Explanation:** The module completed successfully but did not report any open ports, even though ports 22 and 80 are both within this range. An empty result only means the module received no positive reply during this run; it does not prove that the ports were closed.

### 3.6 Is the result the same as Nmap?

| Port | Nmap (ports 1–100) | Metasploit (ports 1–100) | Nmap (ports 1–1000) | Metasploit (ports 1–1000) |
|---|---|---|---|---|
| 22 – SSH | Open | Not reported | Open | Not reported |
| 80 – HTTP | Open | Not reported | Open | **Open** |

**Answer:** The results are **not completely the same**. Nmap consistently reported ports 22 and 80 as open, while Metasploit reported only port 80 in the 1–1000 scan and nothing in the 1–100 scan. Possible reasons include:

- **Timeout:** the Metasploit module waits only 500 ms for replies by default (Figure B7). In Lab A, Nmap's warnings showed that `scanme.nmap.org` often responded slowly, so delayed SYN/ACK replies may have been missed.
- **Retransmission:** Nmap resends probes that receive no answer, whereas the Metasploit module does not appear to retry, so a single lost packet results in a missed port.
- **Network conditions:** the target filters many ports and is shared by many users, so responses can vary between runs.

These explanations were not tested further, so they are likely causes rather than confirmed ones. The main lesson is that a scan result, especially an empty one, should be verified with a second tool before it is trusted.

---

## 4. Lab C – File Analysis and Vulnerability Assessment

For Lab C, I analysed the provided packet captures with Wireshark and `tshark`, and imported the provided Nessus scan into Nessus Essentials.

### Question 1 – packet1.pcap

**Task:** analyse `packet1.pcap` and find the hidden flag.

**Explanation:** `packet1.pcap` contains **41 packets**, almost all of which are ICMP Echo Request and Echo Reply packets (ping) between `172.24.20.31` and `171.64.20.62`. Because ping traffic is normally ignored, any hidden information would have to be inside the ICMP payload. While examining the packets, **packet 37** stood out because its data differed from the standard ping payload in the other packets. I extracted its payload and converted it from hexadecimal to text.

```bash
tshark -r packet1.pcap -Y "frame.number == 37" -T fields -e data.data | xxd -r -p
```

![Extracting packet 37](images/labC-01-packet1-packet37.png)

*Figure C1 – The payload of packet 37 converts to the string `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.*

**Explanation:** `tshark` prints the raw payload of packet 37 as hexadecimal, and `xxd -r -p` converts it back into readable characters. The result contains only letters and digits, which is typical of **Base64** encoding. Decoding it reveals the flag.

```bash
echo "U1VDVEYyMDIze2FpX2lzX2Nvb2x9" | base64 -d
```

> ### Flag 1: `SUCTF2023{ai_is_cool}`

**Interpretation:** The flag was hidden in the payload of a single ICMP packet. This is an example of a **covert channel**: data is concealed inside traffic that normally appears harmless and is rarely inspected. Base64 does not protect the data; it only changes its appearance, so anyone who extracts the payload can read it.

### Question 2 – packet2.pcap

**Task:** analyse `packet2.pcap` and find the hidden flag.

```bash
tshark -r packet2.pcap -q -z io,phs
tshark -r packet2.pcap
```

![Protocol hierarchy of packet2.pcap](images/labC-02-packet2-hierarchy.png)

*Figure C2 – Protocol hierarchy: 794 frames in total, including 668 ICMP frames and 126 TCP frames, of which 24 are FTP and 1 is FTP data.*

![Packet list of packet2.pcap](images/labC-03-packet2-list.png)

*Figure C3 – The first packets: ICMP pings, followed by a TCP connection from port 59752 to port 4444 at packet 15.*

**Explanation:** The protocol hierarchy shows that, unlike `packet1.pcap`, this capture also contains TCP and FTP traffic. The FTP data frame is the most interesting item, because it represents a file being transferred. I followed each TCP stream to read the conversations.

```bash
tshark -r packet2.pcap -q -z follow,tcp,ascii,0
```

![TCP stream 0](images/labC-04-packet2-stream0.png)

*Figure C4 – TCP stream 0 between `172.24.20.31:59752` and `171.64.20.62:4444`: "Hello", "How are you?", "Are you a robot?".*

**Explanation:** Stream 0 is a short text conversation on port 4444. It does not contain the flag, but the question "Are you a robot?" hints at the AI theme seen in Flag 1.

```bash
tshark -r packet2.pcap -q -z follow,tcp,ascii,1
```

![FTP stream part 1](images/labC-05-ftp-stream-1.png)

*Figure C5 – TCP stream 1 (port 21): `USER anonymous`, `230 Login OK`, `SIZE global_thermonuclear_war.gamerules.txt` and the reply `213 29`.*

![FTP stream part 2](images/labC-06-ftp-stream-2.png)

*Figure C6 – The rest of the FTP session: `PASV`, `227 Entering Passive Mode (171,64,20,62,147,65)`, `RETR global_thermonuclear_war.gamerules.txt`, `226 Transfer complete` and `221 Logout`.*

**Explanation:** Stream 1 is an FTP control session. The client logged in as **anonymous**, which requires no real password, and requested the file `global_thermonuclear_war.gamerules.txt`. The server reported the file size as **29 bytes**. The `227` reply tells the client where to connect for the data transfer: the last two numbers give the port, calculated as 147 × 256 + 65 = **37697**. The file content is therefore carried in a separate TCP stream on port 37697.

![TCP stream 2 in Wireshark](images/labC-07-tcp-stream2-url.png)

*Figure C7 – Wireshark filtered on `tcp.stream eq 2`. Follow TCP Stream shows the transferred file content: `https://tinyurl.com/yr5zprz4`.*

**Explanation:** The FTP data stream contains only one line, the URL `https://tinyurl.com/yr5zprz4`, which is exactly 29 characters long and matches the file size reported by the server. The transferred "file" was therefore just a link. I opened the link in a web browser.

![Club Tux document](images/labC-08-club-tux.png)

*Figure C8 – The link opens a Google Docs document titled "Club Tux" containing a sequence of square, cross and circle symbols.*

**Explanation:** The symbols are built from tic-tac-toe grid segments, with some containing an X or an O. This matches the **Tic-Tac-Toe cipher**, a symbol substitution cipher in which each letter is represented by a part of a noughts-and-crosses grid. I entered the symbols into the dCode Tic-Tac-Toe decoder in the same order.

![dCode decoding](images/labC-09-dcode-decode.png)

*Figure C9 – dCode's Tic-Tac-Toe Cipher decoder returns `EXMACHINAAVA`.*

**Explanation:** The decoder outputs the letters without spaces. Separating them into words gives **EX MACHINA AVA**, which refers to the film *Ex Machina* and its AI character Ava. This fits the AI theme of Flag 1 and the "Are you a robot?" message in stream 0.

> ### Flag 2: `SUCTF2023{EX MACHINA AVA}`

**Interpretation:** The flag was not stored directly in the capture. The FTP transfer delivered a link, and the link led to a document containing an encoded message. From a security perspective, the capture also highlights two weaknesses: **anonymous FTP** allows anyone to log in without credentials, and **FTP is unencrypted**, so the commands, file name and file content were all readable in plain text.

### Question 5 – Nessus and Ghostcat

**Task:** import `Network_Scan.nessus` into Nessus Essentials and analyse the critical/high vulnerability known as Ghostcat.

I imported the file into Nessus Essentials. The imported scan is named **My Basic Network Scan** and contains one host, `192.168.232.139`.

![Nessus overview](images/labC-10-nessus-overview.png)

*Figure C10 – The imported scan: one host (`192.168.232.139`) with 72 vulnerabilities. Status "Imported", severity base CVSS v3.0.*

| Severity | Number of findings |
|---|---|
| Critical | 9 |
| High | 7 |
| Medium | 30 |
| Low | 6 |
| Informational | 131 |

**Explanation:** The host has a significant number of critical and high findings. The Ghostcat vulnerability is grouped under the Apache Tomcat entry in the Vulnerabilities tab.

![Apache Tomcat findings](images/labC-11-nessus-tomcat.png)

*Figure C11 – The "Apache Tomcat (Multiple Issues)" group contains three findings: Apache Tomcat AJP Connector Request Injection (**Critical**, CVSS 9.8, VPR 9.6, EPSS 0.9927), Apache Tomcat Default Files (Medium, 5.3) and Apache Tomcat Detection (Info).*

**Explanation:** The critical finding in this group is **Plugin 134862 – Apache Tomcat AJP Connector Request Injection (Ghostcat)**. According to the Nessus description, it allows a remote, unauthenticated attacker to read files from a vulnerable Tomcat server and, if the application allows file uploads, to upload a malicious JSP file and potentially execute code on the server.

![Ghostcat vulnerability information](images/labC-12-ghostcat-vuln-info.png)

*Figure C12 – Vulnerability Information: Exploit Available: true, Exploit Ease: Exploits are available, Patch Pub Date and Vulnerability Pub Date: March 1, 2020, Exploited by Nessus: true.*

![Ghostcat CVE references](images/labC-13-ghostcat-cve.png)

*Figure C13 – Reference Information: CVE-2020-1938 and CVE-2020-1745.*

**Answers**

| Item | Answer | Evidence |
|---|---|---|
| Plugin | **134862** – Apache Tomcat AJP Connector Request Injection (Ghostcat) | Figure C11 |
| Affected port | **8009** | Nessus plugin output |
| Protocol / service | **TCP**, service **AJP13** (Apache JServ Protocol) | Nessus plugin output |
| Severity | **Critical** | Figure C11 |
| CVSS score | **9.8 (CVSS v3.0)**; **7.5 (CVSS v2.0)** | Figure C11, Nessus plugin output |
| Related exploit | **Yes** – Exploit Available: true, Exploited by Nessus: true | Figure C12 |
| CVE | **CVE-2020-1938** (Ghostcat), also **CVE-2020-1745** | Figure C13 |

**Interpretation:**

- **What it is:** Tomcat's AJP connector on port 8009 is designed to communicate with a trusted front-end web server and accepts requests on that basis. Ghostcat abuses this trust, allowing an attacker to read files inside the web application, such as configuration files that may contain credentials.
- **Why the score is so high:** the vulnerability can be exploited remotely over the network, requires no authentication or user interaction, and has publicly available exploits.
- **What "Exploit Available" means:** a working exploit exists and Nessus was able to confirm the weakness using its own check. It does not mean that the host has actually been attacked.

**Recommended solutions:**

1. Upgrade Apache Tomcat to a patched and supported version.
2. Disable the AJP connector if it is not required.
3. Restrict access to port 8009 using firewall rules so that only trusted hosts can reach it.
4. If AJP is required, configure authentication (a shared secret) and access restrictions.
5. Run another vulnerability scan after applying the fixes to confirm the issue is resolved.

---

## 5. Summary of Findings

| Part | Main finding |
|---|---|
| Lab A – local server | Port 8000 was open in every scan. `-sV` identified `SimpleHTTPServer 0.6 (Python 3.14.7)`, `-v` showed a SYN stealth scan, and `-sT` confirmed the port with a full handshake |
| Lab A – scanme.nmap.org | Ports 22 (SSH) and 80 (HTTP) were open in both the 1–100 and 1–1000 scans. Most other ports were closed or filtered |
| Lab B | Metasploit's SYN scanner reported port 80 only (ports 1–1000) and no ports (ports 1–100), so its results did not fully match Nmap |
| Lab C Q1 | `SUCTF2023{ai_is_cool}`, hidden as Base64 in the payload of ICMP packet 37 |
| Lab C Q2 | `SUCTF2023{EX MACHINA AVA}`, reached through an anonymous FTP transfer containing a link to a Tic-Tac-Toe cipher |
| Lab C Q5 | Ghostcat (Plugin 134862): port 8009/TCP (AJP13), Critical, CVSS v3.0 9.8, CVE-2020-1938, exploit available |

---

## 6. General Conclusion

This lab covered the scanning phase of a vulnerability assessment using three different approaches, and several lessons appeared throughout.

First, **the scan options determine the quality of the results.** A basic Nmap scan only confirmed that port 8000 was open and guessed the service from the port number, while `-sV` identified the exact software and version. On `scanme.nmap.org`, adjusting the timing and retry options reduced a scan from almost 11 minutes to 17 seconds, but at the cost of possibly missing slow responses.

Second, **one tool should not be relied on alone.** Nmap consistently found ports 22 and 80 open on `scanme.nmap.org`, while Metasploit's SYN scanner missed port 22 in one scan and reported nothing in another. Without comparing the two tools, an incomplete result could easily have been accepted as correct.

Third, **important information is often hidden in ordinary-looking traffic.** The first flag was hidden inside one ping packet, and the second was reached through an anonymous FTP transfer that contained only a link. Both were found by looking for what was different from normal traffic.

Finally, the Nessus analysis showed how a single exposed and outdated service, Tomcat's AJP connector, can create a critical risk. The fix follows the same principles seen throughout the lab: patch software, disable services that are not needed, and restrict access to those that remain.

---

## 7. Limitations

- **External scanning was limited** to `scanme.nmap.org`, which is authorised for practice. Its results describe the host only at the time of scanning, as public test hosts can change.
- **Adjusted Nmap options** (`-T4`, `--max-retries 1`, `--host-timeout 120s`) were used for the 1–1000 scan. These settings speed up scanning but may cause open ports to be missed on slow or filtered networks.
- **The Metasploit differences were not fully investigated.** The suggested causes (short timeout, no retransmission, network conditions) are likely explanations, not confirmed ones. The module's `TIMEOUT` value was not increased to test this.
- **Lab C was performed offline** on provided files. The Nessus results were imported, not produced by my own scan, and the Ghostcat exploit was not executed.
- **Flag 2 relied on external resources** (a Google Docs link and the dCode online decoder). The spaces in "EX MACHINA AVA" were added manually, because the decoder returns the letters without spaces.

---

## 8. References

1. Vulnerability Analysis – Week 7: Scanning Lecture Slides.
2. Nmap Project. *Nmap Reference Guide.* https://nmap.org/book/man.html
3. Nmap Project. *scanme.nmap.org* (authorised test host). https://scanme.nmap.org/
4. Rapid7. *Metasploit Framework Documentation.* https://docs.metasploit.com/
5. Wireshark Foundation. *Wireshark Documentation.* https://www.wireshark.org/docs/
6. dCode. *Tic-Tac-Toe Cipher.* https://www.dcode.fr/tic-tac-toe-cipher
7. Tenable. *Nessus Plugin 134862: Apache Tomcat AJP Connector Request Injection (Ghostcat).* https://www.tenable.com/plugins/nessus/134862
8. NIST NVD. *CVE-2020-1938.* https://nvd.nist.gov/vuln/detail/CVE-2020-1938
