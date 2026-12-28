
# SOC Threat Detection & Incident Investigation

`Splunk Enterprise` `SIEM` `SPL` `Incident Response` `Blue Team`

## Overview

A cybersecurity portfolio case study focused on Tier 1 SOC
operations, security event correlation, threat detection,
alert prioritization and incident response.

This project extends an existing simulated SOC lab with
security analysis, investigation recommendations and
MITRE ATT&CK mapping.

## Technical Stack

| Technology | Application |
|---|---|
| Splunk Enterprise | Security monitoring and SIEM |
| SPL | Log analysis and event correlation |
| CSV | Simulated security event dataset |
| MITRE ATT&CK | Threat classification |
| Incident Response | Triage and escalation |

## Investigation Workflow

1. Security event ingestion
2. Log filtering and correlation
3. Suspicious activity identification
4. Alert severity classification
5. Incident investigation
6. Containment and remediation recommendations

## Dataset

The original lab contains 59 simulated security events,
including authentication failures, firewall activity,
outbound connections and network traffic.

## Detection Summary

The following results are drawn from the original
lab's documented investigation.

| Detection | Events | Severity |
|---|---:|---|
| Suspicious outbound connections | 6 | Critical |
| RDP connection attempts | 7 | High |
| Internal SSH failures | 11 | High |
| External SSH failures | 3 | High |

27 of the 59 events were classified as high or critical.

## SPL Detection Queries

### Critical Event Detection

```spl
source="security logs.csv" severity=CRITICAL
```

### Failed SSH Authentication

```spl
source="security logs.csv" event_type=SSH_FAIL
```

### Security Event Correlation

```spl
source="security logs.csv" (severity=HIGH OR severity=CRITICAL)
| stats count by event_type, source_ip, severity
| sort -count
```

## Incident Analysis

### INC-001 — Suspicious Outbound Activity

- Severity: Critical
- Source: 10.0.0.44
- Events: 6
- Potential threat: Command and control or data exfiltration

Recommended response:

- Escalate for further investigation.
- Review endpoint processes and network connections.
- Validate transferred data and destination reputation.
- Consider host isolation if compromise is substantiated.

### INC-002 — Suspected RDP Brute Force

- Severity: High
- Events: 7
- Target service: RDP (TCP 3389)

Recommended response:

- Verify firewall enforcement.
- Review authentication logs for successful logins.
- Assess external RDP exposure.
- Enforce MFA and access restrictions.

### INC-003 — Suspicious SSH Authentication Activity

- Severity: High
- Events: 14
- Potential threat: Password guessing or compromised host

Recommended response:

- Investigate affected accounts and source systems.
- Correlate failed and successful authentication events.
- Review SSH access controls.
- Implement authentication rate limiting.

## MITRE ATT&CK Mapping

| Observed Activity | Potential Technique |
|---|---|
| Repeated authentication failures | T1110 - Brute Force |
| Suspicious RDP activity | T1110 - Brute Force |
| Suspected C2 data transfer | T1041 - Exfiltration Over C2 Channel |

These mappings represent investigation hypotheses,
not confirmed attacker behaviour.

## Security Recommendations

- Implement multi-factor authentication.
- Restrict unnecessary SSH and RDP exposure.
- Monitor abnormal outbound network traffic.
- Strengthen endpoint monitoring.
- Establish documented incident escalation procedures.
- Correlate alerts across multiple security data sources.


## Repository Structure

```text
splunk-soc-threat-detection/
├── README.md
├── detection-queries.spl
├── security logs.csv
└── Reference investigation screenshots (.png)
```


## Project Status

- [x] Reference lab selected
- [x] Case study documentation
- [ ] Independent SPL query validation
- [ ] Independent dashboard implementation
- [ ] Additional detection scenarios

## Attribution

Based on the Splunk Alert Triage & Investigation Lab
by raphsec.

Original repository:
https://github.com/raphsec/splunk-alert-triage-lab

Original dataset, screenshots and lab execution belong
to the upstream project. This portfolio adaptation
focuses on analytical review, threat classification
and incident response recommendations.

## Portfolio Maintainer

Manish Kumar T

Cybersecurity | Security Operations | Vulnerability Assessment

GitHub: https://github.com/cyberdog4
