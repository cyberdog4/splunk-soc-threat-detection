# 🔍 Splunk Alert Triage & Investigation Lab

> **Blue Team SOC Analyst Project** | Threat Detection · Alert Triage · Log Analysis  
> Part of the [raphsec](https://github.com/raphsec) Blue Team Lab Roadmap

-----

## 📌 Project Overview

This project simulates a **Tier 1 SOC Analyst** workflow using Splunk Enterprise. A custom security log dataset was ingested into Splunk and analysed using SPL (Search Processing Language) queries to identify, triage, and escalate threats — mirroring real-world Security Operations Center procedures.

The goal was to practise:

- Ingesting and parsing security log data in Splunk
- Writing SPL queries to surface suspicious activity
- Triaging alerts by severity (LOW → MEDIUM → HIGH → CRITICAL)
- Identifying true positives vs false positives
- Documenting findings and escalation decisions

-----

## 🛠️ Tools & Environment

|Tool                            |Purpose                                     |
|--------------------------------|--------------------------------------------|
|Splunk Enterprise (Free Trial)  |SIEM platform for log ingestion and analysis|
|SPL (Search Processing Language)|Query language for threat hunting           |
|CSV Security Log Dataset        |Custom security event log (59 events)       |
|macOS                           |Host machine                                |

-----

## 📁 Repository Structure

```
splunk-alert-triage-lab/
│
├── security_logs.csv       # Security event log dataset (59 events)
├── README.md               # Project documentation
└── screenshots/            # Evidence of Splunk queries and findings
```

-----

## 📊 Dataset Overview

The `security_logs.csv` file contains **59 simulated security events** covering a range of network activity across a 24-hour period. Events include:

|Field             |Description                              |
|------------------|-----------------------------------------|
|`timestamp`       |Date and time of the event               |
|`source_ip`       |IP address of the originating host       |
|`destination_ip`  |Target IP address                        |
|`destination_port`|Target port number                       |
|`protocol`        |Network protocol (TCP/UDP)               |
|`action`          |Firewall action (ALLOW/BLOCK)            |
|`event_type`      |Type of security event                   |
|`severity`        |Alert severity (LOW/MEDIUM/HIGH/CRITICAL)|
|`username`        |Associated user account                  |
|`description`     |Human-readable event description         |

-----

## 🔎 SPL Queries Used

### 1. Load All Events

```spl
source="security logs.csv" host="MacBookPro" sourcetype="csv"
```

**Result:** 59 total events ingested and parsed successfully.

-----

### 2. Filter CRITICAL Severity Alerts

```spl
source="security logs.csv" severity=CRITICAL
```

**Result:** 6 CRITICAL events identified — all related to suspicious outbound connections and data exfiltration attempts from internal host `10.0.0.44`.

-----

### 3. Detect SSH Brute Force Activity

```spl
source="security logs.csv" event_type=SSH_FAIL
```

**Result:** Multiple SSH_FAIL events detected from two source IPs — indicating brute force attempts against internal SSH services.

-----

### 4. Threat Correlation by Event Type, Source IP & Severity

```spl
source="security logs.csv" severity=HIGH OR severity=CRITICAL 
| stats count by event_type, source_ip, severity
```

**Result:** 27 HIGH/CRITICAL events correlated into 4 distinct threat patterns:

|event_type |source_ip     |severity|count|
|-----------|--------------|--------|-----|
|OUTBOUND   |10.0.0.44     |CRITICAL|6    |
|RDP_ATTEMPT|185.220.101.45|HIGH    |7    |
|SSH_FAIL   |185.220.101.99|HIGH    |3    |
|SSH_FAIL   |192.168.1.50  |HIGH    |11   |

-----

## 🚨 Findings & Triage Decisions

### 🔴 CRITICAL — Possible C2 Communication & Data Exfiltration

- **Source IP:** `10.0.0.44` (internal host)
- **Destination:** `198.51.100.200` on **port 4444** and `185.220.101.200` on port 443
- **Events:** 6 CRITICAL outbound connections with large bytes transferred (50KB–300KB+)
- **Assessment:** Port 4444 is commonly associated with Metasploit reverse shells and C2 frameworks. Combined with large data uploads to suspicious external IPs, this strongly indicates a **compromised internal host**.
- **Action:** 🚨 **Escalate immediately** — isolate host `10.0.0.44`, notify Tier 2 analyst, initiate incident response playbook.

-----

### 🟠 HIGH — RDP Brute Force from External IP

- **Source IP:** `185.220.101.45` (known Tor exit node range)
- **Target:** Internal host `10.0.0.5` on **port 3389**
- **Events:** 7 blocked RDP attempts in rapid succession
- **Assessment:** Classic RDP brute force pattern from an external threat actor. Firewall correctly blocked all attempts.
- **Action:** ⚠️ **Block source IP** at perimeter firewall. Monitor for attempts from other IPs in the same subnet. Flag for threat intelligence feed.

-----

### 🟠 HIGH — SSH Brute Force (Internal & External)

- **Source IPs:** `192.168.1.50` (11 attempts) and `185.220.101.99` (3 attempts)
- **Target:** Internal SSH services
- **Events:** 14 total SSH_FAIL events
- **Assessment:** `192.168.1.50` is an internal IP — possible insider threat or compromised internal machine. `185.220.101.99` is an external IP in a known Tor exit node range.
- **Action:** ⚠️ **Investigate `192.168.1.50`** — check if it is a legitimate internal host and why it is generating SSH failures. Block `185.220.101.99` at perimeter. Consider implementing SSH rate limiting and fail2ban.

-----

### 🟢 LOW/MEDIUM — Baseline Normal Traffic (False Positives)

- DNS queries to `8.8.8.8` — normal
- HTTPS traffic on port 443 — normal
- MySQL database access from known users — normal
- SMB file share access from admin accounts — expected behaviour
- **Action:** ✅ **Close as false positives** — no action required.

-----

## 📸 Screenshots

### All 59 Events Loaded in Splunk

![Splunk Events](screenshots/splunk-all-events.png)

### CRITICAL Alerts Isolated

![Critical Alerts](screenshots/splunk-critical-alerts.png)

### SSH Brute Force Detection

![SSH Brute Force](screenshots/splunk-ssh-fail.png)

### Threat Correlation Table

![Stats Table](screenshots/splunk-stats-table.png)

-----

## 🧠 Key Takeaways

- **Alert triage** is about prioritising signal over noise — 27 out of 59 events were HIGH/CRITICAL, the rest were normal baseline traffic
- **Port 4444** is a major red flag — always investigate unusual outbound ports combined with high data transfer volumes
- **Internal IPs generating SSH failures** are just as concerning as external brute force — insider threats are real
- **SPL `stats` command** is powerful for correlating threats across multiple fields simultaneously
- **Context matters** — the same event type (SSH_FAIL) can be a false positive from a misconfigured script or a genuine brute force attack

-----

## 🗺️ Part of Blue Team Roadmap

This is **Project 3** in my structured 10-project Blue Team lab roadmap. All projects are documented publicly on GitHub under [@raphsec](https://github.com/raphsec).

|#   |Project                                          |Status       |
|----|-------------------------------------------------|-------------|
|1   |Home Cybersecurity Lab (Ubuntu + VirtualBox)     |✅ Complete   |
|2   |Docker Vulnerability Container (ThousandEyes CVE)|✅ Complete   |
|3   |Splunk Alert Triage & Investigation Lab          |✅ Complete   |
|4   |Security Onion SIEM Home Lab                     |🔄 In Progress|
|5-10|ELK Stack, Kali, Metasploit, Python Scripting…   |📅 Upcoming   |

-----

## 👤 Author

**Raphael** — Aspiring Blue Team SOC Analyst  
🔗 [GitHub](https://github.com/raphsec) · [LinkedIn](https://www.linkedin.com/in/raphsec) · [Portfolio](https://raphsec.github.io)