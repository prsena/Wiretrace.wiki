## Overview

The network analysis engine takes parsed packet records and converts them into traffic statistics, host information, and network communication graphs.

I wanted Wiretrace to provide more than individual packet details. Being able to see which hosts communicate with each other, which protocols are most common, and how traffic changes over time makes a capture easier to investigate.

## Implementation

The analysis engine is located in `src/wiretrace/analysis.py`.

Pandas is used for organizing and aggregating network data, while NetworkX is used to represent communication between hosts.

| Function | Purpose |
| --- | --- |
| `get_capture_statistics()` | Calculates overall capture statistics. |
| `get_protocol_distribution()` | Groups packets and traffic volume by protocol. |
| `get_host_statistics()` | Calculates incoming and outgoing traffic for each host. |
| `get_top_talkers()` | Identifies hosts with the highest traffic volume. |
| `get_port_statistics()` | Groups traffic by destination port and transport protocol. |
| `get_traffic_timeline()` | Aggregates network activity over time. |
| `get_connections()` | Identifies directional communication between hosts. |
| `build_network_graph()` | Constructs a directed network graph. |

## Analysis Workflow

```mermaid
flowchart TD
    A[Packet Records] --> B[Network Analysis Engine]
    B --> C[Traffic Statistics]
    B --> D[Protocol Distribution]
    B --> E[Traffic Timeline]
    B --> F[Host Statistics]
    B --> G[Directional Connections]
    F --> H[Network Graph]
    G --> H
    C --> I[Overview]
    D --> I
    E --> I
    H --> J[Network Explorer]
```

## Traffic Statistics

The engine calculates several metrics to provide an initial understanding of a capture:

- Total packet count
- Total traffic volume
- Unique IP addresses
- Capture duration
- Average packet size
- Packets per second
- Bytes per second

Empty captures and captures with zero duration are handled without division-by-zero errors.

## Protocol and Port Analysis

Packets are grouped by their identified protocol to calculate packet counts, traffic volume, and percentage distribution.

Destination ports are grouped separately by transport protocol. This prevents TCP and UDP traffic using the same port number from being treated as identical.

Port numbers provide useful context during an investigation, but they do not necessarily confirm which application generated the traffic.

## Host Analysis

Host statistics are calculated using the source and destination IP addresses extracted from each packet.

For each observed host, the engine tracks:

- Packets sent and received
- Bytes sent and received
- Total packet activity
- Total traffic volume

The Top Talkers visualization ranks hosts by their combined incoming and outgoing traffic volume.

Since a packet can contribute to both its source and destination host statistics, adding all host traffic totals together does not represent the actual capture size.

## Network Graph

NetworkX is used to construct a directed graph (`DiGraph`) representing observed communication between IP addresses.

- Nodes represent observed IP addresses.
- Edges represent directional communication.
- Node size reflects traffic volume.
- Edge thickness reflects packet count.
- Arrows indicate traffic direction.

For example, if Host A sends packets to Host B and Host B responds, the graph represents these as two directional connections.

```mermaid
flowchart LR
    A[Host A] -->|Outgoing traffic| B[Host B]
    B -->|Response traffic| A
    A -->|DNS traffic| C[DNS Server]
```

The graph represents communication observed within the capture, not the physical topology of the network.

## Development Challenges

### Network Graph Layout

One issue I encountered was that smaller network graphs sometimes had overlapping nodes, making connections difficult to follow.

I initially used a spring layout, but found that it was not always suitable for captures containing only a few hosts.

The current implementation uses:

- Circular layout for graphs containing up to 10 nodes.
- Spring layout for larger graphs.
- Offset arrows for reciprocal connections.
- Visualization limits of 50 nodes and 200 edges.

This made smaller captures much easier to read while keeping larger graphs manageable.

### Traffic Timeline Aggregation

Another issue was handling captures with large gaps between packet timestamps.

Using fixed one-second intervals could create an unnecessarily large number of empty timeline entries.

I addressed this by dynamically adjusting the aggregation interval based on the capture duration.

```python
minimum_interval = int(duration // MAX_TIMELINE_BINS) + 1
effective_interval = max(interval_seconds, minimum_interval)
```

The timeline is limited to 1,000 aggregation bins while preserving the total packet count and traffic volume.

## Testing

The analysis engine is tested using synthetic packet records with known timestamps, addresses, protocols, and packet lengths.

The tests cover:

- Capture statistics and empty captures
- Protocol distribution
- Incoming and outgoing host statistics
- Top talker ranking
- Destination port aggregation
- Traffic timeline aggregation
- Directional connections
- Network graph construction
- Captures spanning long periods

The analysis module achieved 100% statement and branch coverage during testing.

## Current Limitations

- Communication is grouped by IP address rather than reconstructed TCP sessions.
- Network graphs do not identify physical devices or network infrastructure.
- Visualization limits may exclude less active hosts from larger graphs.
- Traffic statistics describe only the packets available in the loaded capture.

## Related Documentation

- [[System Architecture]]
- [[Packet Parsing Engine]]
- [[Threat Detection Engine]]
- [[User Guide]]
- [[Testing and CI]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)