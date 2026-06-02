# Evil Saint - Cisco Switch Discovery Tool

A comprehensive Python tool for discovering and interacting with Cisco network switches on your network.

## Features

- **Network Discovery**: Automatically scan and discover Cisco switches using multiple methods
- **CDP Discovery**: Leverage Cisco Discovery Protocol to find adjacent devices
- **SNMP Scanning**: Identify switches using SNMP queries
- **Device Information**: Gather detailed device information (model, IOS version, serial number)
- **Configuration Export**: Backup switch configurations
- **Monitoring**: Monitor switch health and port status

## Installation

```bash
git clone https://github.com/choijrdumayag-ctrl/evil-saint.git
cd evil-saint
pip install -r requirements.txt
```

## Quick Start

```python
from cisco_discovery import CiscoDiscovery

# Initialize discovery
discovery = CiscoDiscovery(subnet="192.168.1.0/24")

# Discover switches
switches = discovery.discover()

# Display results
for switch in switches:
    print(f"Found: {switch.ip_address} - {switch.model}")
```

## Usage Examples

See [USAGE.md](USAGE.md) for detailed examples.

## Configuration

Edit `config.yaml` to customize discovery parameters:

```yaml
network:
  subnet: "192.168.1.0/24"
  timeout: 5
  
credentials:
  username: "cisco"
  password: "cisco"
  enable_password: "cisco"
  
discovery:
  methods: ["nmap", "snmp", "cdp"]
  ports: [22, 23, 161]
```

## Requirements

- Python 3.8+
- nmap
- SNMP tools

## License

MIT

## Disclaimer

This tool is for authorized network management and discovery only. Ensure you have proper authorization before scanning networks.
