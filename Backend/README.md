# 🚀 30-Day NOC Engineer Job-Readiness Roadmap (Cloud & DevOps Track)

A structured, hands-on **30-day intensive study plan** (2.5–3 hours/day | ~80 total hours) designed to build job-ready **Level 1 (L1) Network Operations Center (NOC) Engineer** skills while establishing a strong networking and Linux foundation for **Cloud and DevOps**.

---

## 🎯 Objectives
- Master core networking protocols, IPv4 subnetting, DNS, NAT, and routing fundamentals without getting bogged down in vendor-specific hardware memorization.
- Build fluency in Linux CLI administration, log analysis, and network diagnostic utilities.
- Deploy a live **Server & Service Monitoring Lab** (Zabbix or Prometheus + Grafana) for hands-on incident response practice.
- Document troubleshooting workflows and commands in this repository as a public proof-of-work portfolio.

---

## 🛠️ Lab Environment & Tools Setup
Before Day 1, set up the following free tools:
- [ ] **Linux Environment:** Ubuntu Server VM (VirtualBox/VMware), WSL2, or AWS Free Tier EC2 (`t2.micro`/`t3.micro`).
- [ ] **Network Simulator:** [Cisco Packet Tracer](https://netacad.com) (free via Cisco Networking Academy).
- [ ] **Packet Analyzer:** [Wireshark](https://wireshark.org) & CLI `tcpdump`.
- [ ] **Monitoring Stack:** Zabbix Server/Agent *or* Prometheus + Node Exporter + Grafana.

---

## 📅 30-Day Execution Schedule

### Week 1: Core Networking & Subnetting (~20 Hours)
*Focus: How packets move across layers, IP addressing, and network segmentation.*

- [ ] **Day 1:** OSI vs. TCP/IP Models, Encapsulation, MAC vs. IP Addressing, ARP.
- [ ] **Day 2:** TCP vs. UDP, 3-Way Handshake, Common Ports (`22`, `53`, `80`, `443`, `3389`, `161/162`).
- [ ] **Day 3:** IPv4 Addressing & CIDR Notation (Network ID, Broadcast ID, Host Ranges).
- [ ] **Day 4:** Subnetting Speed Drills (VLSM & calculating subnets in under 60 seconds).
- [ ] **Day 5:** Switching Basics, VLANs, 802.1Q Trunking, and Default Gateways.
- [ ] **Day 6:** Routing Fundamentals (Static Routing, Routing Tables, OSPF concepts) & NAT/PAT.
- [ ] **Day 7:** DHCP (DORA process) & DNS Resolution (`A`, `AAAA`, `CNAME`, `MX`, `NS` records) + **Lab 1: Build a 2-VLAN network with DHCP & NAT in Packet Tracer**.

---

### Week 2: Linux Administration & CLI Diagnostics (~20 Hours)
*Focus: Navigating production servers, inspecting logs, and isolating network faults via terminal.*

- [ ] **Day 8:** Linux Filesystem Hierarchy, Navigation, File Permissions (`chmod`, `chown`), and Users/Groups.
- [ ] **Day 9:** Process & Service Management (`ps`, `top`/`htop`, `kill`, `systemctl status/start/restart`).
- [ ] **Day 10:** Storage, Memory & Disk Checks (`df -h`, `du -sh`, `free -m`, `uptime`, `lsof`).
- [ ] **Day 11:** Log Inspection & Text Filtering (`grep`, `awk`, `sed`, `tail -f`, `journalctl`, `/var/log/syslog`).
- [ ] **Day 12:** Connectivity & Path Diagnostics (`ping`, `traceroute`, `mtr`, `ss -tulnp`, `netstat`).
- [ ] **Day 13:** DNS & HTTP/Port Testing (`dig`, `nslookup`, `curl -Iv`, `nc -zv`, `openssl s_client`).
- [ ] **Day 14:** Packet Capturing & Analysis (`tcpdump -i eth0` and inspecting TCP handshakes/DNS queries in Wireshark).

---

### Week 3: Monitoring, Alerting & Incident Workflows (~20 Hours)
*Focus: Proactive infrastructure monitoring, SLAs, and incident management.*

- [ ] **Day 15:** Install & configure **Zabbix** (or **Prometheus + Grafana**) on your Ubuntu VM.
- [ ] **Day 16:** Add a target Linux host/agent to monitor CPU, RAM, Disk I/O, and Network Interface traffic.
- [ ] **Day 17:** Configure HTTP/HTTPS & TCP Port uptime checks for a sample web application.
- [ ] **Day 18:** Build custom Alert Thresholds & Triggers (e.g., High CPU > 85%, Service Down, Disk > 90%).
- [ ] **Day 19:** Simulate Outages (stop Nginx/Apache, block ports with `ufw`/`iptables`, fill disk space) and verify alerts fire & resolve.
- [ ] **Day 20:** ITIL & NOC Operations Basics: Incident vs. Problem vs. Change Management, SLAs/SLOs, and Severity Levels (`P1`–`P4`).
- [ ] **Day 21:** Write standardized **Ticket Escalation Templates** (Issue Summary, Impact, Diagnostics Run, Next Action).

---

### Week 4: Troubleshooting Scenarios & Interview Prep (~25 Hours)
*Focus: Systematic Layer 1–7 root cause analysis, resume optimization, and mock interviews.*

- [ ] **Day 22:** Scenario Lab 1 — *"Website/API is unreachable"* (Layer 1 to Layer 7 isolation walkthrough).
- [ ] **Day 23:** Scenario Lab 2 — *"High latency and intermittent packet loss"* (`mtr`, `tcpdump`, interface errors).
- [ ] **Day 24:** Scenario Lab 3 — *"DNS resolution failures & SSL certificate expiration errors"*.
- [ ] **Day 25:** Scenario Lab 4 — *"Server CPU/Memory spike causing application timeouts"*.
- [ ] **Day 26:** Write clean documentation & architecture diagrams for your **Monitoring Lab** and **Packet Tracer Lab** in this repo.
- [ ] **Day 27:** Update Resume & LinkedIn highlighting Networking, Linux Diagnostics, Monitoring Tools, and Incident Response.
- [ ] **Day 28:** Practice Top 25 L1 NOC & Infrastructure Support interview questions out loud.
- [ ] **Day 29:** Conduct a full 45-minute mock troubleshooting interview & review weak spots.
- [ ] **Day 30:** Submit targeted applications for **NOC Engineer / Network Support / Cloud Operations Associate** roles.

---

## 📁 Suggested Repository Structure
```text
├── labs/
│   ├── 01-packet-tracer-vlan-nat/      # .pkt file + topology screenshot
│   └── 02-linux-monitoring-stack/      # Config files, alert rules & dashboard screenshots
├── notes/
│   ├── networking-cheatsheet.md        # Subnetting table, ports, OSI layers
│   ├── linux-diagnostics.md            # Essential CLI commands & flags
│   └── troubleshooting-playbooks.md    # Step-by-step runbooks for common outages
└── README.md
```

---

## ⚡ Quick-Reference Diagnostic Commands

| Goal | Command |
| :--- | :--- |
| Check open listening ports & processes | `ss -tulnp` |
| Trace route & live packet loss | `mtr -rw <target-ip-or-domain>` |
| Query specific DNS record | `dig +short A <domain>` |
| Test if a remote TCP port is open | `nc -zv <host> <port>` |
| Inspect HTTP headers & response time | `curl -Iv https://<domain>` |
| Follow live system/service logs | `journalctl -u <service> -f` |
| Capture traffic on port 80/443 | `sudo tcpdump -i any port 80 or port 443 -nn` |
