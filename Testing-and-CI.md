## Overview

Testing was an important part of developing Wiretrace. I wanted to make sure that the underlying packet analysis and detection logic worked correctly before building the dashboard around it.

Tests were added throughout development rather than being left until the end of the project.

## Testing Tools

- **Pytest:** Automated unit, regression, and application tests.
- **pytest-cov:** Statement and branch coverage reporting.
- **Streamlit AppTest:** Application behavior and interface testing.
- **Ruff:** Static code analysis and formatting.
- **GitHub Actions:** Automated continuous integration.

## Test Structure

All automated tests are located in the `tests/` directory.

| Test File | Purpose |
| --- | --- |
| `test_package.py` | Python version and package import validation. |
| `test_models.py` | Data model behavior and capture duration calculations. |
| `test_parser.py` | Protocol identification, packet extraction, and capture validation. |
| `test_analysis.py` | Traffic statistics, aggregation, and network graph construction. |
| `test_detection.py` | Detection rules, thresholds, and supporting evidence. |
| `test_state.py` | Capture lifecycle and investigation state management. |
| `test_ui.py` | Dashboard rendering, filtering, pagination, and interactions. |
| `test_ui_helpers.py` | Formatting utilities, hexadecimal output, and graph layout. |

## Test Results

The latest recorded test results for v1.0.0 are:

| Metric | Result |
| --- | --- |
| Total automated tests | 160 |
| Passing tests | 160 |
| Failing tests | 0 |
| Overall coverage | 92% |

### Core Module Coverage

| Module | Coverage |
| --- | --- |
| Data Models | 100% |
| Packet Parsing | 99% |
| Network Analysis | 100% |
| Threat Detection | 99% |

Coverage includes both statement and branch coverage.

I prioritized testing the core processing engines because incorrect parsing, statistics, or detection results could lead to misleading conclusions during an investigation.

## Regression Testing

Several regression tests were introduced after encountering issues during development.

### ICMPv6 Identification

Tests verify that ICMPv6 packets are classified correctly rather than falling back to generic IPv6 classification.

### Long Capture Durations

A regression test uses packets with timestamps one year apart to verify that timeline aggregation remains within its configured limit without losing packet counts or traffic volume.

### Capture Replacement

State management tests verify that a failed capture load does not overwrite an existing investigation.

They also verify that filters and selections are reset when a capture is successfully replaced or cleared.

### Packet Pagination

Application tests verify that changing packet filters resets pagination and prevents previously selected packets from remaining active when they are no longer part of the filtered results.

### Network Graph Layout

Additional tests cover empty graphs, disconnected hosts, larger networks, and graph directionality.

These tests were introduced while improving the readability of the Network Explorer.

## Continuous Integration

Wiretrace uses GitHub Actions to automatically validate changes to the repository.

The workflow is defined in:

`.github/workflows/ci.yml`

The configured Python version matrix includes:

- Python 3.11
- Python 3.12
- Python 3.13

```mermaid
flowchart TD
    A[Push or Pull Request] --> B[GitHub Actions]
    B --> C[Set Up Python Environment]
    C --> D[Install Dependencies]
    D --> E[Ruff Lint Check]
    E --> F[Formatting Check]
    F --> G[Run Automated Tests]
    G --> H[Workflow Result]
```

Using multiple Python versions helps identify compatibility issues that may not appear in my local development environment.

[View GitHub Actions workflows](https://github.com/prsena/Wiretrace/actions)

## Running Tests Locally

Install the development dependencies:

```bash
python -m pip install -r requirements-dev.txt
python -m pip install -e . --no-deps
```

Run the test suite:

```bash
python -m pytest -q
```

Generate a coverage report:

```bash
python -m pytest --cov=wiretrace --cov-report=term-missing
```

Check code quality and formatting:

```bash
ruff check .
ruff format --check .
```

## Test Data

Wiretrace includes three deterministic synthetic network captures:

- `normal_traffic.pcap`
- `mixed_traffic.pcapng`
- `suspicious_traffic.pcap`

These captures allow the parsing, analysis, and detection engines to be tested without relying on sensitive network data.

They can be regenerated using:

```bash
python scripts/generate_samples.py
```

## Testing Limitations

Although the project has automated tests for both the processing engines and dashboard behavior, there are still areas that could benefit from additional testing.

- Browser-based end-to-end testing.
- Performance benchmarking with larger captures.
- Additional malformed capture scenarios.
- More comprehensive capture management interface tests.
- Manual compatibility testing across operating systems.

High code coverage does not guarantee that every possible network traffic scenario is handled correctly.

## Related Documentation

- [[System Architecture]]
- [[Packet Parsing Engine]]
- [[Network Analysis Engine]]
- [[Threat Detection Engine]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)