# Security Monitoring Dashboard

A consolidated security monitoring dashboard for tracking WiFi networks, vulnerability management, and security posture.

## Features

- **Network Monitoring**: Track WiFi networks (Vodafone37FBFB, Guest37FBFB, etc.)
- **WPS Vulnerability Detection**: Automatically detect WPS-enabled networks
- **Security Risk Assessment**: Real-time risk scoring for all monitored networks
- **Alert Management**: Automated alerts for security findings
- **System Resource Monitoring**: CPU, Memory, Disk usage tracking

## Structure

```
security-dashboard/
├── config/
│   └── dashboard-config.yaml     # Dashboard configuration
├── data/
│   └── dashboard-data.json       # Current dashboard data
├── index.html                    # Main dashboard interface
└── README.md                     # This file
```

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/NyetNighy/security-dashboard.git
   cd security-dashboard
   ```

2. Open `index.html` in a web browser:
   ```bash
   xdg-open index.html
   ```

3. Run the monitoring script:
   ```bash
   python3 /home/bctec/security-monitoring/scripts/security_monitor.py
   ```

## Repository Tracking

The following repositories are recommended for your security role:

### Vulnerability Management
- [aquasecurity/trivy](https://github.com/aquasecurity/trivy) - Container/K8s vulnerability scanner
- [infobyte/faraday](https://github.com/infobyte/faraday) - AI-powered pentesting platform
- [OWASP/nettacker](https://github.com/OWASP/nettacker) - Automated pentesting framework

### Penetration Testing
- [Hack-with-Github/Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) - Curated hacking tools
- [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) - Security payloads
- [1N3/Sn1per](https://github.com/1N3/Sn1per) - Automated pentesting platform

### WiFi Security
- [wifi-security-testing](https://github.com/NyetNighy/wifi-security-testing) - Your WiFi monitoring setup

### OSINT & Bug Bounty
- [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) - Username tracking
- [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub) - PoC collection

## Monitoring

The security monitoring dashboard is automatically updated every 30 minutes by `security_monitor.py`.

## License

MIT
