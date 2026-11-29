## Overview

The threat detection engine analyzes packet records for patterns that may indicate suspicious network activity.

I chose a rule-based approach because I wanted to understand how suspicious behavior can be identified through packet characteristics, traffic patterns, and timing rather than relying on a black-box detection model.

The detection engine is implemented in `src/wiretrace/detection.py`.

## Detection Rules

Wiretrace currently implements five detection rules.

| Rule ID | Detection | Severity | Category |
| --- | --- | --- | --- |
| WT-001 | Potential Port Scan | Medium | Reconnaissance |
| WT-002 | Potential SYN Flood | Medium | Denial of Service |
| WT-003 | Potential ICMP Flood | Medium | Denial of Service |
| WT-004 | Unusual DNS Activity | Low | Network Anomaly |
| WT-005 | Unusual Traffic Spike | Low | Network Anomaly |

## Detection Workflow

```mermaid
flowchart TD
    A[Packet Records] --> B[Detection Engine]
    B --> C[Port Scan Detection]
    B --> D[SYN Flood Detection]
    B --> E[ICMP Flood Detection]
    B --> F[DNS Anomaly Detection]
    B --> G[Traffic Spike Detection]
    C --> H[Threat Findings]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Sort by Severity and Rule ID]
    I --> J[Threat Findings Dashboard]
```

Each rule evaluates the packet records independently. The `run_detection()` function collects the resulting findings and sorts them by severity and rule identifier.

## WT-001: Potential Port Scan

**Function:** `detect_port_scans()`

Port scanning is a form of network reconnaissance used to identify available services on a host.

The detector examines TCP SYN packets without the ACK flag and groups them by source and destination IP address.

A finding is generated when the number of distinct destination ports reaches the configured threshold within a sliding time window.

Default parameters:

- Threshold: 15 distinct destination ports
- Time window: 60 seconds
- Severity: Medium

Repeated attempts to the same destination port do not increase the distinct port count.

This rule identifies potential scanning behavior but cannot determine whether the activity is authorized or malicious.

## WT-002: Potential SYN Flood

**Function:** `detect_syn_floods()`

A SYN flood involves a large number of TCP connection initiation requests directed toward a service.

The detector groups TCP SYN packets without the ACK flag by destination IP address and destination port.

Default parameters:

- Threshold: 100 SYN packets
- Time window: 10 seconds
- Severity: Medium

Grouping by destination service allows the detector to identify concentrated activity originating from one or multiple source addresses.

The current implementation does not reconstruct TCP handshakes, so a high number of SYN packets alone does not confirm a denial-of-service attack.

## WT-003: Potential ICMP Flood

**Function:** `detect_icmp_floods()`

This rule identifies unusually concentrated ICMP or ICMPv6 traffic directed toward a destination host.

Default parameters:

- Threshold: 100 ICMP or ICMPv6 packets
- Time window: 10 seconds
- Severity: Medium

Packets are grouped by destination IP address and evaluated within a sliding time window.

The detector includes multiple ICMP message types rather than exclusively monitoring echo requests.

Legitimate network diagnostics may also generate findings.

## WT-004: Unusual DNS Activity

**Function:** `detect_dns_anomalies()`

DNS traffic is useful during security investigations because it can provide context about network activity and application behavior.

This detector examines DNS packets directed toward destination port 53 and groups them by source IP address.

Default parameters:

- Threshold: 50 DNS packets
- Time window: 10 seconds
- Severity: Low

The rule identifies unusually frequent DNS activity that may warrant further investigation.

It does not currently inspect domain reputation, detect DNS tunneling, or analyze encrypted DNS traffic.

## WT-005: Unusual Traffic Spike

**Function:** `detect_traffic_spikes()`

Unlike the previous rules, traffic spike detection uses a baseline calculated from the loaded capture.

Packets are grouped into time intervals, and the median packet count across occupied intervals is used as the baseline.

Default parameters:

- Aggregation interval: 1 second
- Baseline multiplier: 5
- Minimum spike volume: 50 packets
- Minimum occupied intervals: 5
- Severity: Low

The detection threshold is calculated as:

```python
threshold = max(min_packets, baseline * multiplier)
```

I used the median instead of the mean because unusually large traffic spikes can influence the average and make abnormal intervals harder to distinguish.

Only occupied intervals are used when calculating the baseline. This also avoids creating large numbers of empty intervals when a capture contains significant timestamp gaps.

The baseline describes activity within the loaded capture rather than historical network behavior.

## Sliding Window Approach

The first four detection rules use sliding time windows to evaluate activity within a specified duration.

Instead of counting all matching packets across an entire capture, the detector maintains a moving window of relevant packets.

This helps distinguish concentrated activity from similar traffic distributed over a longer period.

The current implementation reports the first qualifying window for each relevant host or service grouping.

## Severity Classification

Wiretrace supports five severity levels:

- Critical
- High
- Medium
- Low
- Info

The initial detection rules generate Medium and Low severity findings.

I kept the severity classifications conservative because packet-level patterns alone are not enough to confirm an attack or determine its full impact.

## Supporting Evidence

One of my main goals was to make detection findings explainable.

Each finding includes:

- Rule identifier and severity
- Description of the observed activity
- Relevant source and destination addresses
- Matched packet count
- First and last observed timestamps
- Supporting packet numbers
- Rule-specific details
- Recommended investigative action

Evidence references are limited to 100 packets per finding to keep the interface manageable.

The Packet Inspector can be used to examine individual packets associated with a finding.

## Example Investigation

The bundled `suspicious_traffic.pcap` sample contains synthetic TCP traffic directed toward multiple destination ports.

When analyzed, Wiretrace generates a WT-001 Potential Port Scan finding.

The finding includes the observed source and destination addresses, distinct port count, detection threshold, and supporting packet references.

This sample provides a reproducible way to explore the detection engine without using real network traffic.

## Testing

The detection engine has 48 dedicated automated tests covering:

- Positive detection cases
- Traffic below detection thresholds
- Sliding window boundaries
- Repeated destination ports
- Multiple source addresses
- Invalid detection parameters
- Traffic baseline calculations
- Evidence limits
- Severity ordering
- Bundled sample captures

The detection module achieved 99% combined statement and branch coverage during testing.

## Current Limitations

The detection engine is intentionally lightweight.

- Threshold-based rules may generate false positives.
- Legitimate high-volume traffic may trigger findings.
- TCP handshakes and sessions are not reconstructed.
- Traffic baselines are calculated from individual captures.
- Detection thresholds are configurable through function parameters, not the dashboard.
- No external threat intelligence or machine learning is used.

A finding should be treated as a starting point for investigation rather than confirmation of malicious activity.

Similarly, the absence of findings does not guarantee that a capture is safe.

## Related Documentation

- [[Packet Parsing Engine]]
- [[Network Analysis Engine]]
- [[User Guide]]
- [[Testing and CI]]
- [[Security and Privacy]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)