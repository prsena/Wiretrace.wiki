## Introduction

This guide provides instructions for installing, configuring, and running Wiretrace on a local machine.

Wiretrace does not require a database, cloud account, API key, or external analysis service.

## System Requirements

### Prerequisites

- Python 3.11 or newer
- Git
- pip
- A modern web browser

### Supported Environments

Wiretrace is designed to run on macOS, Windows, and Linux.

Automated continuous integration tests are performed using Python 3.11, 3.12, and 3.13.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/prsena/Wiretrace.git
cd Wiretrace
```

### 2. Create a Virtual Environment

A virtual environment isolates project dependencies from the system Python installation.

**macOS and Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

Install Wiretrace and its required runtime dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

The editable installation allows changes to the source code to be reflected without reinstalling the package.

## Running the Application

From the project root directory, execute:

```bash
python -m streamlit run app.py
```

Open the following address in a web browser:

[http://127.0.0.1:8501](http://127.0.0.1:8501)

The application is configured to bind to the local loopback interface, restricting access to the local machine under the default configuration.

To stop the application, press `Ctrl + C` in the terminal.

## Loading a Network Capture

Wiretrace provides two methods for loading network traffic data.

### Upload a Capture

1. Expand the Capture Management section.
2. Select a supported PCAP or PCAPNG file.
3. Click Analyze capture.
4. Wait for packet parsing and threat detection to complete.
5. Navigate between the available investigation modules.

Only upload network captures that you are authorized to access and analyze.

### Load a Sample Capture

Wiretrace includes three synthetic network captures for demonstration and testing.

| Sample | Format | Packets | Description |
| --- | --- | --- | --- |
| Normal traffic | PCAP | 9 | Routine ARP, DNS, TCP, UDP, and ICMP traffic. |
| Mixed protocol traffic | PCAPNG | 12 | Mixed IPv4 and IPv6 network communications. |
| Suspicious traffic | PCAP | 29 | Synthetic traffic containing a potential TCP port scan. |

To load a sample:

1. Open Capture Management.
2. Select a capture from the sample dropdown.
3. Click Load sample.

The bundled captures use synthetic traffic and documentation IP address ranges rather than real user network data.

## Recommended Investigation Workflow

1. Load a network capture.
2. Review aggregate traffic statistics in Overview.
3. Examine communicating hosts in Network Explorer.
4. Review potential security findings in Threat Findings.
5. Investigate supporting packets in Packet Inspector.

The application maintains the active capture while navigating between modules.

Select Clear capture to remove the active analysis from the application session.

## Capture Limits

Wiretrace applies resource limits to reduce excessive processing and memory consumption.

| Constraint | Limit |
| --- | --- |
| Supported file formats | PCAP, PCAPNG |
| Maximum capture file size | 25 MB |
| Maximum packet count | 100,000 |
| Packets displayed per page | 100 |
| Raw hexadecimal preview | 4,096 bytes |
| Maximum visualized network nodes | 50 |
| Maximum visualized network edges | 200 |

Network topology visualization limits do not remove packets from the underlying capture analysis.

## Development Environment

Contributors can install additional development dependencies:

```bash
python -m pip install -r requirements-dev.txt
python -m pip install -e . --no-deps
```

### Run Automated Tests

```bash
python -m pytest
```

### Generate a Coverage Report

```bash
python -m pytest --cov=wiretrace --cov-report=term-missing
```

### Run Static Code Analysis

```bash
ruff check .
```

### Check Code Formatting

```bash
ruff format --check .
```

### Apply Code Formatting

```bash
ruff format .
```

## Generating Sample Captures

The bundled sample captures can be regenerated using the provided script:

```bash
python scripts/generate_samples.py
```

The script generates deterministic synthetic packet captures for offline analysis and testing.

It does not transmit the generated packets over a network.

## Troubleshooting

### ModuleNotFoundError: No module named 'wiretrace'

Ensure that the correct virtual environment is active and that the project has been installed:

```bash
python -m pip install -e .
```

If the issue persists, verify the active Python interpreter:

```bash
python -c "import sys; print(sys.executable)"
```

### Virtual Environment Issues on macOS

If an editable installation fails because of local filesystem or environment configuration issues, create the virtual environment outside the repository:

```bash
mkdir -p "$HOME/.virtualenvs"
python3 -m venv "$HOME/.virtualenvs/wiretrace"
source "$HOME/.virtualenvs/wiretrace/bin/activate"

python -m pip install -e .
```

### Port Already in Use

If port 8501 is occupied, launch the application using an alternative port:

```bash
python -m streamlit run app.py --server.port 8502
```

Open `http://127.0.0.1:8502` instead.

### Capture Cannot Be Loaded

Verify that:

- The file uses a supported capture format.
- The file contains valid capture data.
- The capture does not exceed the configured resource limits.
- The application has permission to read the file.

### No Threat Findings

A capture may not contain traffic that matches the configured detection rules.

The absence of findings does not guarantee that the network traffic is safe or free from malicious activity.

## Related Documentation

- [[Home]]
- [[System Architecture]]
- [[User Guide]]
- [[Testing and CI]]
- [[Security and Privacy]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)