## Overview

Wiretrace separates packet parsing, network analysis, and threat detection from the Streamlit interface. This allows each component to be developed, tested, and modified independently.

## Architecture

```mermaid
flowchart TD
    A[PCAP / PCAPNG Capture] --> B[Packet Parser]
    B --> C[Packet Records]
    C --> D[Threat Detection Engine]
    C --> E[Capture State]
    D --> E
    E --> F[Network Analysis Engine]
    F --> G[Overview]
    F --> H[Network Explorer]
    E --> I[Packet Inspector]
    E --> J[Threat Findings]
```

Scapy handles packet parsing, Pandas handles data aggregation, and NetworkX constructs directed network graphs. Streamlit and Plotly are used to present the results through an interactive dashboard.

## Repository Structure

```text
Wiretrace/
├── .github/workflows/
│   └── ci.yml
├── .streamlit/
│   └── config.toml
├── data/samples/
├── docs/screenshots/
├── scripts/
│   └── generate_samples.py
├── src/wiretrace/
│   ├── models.py
│   ├── parser.py
│   ├── analysis.py
│   ├── detection.py
│   └── ui/
│       ├── charts.py
│       ├── layout.py
│       ├── state.py
│       ├── overview.py
│       ├── network_explorer.py
│       ├── packet_inspector.py
│       └── threat_findings.py
├── tests/
├── app.py
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── LICENSE
└── README.md
```

## Core Components

| Component | Responsibility |
| --- | --- |
| `models.py` | Shared data models for packets, captures, and findings. |
| `parser.py` | Capture validation, protocol identification, and packet extraction. |
| `analysis.py` | Traffic statistics, host relationships, and network graph construction. |
| `detection.py` | Heuristic detection rules and severity classification. |
| `ui/` | Dashboard modules, visualization, and session management. |
| `app.py` | Application entry point and navigation. |

## Data Models

The application uses Python dataclasses to represent structured network data.

- **PacketRecord:** Stores packet timestamps, addresses, protocols, ports, flags, and raw bytes.
- **CaptureMetadata:** Stores filename, file size, packet count, and capture duration information.
- **ThreatFinding:** Stores detection results, severity, supporting packet evidence, and recommendations.
- **CaptureState:** Groups the active capture metadata, packet records, and findings.

The dataclasses are immutable and use slots to reduce memory overhead.

## Capture Processing

1. The user uploads a capture or selects a bundled sample.
2. The parser validates the file and extracts individual packet records.
3. The detection engine evaluates the records against five heuristic rules.
4. The results are stored in Streamlit session state.
5. Each dashboard module accesses the active capture and performs additional analysis as needed.

If processing fails, the previously loaded capture is preserved.

## Design Decisions

### Offline Analysis

I chose to focus on existing packet captures rather than live network monitoring to keep the initial release manageable and avoid requiring elevated network capture privileges.

### Rule-Based Detection

The detection engine uses deterministic rules rather than machine learning. This makes it easier to understand why a finding was generated and identify the packets that contributed to it.

### Local Processing

Network captures may contain sensitive information. Wiretrace runs locally and does not require external analysis services or a persistent database.

### Session Management

Streamlit session state preserves the active capture when navigating between dashboard modules. Investigation filters and selections are reset when a different capture is loaded.

## Development Challenges

### Network Graph Layout

During testing, smaller network graphs occasionally displayed overlapping nodes and unclear directional edges.

I addressed this by using a circular layout for smaller graphs and a spring layout for larger graphs. Reciprocal connections are offset to make traffic direction easier to distinguish.

### Traffic Timeline Aggregation

Captures spanning long periods could produce unnecessarily large timelines when grouped into fixed one-second intervals.

The analysis engine now adjusts the aggregation interval to limit the timeline to 1,000 bins.

### Investigation State

Switching captures could leave filters and packet selections associated with the previous capture.

A dedicated state reset function was introduced to clear these values when a capture is successfully replaced or cleared.

## Resource Limits

| Resource | Limit |
| --- | --- |
| Capture file size | 25 MiB |
| Packet count | 100,000 |
| Timeline bins | 1,000 |
| Visualized network nodes | 50 |
| Visualized network edges | 200 |
| Packets per page | 100 |
| Hexadecimal preview | 4,096 bytes |
| Evidence references per finding | 100 |

These limits help manage processing overhead and visualization complexity.

## Current Limitations

- No live packet capture.
- No persistent investigation history.
- No full TCP session reconstruction.
- No external threat intelligence integration.
- Detection findings are heuristic indicators, not confirmed attacks.

## Related Documentation

- [[Packet Parsing Engine]]
- [[Network Analysis Engine]]
- [[Threat Detection Engine]]
- [[Testing and CI]]
- [[Security and Privacy]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)