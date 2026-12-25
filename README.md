# Network Diagnostic Toolkit

A Python command-line utility for performing basic network diagnostics against a hostname. The project brings together common troubleshooting tasks involving DNS, ICMP reachability, TCP connectivity, and TLS.

## Features

- **DNS resolution:** Resolve a hostname to an IPv4 address.
- **DNS record lookup:** Query A, AAAA, MX, NS, and CNAME records using `dnspython`.
- **Reachability and latency:** Run four ping requests and report packet counts, packet loss, and latency statistics when available.
- **TCP connectivity checks:** Test a small, predefined set of common TCP ports (21, 22, 25, 80, and 443).
- **TLS inspection:** Establish an HTTPS connection, report the negotiated TLS version, and display the peer certificate's expiration date.
- **Basic input handling:** Reject an empty hostname and stop if hostname resolution fails.

## Technologies and concepts

- Python 3
- `socket`, `subprocess`, `ssl`, and `datetime` standard-library modules
- `dnspython`
- DNS, IPv4, ICMP/ping, TCP, and TLS

## Repository structure

```text
Network-Diagnostic-Toolkit/
├── network_tool.py
├── requirements.txt
├── README.md
└── screenshots/
    ├── diagnostic-overview.png
    └── dns-tls-results.png
```

## Requirements

- Python 3
- An internet connection
- Permission to perform connectivity checks against the target hostname

## Installation

Clone the repository:

```bash
git clone https://github.com/vignesh7780-C137/Network-Diagnostic-Toolkit.git
cd Network-Diagnostic-Toolkit
```

Install the Python dependency:

```powershell
python -m pip install -r requirements.txt
```

## Run

```powershell
python network_tool.py
```

When prompted, enter a hostname you are authorized to test, for example:

```text
Enter hostname: example.com
```

The tool runs the DNS, reachability, TCP, TLS, and DNS-record checks sequentially and prints the results in the terminal.

## Screenshots

Screenshots of a successful run are being added to the `screenshots/` directory.

## How the checks work

| Check | What it demonstrates |
|---|---|
| DNS resolution | Converts a hostname to an IPv4 address using Python's socket API. |
| DNS records | Retrieves selected DNS record types using `dnspython`. |
| Connectivity | Uses the system ping command to test reachability and estimate packet loss and latency. |
| TCP ports | Attempts TCP connections to ports 21, 22, 25, 80, and 443. |
| TLS | Opens a TLS connection to port 443 and reports the negotiated protocol and certificate expiry. |

## Example output

Output varies by hostname, DNS resolver, network conditions, firewall rules, and operating system. A successful run can include:

- Successful hostname resolution
- Ping response and latency statistics
- TCP port states for the selected ports
- Negotiated TLS version and certificate expiration
- Returned DNS records

## Limitations

- This is an educational command-line tool, not a full network scanner or monitoring platform.
- The TCP check tests only five predefined ports. A failed connection is reported as **closed or filtered** because the tool cannot distinguish those cases reliably.
- Ping may be blocked or deprioritized by the target network.
- The latency parser is designed around common Windows/Linux ping output formats and may need adjustment for other systems or localized output.
- DNS answers can differ by resolver, location, and time.
- The program currently resolves an IPv4 address for its TCP checks; it does not implement a full IPv6 connectivity workflow.
- The current implementation checks certificate expiration but does not provide a comprehensive certificate-chain report.

## Responsible use

Use this tool only on hosts and networks you own or have explicit permission to test. The TCP checks make connection attempts to the listed ports; do not use the tool to probe systems without authorization.

## Possible future enhancements

- Configurable host and port options
- More robust cross-platform ping parsing
- IPv6 connectivity checks
- JSON output and exportable reports
- Structured logging and clearer per-check error handling
- Optional web dashboard or REST API

## Learning outcomes

This project provides hands-on practice with Python networking APIs, DNS lookups, subprocess execution, TCP sockets, TLS connections, dependency management, and documenting a small command-line application.

## License

No open-source license is currently specified. Contact the repository owner before reusing or redistributing this project.
