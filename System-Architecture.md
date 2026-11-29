## Overview

Wiretrace follows a modular, layered architecture that separates packet parsing, network analysis, threat detection, application state, and user interface responsibilities.

This architecture promotes maintainability, testability, and extensibility by minimizing dependencies between individual components.

## Architectural Design

The application is organized into five primary layers:

- Presentation Layer
- Application State Layer
- Processing Layer
- Data Model Layer
- Data Input Layer

```mermaid
flowchart TD
    A[User] --> B[Presentation Layer]
    B --> C[Application State Layer]

    C --> D[Packet Parsing Engine]
    C --> F[Threat Detection Engine]

    B --> E[Network Analysis Engine]

    D --> G[Data Models]
    E --> G
    F --> G

    H[PCAP and PCAPNG Captures] --> D
```

### Presentation Layer

The presentation layer is implemented using Streamlit and provides four interactive investigation modules:

- Overview
- Network Explorer
- Packet Inspector
- Threat Findings

Plotly provides interactive data visualizations, while NetworkX supports network graph construction and layout.

The presentation layer is responsible for displaying processed information and handling user interactions rather than implementing core packet parsing or detection algorithms.

### Application State Layer

The application state layer manages the active network capture using Streamlit session state.

Its responsibilities include:

- Maintaining capture metadata.
- Storing parsed packet records.
- Storing generated threat findings.
- Preserving the active capture across navigation.
- Resetting investigation filters when captures change.
- Clearing the active capture when requested.

A new capture replaces the existing application state only after parsing and threat detection complete successfully.

### Processing Layer

The processing layer contains three independent engines.

| Engine | Responsibility |
| --- | --- |
| Packet Parsing Engine | Reads network captures and extracts structured packet information. |
| Network Analysis Engine | Calculates traffic statistics, communication patterns, and network relationships. |
| Threat Detection Engine | Evaluates packet records against heuristic security detection rules. |

Each engine operates independently of the Streamlit presentation layer, allowing its behavior to be tested without launching the application interface.

### Data Model Layer

The data model layer defines standardized structures shared across the application.

Python dataclasses provide consistent representations of packet records, capture metadata, and threat findings.

The primary data models are immutable and use slots to reduce per-instance memory overhead.

### Data Input Layer

The data input layer supports two capture sources:

- User-provided PCAP and PCAPNG files.
- Bundled synthetic network captures.

Uploaded captures are temporarily written to the local filesystem for processing. Temporary files are removed when processing exits.

## Repository Structure

```text
Wiretrace/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .streamlit/
│   └── config.toml
├── data/
│   └── samples/
│       ├── normal_traffic.pcap
│       ├── mixed_traffic.pcapng
│       └── suspicious_traffic.pcap
├── docs/
│   └── screenshots/
├── scripts/
│   └── generate_samples.py
├── src/
│   └── wiretrace/
│       ├── __init__.py
│       ├── models.py
│       ├── parser.py
│       ├── analysis.py
│       ├── detection.py
│       └── ui/
│           ├── __init__.py
│           ├── charts.py
│           ├── layout.py
│           ├── state.py
│           ├── overview.py
│           ├── network_explorer.py
│           ├── packet_inspector.py
│           └── threat_findings.py
├── tests/
│   ├── test_analysis.py
│   ├── test_detection.py
│   ├── test_models.py
│   ├── test_package.py
│   ├── test_parser.py
│   ├── test_state.py
│   ├── test_ui.py
│   └── test_ui_helpers.py
├── app.py
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Component Responsibilities

### Core Components

| Component | Responsibility |
| --- | --- |
| `models.py` | Defines shared packet, capture, severity, and threat finding models. |
| `parser.py` | Validates capture files, identifies protocols, and extracts packet metadata. |
| `analysis.py` | Performs statistical aggregation and constructs network communication graphs. |
| `detection.py` | Implements heuristic detection algorithms and organizes security findings. |

### Presentation Components

| Component | Responsibility |
| --- | --- |
| `app.py` | Application entry point and top-level navigation. |
| `layout.py` | Shared header, capture management, and active capture information. |
| `state.py` | Capture lifecycle and session state management. |
| `charts.py` | Shared visualization styling and protocol colors. |
| `overview.py` | Capture statistics and traffic visualizations. |
| `network_explorer.py` | Network topology and host investigation. |
| `packet_inspector.py` | Packet filtering, pagination, metadata, and raw byte inspection. |
| `threat_findings.py` | Security findings, severity filtering, evidence, and recommendations. |

### Supporting Components

| Component | Responsibility |
| --- | --- |
| `generate_samples.py` | Generates deterministic synthetic packet captures. |
| `pyproject.toml` | Package configuration and development tool settings. |
| `requirements.txt` | Runtime dependencies. |
| `requirements-dev.txt` | Development and testing dependencies. |
| `config.toml` | Streamlit server and interface configuration. |
| `ci.yml` | Automated linting, formatting validation, and testing. |

## Capture Processing Pipeline

The capture processing pipeline transforms raw network traffic into structured records and security findings.

```mermaid
flowchart TD
    A[Upload Capture or Load Sample] --> B[Validate Capture File]

    B --> C{Valid Capture?}

    C -->|No| D[Display Error]
    C -->|Yes| E[Read Packets with Scapy]

    E --> F[Identify Network Protocols]
    F --> G[Extract Packet Metadata]
    G --> H[Create Packet Records]

    H --> I[Generate Capture Metadata]
    I --> J[Execute Threat Detection Rules]

    J --> K[Create Capture State]
    K --> L[Reset Previous Investigation Filters]
    L --> M[Store Active Capture in Session State]

    M --> N[Overview]
    M --> O[Network Explorer]
    M --> P[Packet Inspector]
    M --> Q[Threat Findings]
