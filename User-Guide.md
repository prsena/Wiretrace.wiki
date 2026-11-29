## Overview

Wiretrace provides four investigation modules that work with the same loaded network capture. This guide walks through each module and demonstrates how they can be used together during a network security investigation.

## Loading a Capture

The Capture Management section is available across all four modules.

To begin an investigation:

1. Upload a PCAP or PCAPNG file, or select a bundled sample.
2. Click Analyze capture or Load sample.
3. Review the active capture information.
4. Navigate between the investigation modules using the top navigation bar.

The active capture remains available when switching between modules.

## 1. Overview

![Overview](https://raw.githubusercontent.com/prsena/Wiretrace/main/docs/screenshots/overview.png)

The Overview module provides a summary of the loaded capture.

It displays:

- Total packets, traffic volume, unique hosts, and capture duration.
- Network activity over time.
- Protocol distribution.
- Top talkers ranked by traffic volume.
- Destination port activity.
- A summary of security findings.

I designed this module as the starting point for an investigation. It helps identify interesting traffic patterns before examining individual hosts or packets.

## 2. Network Explorer

![Network Explorer](https://raw.githubusercontent.com/prsena/Wiretrace/main/docs/screenshots/network-explorer.png)

The Network Explorer visualizes communication between observed IP addresses.

### Reading the Network Graph

- Each node represents an observed IP address.
- Larger nodes indicate greater traffic volume.
- Thicker arrows indicate higher packet counts.
- Arrow direction represents the direction of communication.

The graph is interactive and supports zooming, panning, and hovering over hosts.

### Investigating a Host

Select an IP address from the host investigation section to examine:

- Packets sent and received.
- Incoming and outgoing traffic volume.
- Outgoing connections.
- Incoming connections.

The host inventory and directional connections tables provide additional information beyond the graph.

The visualization represents observed network communications rather than the physical layout of the network.

## 3. Packet Inspector

![Packet Inspector](https://raw.githubusercontent.com/prsena/Wiretrace/main/docs/screenshots/packet-inspector.png)

The Packet Inspector allows individual packets to be examined in greater detail.

### Filtering Packets

Packets can be filtered using:

- Keyword search
- Protocol
- Source IP address
- Destination IP address
- Source port
- Destination port

Results are displayed in a paginated table containing up to 100 packets per page.

### Inspecting a Packet

Select a packet from the available results to view its metadata.

Packet information is organized into three sections:

- **Data Link:** Source and destination MAC addresses.
- **Network:** IP addresses and TTL or hop limit.
- **Transport:** Source and destination ports and TCP flags.

Available information depends on the protocol layers contained in the selected packet.

### Raw Packet Data

The hexadecimal viewer displays the first 4,096 bytes of a packet alongside their ASCII representation.

The complete captured packet bytes can also be downloaded for further examination.

## 4. Threat Findings

![Threat Findings](https://raw.githubusercontent.com/prsena/Wiretrace/main/docs/screenshots/threat-findings.png)

The Threat Findings module displays activity that matches the configured detection rules.

Findings can be filtered by severity and detection category.

Each finding provides:

- Rule identifier and severity.
- Description of the observed activity.
- Relevant source and destination addresses.
- Matched packet count.
- First and last observed timestamps.
- Detection parameters.
- Supporting packet evidence.
- Recommended investigative action.

Supporting packet numbers can be used to locate relevant packets in the Packet Inspector.

## Example Investigation

The bundled suspicious traffic capture provides a simple way to explore the investigation workflow.

### Step 1: Load the Sample

Select Suspicious traffic from the sample dropdown and click Load sample.

The capture contains 29 synthetic packets.

### Step 2: Review Traffic Activity

Open Overview and examine the protocol distribution, top talkers, destination ports, and security summary.

### Step 3: Identify the Finding

Navigate to Threat Findings.

The detection engine generates a WT-001 Potential Port Scan finding with Medium severity.

Expand the finding to review the source address, destination address, distinct port count, and supporting evidence.

### Step 4: Examine Network Communications

Open Network Explorer and locate the addresses associated with the finding.

Review their incoming and outgoing traffic to understand the communication pattern.

### Step 5: Inspect Supporting Packets

Navigate to Packet Inspector and filter the results by TCP and the relevant IP addresses.

Locate a packet referenced in the finding and examine its destination port and TCP flags.

The observed SYN packets directed toward multiple destination ports explain why the detection rule was triggered.

### Investigation Outcome

The capture contains traffic consistent with potential port scanning behavior.

However, the finding alone does not establish malicious intent. Additional context would be needed to determine whether similar activity in a real network was authorized or suspicious.

## Clearing a Capture

Select Clear capture to remove the active analysis from the application session.

Investigation filters and selections are also reset when a capture is cleared or successfully replaced.

Clearing the active analysis does not delete the original capture file from the user's computer.

## Related Documentation

- [[Getting Started]]
- [[Network Analysis Engine]]
- [[Threat Detection Engine]]
- [[Security and Privacy]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)