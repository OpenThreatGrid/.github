<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=96&color=0B1220&text=OpenThreatGrid&fontColor=FFFFFF&fontSize=34&desc=Honeynet-powered%20threat%20intelligence%20for%20defenders&descAlignY=72&descSize=14" alt="OpenThreatGrid banner">
</p>

<p align="center">
  <strong>OpenThreatGrid is an open-source, honeynet-powered platform for threat hunting, malware analysis, and practical cyber threat intelligence.</strong>
</p>

<p align="center">
  <a href="https://github.com/OpenThreatGrid/openthreatgrid"><img alt="Main repository" src="https://img.shields.io/badge/main%20repo-openthreatgrid-0B1220?style=flat-square"></a>
  <a href="https://openthreatgrid.io"><img alt="Website" src="https://img.shields.io/badge/website-openthreatgrid.io-2563EB?style=flat-square"></a>
  <img alt="Focus" src="https://img.shields.io/badge/focus-defensive%20security-16A34A?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-E11D48?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/OpenThreatGrid/openthreatgrid"><strong>Explore the main repository</strong></a>
  &nbsp;|&nbsp;
  <a href="https://openthreatgrid.io"><strong>Visit the website</strong></a>
</p>

---

## Mission

OpenThreatGrid helps defenders, researchers, students, and security communities understand real-world attack behavior through open honeynet telemetry, responsible threat intelligence sharing, and reproducible security research workflows.

The project is defensive by design. It is intended for threat research, telemetry collection, malware and botnet behavior analysis, detection engineering, cybersecurity education, and community-driven cyber defense.

## Core Focus Areas

- **Honeynet telemetry**: collect activity from exposed services such as SSH, Telnet, HTTP, and other internet-facing protocols.
- **Threat hunting**: identify attacker behavior, recurring patterns, suspicious commands, payload delivery attempts, and infrastructure indicators.
- **Threat intelligence**: normalize, enrich, analyze, and report observed attack activity in a practical format for defenders.
- **Malware and botnet analysis**: study payloads, botnet behavior, brute-force campaigns, credential abuse, and command execution patterns.
- **Kubernetes-native security lab**: provide a reproducible environment for sensors, pipelines, dashboards, workers, and reporting.

## Main Repositories

| Repository | Purpose | Status |
| --- | --- | --- |
| [`openthreatgrid`](https://github.com/OpenThreatGrid/openthreatgrid) | Main monorepo for the OpenThreatGrid platform | Active planning and early development |
| `otg-sensor` | Honeypot sensor agent and deployment assets | Planned |
| `otg-api` | Ingestion and query API | Planned |
| `otg-worker` | Parser, enrichment, and analysis workers | Planned |
| `otg-dashboard` | Dashboards and visualization | Planned |
| `otg-helm` | Kubernetes and Helm deployment | Planned |
| `otg-docs` | Documentation, research notes, and reports | Planned |

Development currently starts in the main monorepo. Components may be split into dedicated repositories as the platform matures.

## Current Status

OpenThreatGrid is in early development. The initial MVP is focused on building a Kubernetes-native research platform that connects honeypot sensors, event ingestion, structured storage, enrichment workers, dashboards, and report generation.

Short-term roadmap:

- Establish the project structure and contribution workflow.
- Deploy Cowrie-based honeypot sensors.
- Build the FastAPI ingestion service.
- Store normalized events in PostgreSQL.
- Add Redis-backed parser and enrichment workers.
- Publish Grafana dashboards for attack trends and telemetry summaries.
- Generate recurring Markdown-based threat reports.

## Guiding Principles

- Open-source first.
- Safe honeypot operation.
- No unauthorized access or offensive abuse.
- Privacy-aware telemetry collection.
- Responsible data sharing.
- Research for public benefit.
- Community-driven learning.

## Contributing

OpenThreatGrid welcomes contributors interested in defensive security research, Python backend development, Kubernetes and DevOps, threat intelligence, malware analysis, detection engineering, dashboards, documentation, and community education.

Contribution guidelines will be published in the main repository. Until then, the best place to start is the [`openthreatgrid`](https://github.com/OpenThreatGrid/openthreatgrid) repository.

## Contact

- Website: [openthreatgrid.io](https://openthreatgrid.io)
- Main repository: [github.com/OpenThreatGrid/openthreatgrid](https://github.com/OpenThreatGrid/openthreatgrid)

---

<p align="center">
  <strong>OpenThreatGrid</strong><br>
  Open-source threat hunting grid powered by honeynet telemetry.
</p>