```

### Stage 1: Capture Validation

Before processing begins, the parser verifies:

- Supported file extension.
- File existence.
- Maximum file size.
- Maximum packet count during processing.

Invalid or unreadable captures produce an error instead of replacing the existing active capture.

### Stage 2: Packet Parsing

Scapy reads individual packets from the capture.

Relevant protocol, addressing, transport, timestamp, and raw byte information is extracted into standardized packet records.

### Stage 3: Threat Detection

The parsed packet records are evaluated against five heuristic detection rules:

- Potential port scanning.
- Potential SYN flooding.
- Potential ICMP flooding.
- Unusual DNS activity.
- Unusual traffic spikes.

Generated findings contain severity classifications, contextual information, and supporting packet references.

### Stage 4: State Initialization

After successful parsing and detection, the application creates a capture state containing:

- Capture metadata.
- Parsed packet records.
- Threat findings.

The active capture is stored in session state and made available to all investigation modules.

### Stage 5: Analysis and Visualization

The presentation modules consume the active capture.

Traffic statistics, protocol distributions, host statistics, and network graphs are calculated as required by the selected investigation module.

## Data Models

### PacketRecord

Represents an individual packet extracted from a network capture.

| Field Group | Information |
| --- | --- |
| Identification | Packet number and timestamp |
| Capture Information | Captured packet length |
| Protocol Information | Identified protocol and transport protocol |
| Network Addressing | Source and destination IP addresses |
| Data Link Addressing | Source and destination MAC addresses |
| Transport Information | Source port, destination port, and TCP flags |
| Network Control | IPv4 TTL or IPv6 hop limit |
| Additional Information | Packet summary and raw bytes |

Optional fields accommodate packets that do not contain every protocol layer.

### CaptureMetadata

Represents information about the complete network capture.

- Filename
- File size
- Packet count
- Start timestamp
- End timestamp
- Calculated capture duration

### ThreatFinding

Represents a security finding generated by the detection engine.

- Rule identifier
- Finding title
- Severity classification
- Detection category
- Description
- Recommended investigative action
- Matched packet count
- Source and destination IP addresses, when applicable
- First and last observed timestamps
- Supporting packet numbers
- Rule-specific detection details

### Severity

A string enumeration defines five supported severity levels:

- Critical
- High
- Medium
- Low
- Info

The severity model supports future detection rules with different risk classifications. The initial detection rules generate Medium and Low severity findings.

### CaptureState

The application state combines capture metadata, packet records, and threat findings into a single immutable structure.

```mermaid
classDiagram
    class CaptureState {
        CaptureMetadata metadata
        tuple packets
        tuple findings
    }

    class CaptureMetadata {
        str filename
        int file_size
        int packet_count
        datetime start_time
        datetime end_time
        float duration_seconds
    }

    class PacketRecord {
        int number
        datetime timestamp
        int length
        str protocol
        str source_ip
        str destination_ip
        str source_mac
        str destination_mac
        int source_port
        int destination_port
        str transport_protocol
        str tcp_flags
        int ttl
        str summary
        bytes raw_bytes
    }

    class ThreatFinding {
        str rule_id
        str title
        Severity severity
        str category
        str description
        str recommendation
        int packet_count
        str source_ip
        str destination_ip
        datetime first_seen
        datetime last_seen
        tuple evidence_packet_numbers
        tuple details
    }

    class Severity {
        <<enumeration>>
        CRITICAL
        HIGH
        MEDIUM
        LOW
        INFO
    }

    CaptureState *-- CaptureMetadata
    CaptureState *-- PacketRecord
    CaptureState *-- ThreatFinding
    ThreatFinding --> Severity
```

Optional type annotations are omitted from the diagram for readability.

## Network Analysis Architecture

The network analysis engine transforms packet records into aggregate statistics and directional communication relationships.

```mermaid
flowchart TD
    A[Packet Records] --> B[Network Analysis Engine]

    B --> C[Capture Statistics]
    B --> D[Protocol Distribution]
    B --> E[Host Statistics]
    B --> F[Port Statistics]
    B --> G[Traffic Timeline]
    B --> H[Directional Connections]

    E --> I[NetworkX Directed Graph]
    H --> I

    C --> J[Overview Dashboard]
    D --> J
    E --> J
    F --> J
    G --> J

    I --> K[Network Explorer]
    E --> K
    H --> K
