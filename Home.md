## Introduction

Wiretrace is an open-source network traffic analysis and security investigation application designed to transform raw packet captures into structured, interpretable network intelligence.

Built using Python, Wiretrace combines packet parsing, statistical analysis, network visualization, and heuristic threat detection within a unified interactive dashboard. The application supports offline analysis of PCAP and PCAPNG captures.

## Project Motivation

Network packet captures contain valuable information about communication patterns, protocol activity, and potentially suspicious behavior.

Wiretrace was developed to bridge the gap between raw network data and meaningful security insights through an accessible, visually organized investigation environment.

The project also serves as a practical exploration of network security, packet analysis, detection engineering, software architecture, and automated software testing.

## Project Objectives

- Develop a structured packet parsing engine supporting multiple network protocols.
- Transform raw network captures into meaningful traffic statistics.
- Visualize directional communications between observed hosts.
- Provide packet-level inspection and hexadecimal analysis.
- Implement heuristic detection rules for potentially suspicious network activity.
- Maintain a modular, testable, and maintainable software architecture.
- Preserve capture privacy through local processing.

## Application Modules

| Module | Description |
| --- | --- |
| Overview | Capture statistics, protocol distributions, traffic timelines, and security summaries. |
| Network Explorer | Interactive network topology, host inventory, and directional communication analysis. |
| Packet Inspector | Packet filtering, protocol metadata inspection, and raw hexadecimal analysis. |
| Threat Findings | Heuristic detection findings, severity classification, supporting evidence, and recommended investigative actions. |

## Design Principles

- **Privacy:** Network captures are processed locally.
- **Modularity:** Packet parsing, network analysis, detection logic, and presentation are separated into independent components.
- **Explainability:** Detection findings include supporting packet evidence and contextual information.
- **Reliability:** Automated testing and continuous integration support consistent application behavior.
- **Usability:** A unified dashboard provides an accessible investigation workflow.

## Project Scope

Wiretrace v1.0.0 focuses on offline packet capture analysis. It is not intended to replace enterprise intrusion detection systems, production SIEM platforms, or comprehensive network monitoring solutions.

Live packet capture, real-time alerting, persistent databases, and cloud-based analysis are outside the scope of the initial release.

Detection findings represent potential indicators of suspicious activity rather than definitive confirmation of malicious behavior.

## Project Information

| Attribute | Details |
| --- | --- |
| Version | 1.0.0 |
| Primary Language | Python |
| Application Type | Locally hosted network security analysis tool |
| Status | Released |
| Release Date | November 29, 2026 |
| Automated Tests | 160 passing |
| Test Coverage | 92% |
| Continuous Integration | GitHub Actions |
| Supported Formats | PCAP, PCAPNG |
| License | MIT |

## Official Release
[View the v1.0.0 release](https://github.com/prsena/Wiretrace/releases/tag/v1.0.0)

## Documentation

- [[Getting Started]]
- [[System Architecture]]
- [[Packet Parsing Engine]]
- [[Network Analysis Engine]]
- [[Threat Detection Engine]]
- [[User Guide]]
- [[Testing and CI]]
- [[Security and Privacy]]
- [[Roadmap]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)