# OpenThreatGrid

**OpenThreatGrid** is an open-source honeynet-powered platform for threat hunting, malware analysis, and cyber threat intelligence.

We build tools, telemetry pipelines, and research workflows to collect, normalize, analyze, and report real-world attack activity from distributed honeypot sensors.

## Mission

OpenThreatGrid aims to help defenders, researchers, students, and security communities understand real-world cyber threats through open-source telemetry, practical threat hunting, and responsible threat intelligence sharing.

Our focus areas:

- Threat Hunting
- Threat Intelligence
- Honeynet Telemetry
- Malware and Botnet Analysis
- Attack Pattern Research
- Kubernetes-native Security Lab
- Community-driven Cyber Defense

## What We Are Building

OpenThreatGrid is designed as a modular platform that combines honeypot sensors, log pipelines, analysis workers, dashboards, and automated reporting.

Core components:

- **Honeypot Sensors**  
  Collect attack activity from exposed services such as SSH, Telnet, HTTP, and other internet-facing protocols.

- **Telemetry Pipeline**  
  Normalize raw honeypot logs into structured security events.

- **Threat Intelligence Engine**  
  Analyze brute-force attempts, payload delivery patterns, botnet behavior, suspicious commands, and attacker infrastructure.

- **Malware & Botnet Analysis Reports**  
  Generate recurring reports from observed attack patterns and honeypot telemetry.

- **Dashboard & Visualization**  
  Provide visibility into attack trends, top source networks, common credentials, commands, payloads, and suspected botnet activity.

## Project Scope

OpenThreatGrid focuses on the intersection of:

```text
Threat Hunting + Threat Intelligence + Honeynet + Malware Analysis
```

The initial MVP is planned as a Kubernetes-native platform using:

- Cowrie honeypot
- FastAPI ingestion API
- PostgreSQL event storage
- Redis queue
- Parser and enrichment workers
- Grafana dashboard
- Markdown-based threat report generator

## Main Repository

The main project repository:

[github.com/OpenThreatGrid/openthreatgrid](https://github.com/OpenThreatGrid/openthreatgrid)

## Planned Repositories

As the project grows, components may be separated into dedicated repositories:

- `openthreatgrid` — main monorepo
- `otg-sensor` — honeypot sensor agent
- `otg-api` — ingestion and query API
- `otg-worker` — parser and enrichment workers
- `otg-dashboard` — dashboard and visualization
- `otg-helm` — Kubernetes and Helm deployment
- `otg-docs` — documentation and research notes

For now, development starts from the main monorepo.

## Guiding Principles

OpenThreatGrid follows these principles:

- Open-source first
- Safe honeypot operation
- No unauthorized access
- No offensive abuse
- Privacy-aware telemetry collection
- Responsible data sharing
- Research for public benefit
- Community-driven learning

## Safety Notice

OpenThreatGrid is a defensive and research-oriented project.

This project is intended for:

- Security research
- Threat intelligence
- Honeypot telemetry collection
- Malware and botnet behavior analysis
- Cybersecurity education
- Defensive monitoring

This project is **not** intended for unauthorized access, exploitation, malware deployment, or offensive cyber activity.

## Collaboration Goals

OpenThreatGrid is inspired by public-benefit cybersecurity initiatives and aims to support collaboration with:

- Cybersecurity communities
- Students and researchers
- Network defenders
- CSIRT/CERT communities
- Open-source security projects
- Public-benefit threat intelligence organizations

Long-term collaboration goals include contributing regional honeypot telemetry, publishing public reports, and supporting responsible threat intelligence sharing.

## Status

OpenThreatGrid is currently in early development.

Initial development focus:

- Project structure
- Documentation
- Kubernetes deployment
- Cowrie honeypot sensor
- Event ingestion API
- Log parser
- Basic dashboard
- Weekly threat report generator

## Get Involved

OpenThreatGrid welcomes contributors interested in:

- Honeypot deployment
- Python backend development
- Kubernetes and DevOps
- Threat intelligence
- Malware analysis
- Detection engineering
- Dashboarding and visualization
- Documentation
- Security research

More contribution guidelines will be available in the main repository.

## License

OpenThreatGrid will be released as an open-source project.


```text
Apache License 2.0
```



---

**OpenThreatGrid**  
Open-source threat hunting grid powered by honeynet telemetry.
