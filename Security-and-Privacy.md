## Overview

Network captures can contain sensitive information, including IP addresses, MAC addresses, credentials, and unencrypted application data.

One of my priorities when developing Wiretrace was to allow users to investigate network traffic without having to upload their captures to an external analysis service.

## Local Processing

Wiretrace runs locally using Streamlit and binds to the loopback interface (`127.0.0.1`) by default.

- Packet parsing and threat detection are performed locally.
- No external analysis APIs are required.
- No cloud storage or persistent database is used.
- Streamlit usage statistics are disabled in the application configuration.

The default configuration is intended for local use rather than public deployment.

## Capture Data Handling

Uploaded captures are temporarily written to the local filesystem for parsing.

Once processing exits, the temporary directory and its contents are removed through Python's `TemporaryDirectory` context manager.

Parsed packet records, capture metadata, and threat findings remain in Streamlit session state during the investigation.

Selecting Clear capture removes the active analysis from the application session.

This does not guarantee secure memory erasure or delete the original capture file.

## Input Validation

Capture files are validated before and during processing.

| Security Control | Implementation |
| --- | --- |
| File extension validation | Only PCAP and PCAPNG extensions are accepted. |
| File size limit | Maximum 25 MiB per capture. |
| Packet count limit | Maximum 100,000 packets. |
| Temporary file handling | Uploaded captures use an application-generated temporary path. |
| Error handling | Invalid captures are rejected without replacing an existing investigation. |

These controls help reduce unnecessary resource consumption and improve application reliability.

File extension validation alone does not guarantee that a capture is valid or safe.

## Repository Privacy

I configured `.gitignore` to prevent common sensitive files from being accidentally committed to the repository.

Excluded files include:

- User-provided network captures
- Environment configuration files
- Streamlit secrets
- Private key files
- Local virtual environments

The three bundled synthetic captures are explicitly excluded from the capture ignore rules so they can be included in the repository.

These captures use documentation IP address ranges and generated traffic rather than real user network data.

Git ignore rules reduce accidental exposure but do not replace reviewing staged files before committing.

## Detection Reliability

Wiretrace uses heuristic detection rules rather than definitive attack classification.

Legitimate network activity can trigger findings, while suspicious activity that does not match the configured rules may remain undetected.

Findings include supporting packet references and contextual information so users can investigate the reasoning behind each detection.

The absence of findings should not be interpreted as confirmation that a network is secure.

## Responsible Use

Wiretrace is intended for educational purposes and authorized network security investigations.

Users should:

- Only analyze captures they are authorized to access.
- Avoid sharing captures containing sensitive information.
- Review exported packet data before distributing it.
- Treat detection findings as indicators requiring further investigation.
- Keep application dependencies updated.

## Current Security Limitations

The initial release does not implement:

- User authentication or role-based access control.
- Encryption of stored investigation data.
- Secure memory erasure.
- Process isolation for untrusted capture parsing.
- Dedicated protection for public or multi-user deployments.

These limitations are important to consider before extending Wiretrace beyond its intended local environment.

## Reporting Security Issues

If a potential vulnerability is discovered, avoid including sensitive packet data, credentials, or private network information in public issue reports.

## Related Documentation

- [[System Architecture]]
- [[Packet Parsing Engine]]
- [[Threat Detection Engine]]
- [[Testing and CI]]

## Repository

[Wiretrace - GitHub Repository](https://github.com/prsena/Wiretrace)