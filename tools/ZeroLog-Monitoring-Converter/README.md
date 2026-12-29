# ZeroLog-Monitoring-Converter

![ZeroLog Monitoring Converter Logo](../../logos/zerolog-monitoring-converter.svg)

## Overview

Local-first Rust/WebAssembly monitoring and alerting configuration converter across Prometheus, Alertmanager, Zabbix, PRTG, Checkmk, Nagios, Icinga, Grafana, and LibreNMS (MIT License).

## Key Features

- Runs offline in the browser (WebAssembly) or locally via Rust CLI with zero server uploads
- Converts monitoring items, checks, and alert rules across PRTG, Zabbix, Prometheus, Alertmanager, Checkmk, Nagios, Icinga, Grafana, and LibreNMS
- Emits exporter configurations, compatibility reports, and explicit alert-rule diagnostics

## Getting Started

```bash
git clone https://github.com/ZerologCH/monitoring-converter.git
cd monitoring-converter
cargo test
```

You can also use the browser-local WebAssembly app directly at [monitoring-converter.zerolog.ch](https://monitoring-converter.zerolog.ch/).

## Resources

- [Official Website](https://monitoring-converter.zerolog.ch/)
- [Documentation](https://monitoring-converter.zerolog.ch/compatibility/)
- [GitHub Repository](https://github.com/ZerologCH/monitoring-converter)
