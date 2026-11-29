## Overview

The packet parsing engine is the starting point for network analysis in Wiretrace. It reads PCAP and PCAPNG files using Scapy and converts individual packets into structured Python objects.

I wanted to keep the parsing logic separate from the dashboard so that the same packet records could be reused for traffic analysis, network visualization, and threat detection.

## Implementation

The parsing engine is located in `src/wiretrace/parser.py`, with its associated data models defined in `models.py`.

The three main functions are:

| Function | Purpose |
| --- | --- |
| `identify_protocol()` | Identifies the protocol associated with a packet. |
| `parse_packet()` | Extracts packet information into a PacketRecord object. |
| `parse_capture()` | Validates and processes an entire capture file. |

## Parsing Workflow

```mermaid
flowchart TD
    A[Capture File] --> B[File Validation]
    B --> C[Scapy PcapReader]
    C --> D[Protocol Identification]
    D --> E[Metadata Extraction]
    E --> F[PacketRecord]
    F --> G[Capture Metadata and Packet Records]
```

I used Scapy's `PcapReader` to read packets individually rather than loading the entire capture through `rdpcap()`.

This allows the parser to enforce packet limits during processing, although the extracted packet records are still retained in memory for analysis.

## Protocol Identification

The parser supports the following protocol classifications:

- ARP
- DNS
- TCP
- UDP
- ICMP
- ICMPv6
- IPv4
- IPv6
- Ethernet
- Unknown

Protocol identification follows a priority order because a single packet can contain multiple protocol layers.

For example, a DNS packet may also contain UDP, IPv4, and Ethernet layers. Classifying it as DNS provides more useful information than simply identifying it as UDP.

The transport protocol is stored separately so that this information is not lost during classification.

## Packet Extraction

Each parsed packet is represented by an immutable `PacketRecord` dataclass.

The extracted information includes:

- Packet number and UTC timestamp
- Captured packet length
- Source and destination IP addresses
- Source and destination MAC addresses
- Identified protocol and transport protocol
- Source and destination ports
- TCP flags
- IPv4 TTL or IPv6 hop limit
- Packet summary
- Raw packet bytes

Not every packet contains all of these fields. For example, an ARP packet does not contain TCP or UDP ports.

Missing fields are represented using `None` rather than assigning potentially misleading default values.

## Capture Validation

Before processing a capture, the parser checks its file extension, existence, and file size.

The current limits are:

| Constraint | Limit |
| --- | --- |
| Supported extensions | `.pcap`, `.pcapng` |
| Maximum file size | 25 MiB |
| Maximum packet count | 100,000 |

The parser raises a custom `CaptureParseError` when a capture cannot be processed.

This allows the interface to display an error without replacing a previously loaded capture.

## Development Challenge: ICMPv6

One issue I encountered while implementing protocol identification was detecting ICMPv6 packets.

My initial approach relied on checking for an ICMPv6 base class. However, this did not consistently identify the specific ICMPv6 packet types in the test captures.

I resolved this by checking the names of the packet's protocol layers:

```python
if any(
    layer.__name__.startswith("ICMPv6")
    for layer in packet.layers()
):
    return "ICMPv6"
```

This was a useful reminder that IPv6 is not simply IPv4 with longer addresses. Its protocol structures also need to be considered when extracting and classifying network traffic.

## Testing

The parsing engine is tested using synthetic packet captures and individual Scapy packets.

The tests cover:

- Protocol identification
- IPv4 and IPv6 packet extraction
- TCP and UDP metadata
- ARP and ICMP packets
- PCAP and PCAPNG parsing
- Empty captures
- Invalid and missing files
- File size and packet count limits

The parsing module achieved 99% combined statement and branch coverage during testing.

## Current Limitations

The parser focuses on extracting packet metadata rather than performing complete protocol analysis.

It does not currently support:

- TCP stream reconstruction
- IP fragment reassembly
- Encrypted payload decryption
- Live packet capture
- Detailed application-layer protocol analysis

These are potential areas for future development.

## Related Documentation

- [[System Architecture]]
- [[Network Analysis Engine]]
- [[Threat Detection Engine]]
- [[Testing and CI]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)