```

Pandas provides structured data aggregation, while NetworkX represents observed IP communication relationships as a directed graph.

The resulting graph describes communication observed within the capture rather than the physical topology of the underlying network.

## Threat Detection Architecture

The threat detection engine uses a rule-based architecture.

Each detection rule evaluates packet records independently and returns structured threat findings.

```mermaid
flowchart TD
    A[Packet Records] --> B[Detection Orchestrator]

    B --> C[WT-001 Port Scan]
    B --> D[WT-002 SYN Flood]
    B --> E[WT-003 ICMP Flood]
    B --> F[WT-004 DNS Anomaly]
    B --> G[WT-005 Traffic Spike]

    C --> H[Aggregate Findings]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I[Sort by Severity and Rule ID]
    I --> J[Threat Findings]
```

This design allows additional detection algorithms to be introduced without modifying the packet parsing engine or redesigning the application interface.

The detection engine uses deterministic heuristics rather than machine learning or external threat intelligence services.

## Session State Lifecycle

The application maintains a single active capture per Streamlit session.

```mermaid
stateDiagram-v2
    [*] --> NoCapture

    NoCapture --> Processing: Load capture
    Processing --> CaptureActive: Processing succeeds
    Processing --> NoCapture: Processing fails

    CaptureActive --> CaptureActive: Navigate modules
    CaptureActive --> ReplacingCapture: Load another capture

    ReplacingCapture --> CaptureActive: Replace on success
    ReplacingCapture --> CaptureActive: Preserve existing on failure

    CaptureActive --> NoCapture: Clear capture
```

Investigation filters and selected packet or host values are reset when a new capture is successfully loaded or the active capture is cleared.

This prevents investigation state from a previous capture from being incorrectly applied to a different capture.

## Deployment Architecture

Wiretrace v1.0.0 uses a local deployment model.

```mermaid
flowchart LR
    subgraph LocalMachine[Local Machine]
        A[Web Browser]
        B[Streamlit Server]
        C[Python Processing Engines]
        D[Session State]
        E[Local Capture Files]

        A <-->|HTTP Loopback| B
        B <--> C
        B <--> D
        E --> C
    end
```

The Streamlit server binds to the local loopback interface under the default configuration.

Application address:

`http://127.0.0.1:8501`

No external database, authentication service, cloud infrastructure, or remote analysis API is required.

Capture data is retained in application session state during an investigation rather than stored in a persistent application database.

## Resource Management

Wiretrace implements several resource constraints to maintain predictable behavior when processing network captures.

| Resource | Constraint |
| --- | --- |
| Capture file size | 25 MiB |
| Packet count | 100,000 packets |
| Traffic timeline | Maximum 1,000 aggregation bins |
| Network graph | Maximum 50 nodes and 200 edges |
| Packet table | 100 packets per page |
| Hexadecimal preview | 4,096 bytes |
| Evidence references | Maximum 100 packet references per finding |

These constraints reduce excessive memory consumption and visualization complexity.

Visualization and evidence display limits do not necessarily represent the total number of packets involved in the underlying analysis.

## Architectural Decisions

### Modular Processing Engines

Packet parsing, network analysis, and threat detection are separated from presentation logic.

This improves maintainability and enables independent unit testing.

### Offline Capture Analysis

The initial release focuses on existing packet captures rather than live network monitoring.

This reduces deployment complexity and avoids requiring elevated privileges for live packet collection.

### Rule-Based Detection

Deterministic detection rules provide transparent and explainable security findings.

Each finding can be associated with observable packet evidence and configurable algorithm parameters.

### In-Memory Application State

Capture information is maintained within the application session without introducing database infrastructure.

This simplifies deployment but does not provide persistent investigation history.

### Local Deployment

Local processing reduces the need to transfer potentially sensitive network captures to external services.

It does not eliminate all risks associated with sensitive data or provide guaranteed secure memory erasure.

### Automated Validation

Core processing engines, data models, state management, and interface behavior are covered by automated tests.

GitHub Actions validates code quality and application behavior across the configured Python version matrix.

## Architectural Limitations

The initial architecture has several intentional limitations:

- No live packet capture or real-time monitoring.
- No persistent investigation database.
- No multi-user authentication or role-based access control.
- No external threat intelligence integration.
- No distributed or asynchronous processing infrastructure.
- No full TCP session reconstruction.
- No machine learning-based detection.

These limitations define the scope of the initial release and provide opportunities for future development.

## Related Documentation

- [[Home]]
- [[Getting Started]]
- [[Packet Parsing Engine]]
- [[Network Analysis Engine]]
- [[Threat Detection Engine]]
- [[Testing and CI]]
- [[Security and Privacy]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)