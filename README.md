# Hi, I'm Alrik

### 5th-Year Computer Science Engineering Student · Cybersecurity

**Cybersecurity · DevSecOps · Infrastructure · Networking**

I combine professional experience in infrastructure, DevOps and vulnerability scanning with security tools I design and build myself. My projects focus on one practical question: which risks actually matter, and what should be fixed first?

---

## Featured Projects

### [AttackLens](https://github.com/Gemukii/Attack-lens)

A self-hosted security scanner that shows what a machine exposes, explains how findings chain into a real compromise, and names the fix that breaks the most attack paths.

- Combines three views of a machine: a host agent, a network scan and an external probe from another machine
- Ranks each finding by **impact × reachability × exploitability**, using CISA KEV and EPSS data
- Secures its agents with one-time enrollment codes and hashed per-machine tokens
- Includes an audit mode that refuses scans outside an authorized scope

**Technologies:**  
`Python` `FastAPI` `SQLite` `Nuxt` `Vue` `TypeScript` `Docker` `GitHub Actions`

**Status:** Early development · [Repository](https://github.com/Gemukii/Attack-lens)

---

### [Secure Agent Sandbox](https://github.com/Gemukii/secure-agent-sandbox)

A CLI that lets an AI agent work on a project, or analyze a suspicious file or link, inside a disposable microVM. Nothing is shared with the host: only a patch comes back, and you decide what to apply.

- Builds on Docker Sandboxes for microVM isolation, and adds mountless sessions with explicit, checked file transfers
- Leaves secrets (`.env`, keys, `.git`) behind, and refuses exports through symbolic links, `..` paths, directories or oversized files
- Reviews the returned patch on the host and flags risky changes: CI workflows, scripts, dependencies, binaries
- Applies a policy and a time limit to every command, and logs every transfer with its SHA-256
- Strictly typed with mypy, linted with Ruff's security rules, and tested on Linux, macOS and Windows in CI

**Technologies:**  
`Python` `Docker Sandboxes` `mypy` `Ruff` `unittest` `GitHub Actions`

**Status:** v0.6, pre-release · only the `offline-analysis` profile has been validated against a real Docker Sandbox so far · [Repository](https://github.com/Gemukii/secure-agent-sandbox)

---

### [CyberWatch](https://github.com/Gemukii/CyberWatch)

A cybersecurity watch that reads 13 feeds and NVD, and posts only 2 to 4 articles a day to Discord, with immediate alerts when a product on your watchlist is under attack.

- Ranks articles on facts rather than headlines: **CISA KEV**, **EPSS**, a product watchlist and readers' votes
- Sends a follow-up alert when a CVE it already covered enters KEV, linking back to the original article
- Runs on GitHub Actions with no server and no database: Discord history is its only state, and it publishes nothing if that history can't be read
- Scheduled twice an hour, but GitHub's scheduler let only 3 or 4 runs a day through in November 2026; an external trigger is the documented fix
- Treats article text as hostile: the AI model (Gemini, a local Ollama model, or none) only returns text, which is validated before it is published
- Tested against a local stand-in for the Discord API, and documented with a threat model and architecture decision records

**Technologies:**  
`Python` `discord.py` `GitHub Actions` `Docker` `Gemini` `Ollama` `pytest`

**Status:** v1.1 · [Repository](https://github.com/Gemukii/CyberWatch)

---


## Professional Experience

### DevOps Engineer · Apprenticeship

- Deployed security tools and adapted them to the company's environment: **Wazuh** (SIEM), **Greenbone/OpenVAS** (vulnerability scanning) and **SonarQube** (code analysis)
- Deploying and managing containerized services with **Docker & Docker Swarm**
- Automating infrastructure with **Ansible**
- Building and maintaining **CI/CD workflows**
- Monitoring infrastructure with **Grafana, Prometheus and Loki**
- Troubleshooting Linux systems, networks, services and authentication

---

## Technical Skills

### Cybersecurity

![Wazuh](https://img.shields.io/badge/Wazuh-3595F9?style=for-the-badge)
![Greenbone](https://img.shields.io/badge/Greenbone%20OpenVAS-1FAA5F?style=for-the-badge)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge)

**Vulnerability Management · SIEM · Attack Surface Analysis · Threat Modeling · Security Monitoring · Security Automation · LDAP**

### Systems & Infrastructure

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Swarm](https://img.shields.io/badge/Docker%20Swarm-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)

**Linux Administration · Virtualization · Containerization**

### DevOps & Automation

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Infrastructure as Code · CI/CD · Configuration Management**

### Monitoring & Observability

![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![InfluxDB](https://img.shields.io/badge/InfluxDB-22ADF6?style=for-the-badge&logo=influxdb&logoColor=white)
![Telegraf](https://img.shields.io/badge/Telegraf-22ADF6?style=for-the-badge&logo=influxdb&logoColor=white)

**Metrics · Centralized Logging · Dashboards**

### Networking

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Stormshield](https://img.shields.io/badge/Stormshield-005AA0?style=for-the-badge)

**TCP/IP · DNS · DHCP · VLAN · VPN · Firewalls · Routing**

### Programming & Scripting

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

**Also: JavaScript · SQL · C**

### Engineering Coursework

- **Offensive security:** Penetration Testing · LLM Attacks (prompt injection, jailbreaks)
- **Defensive security:** XDR · EDR · Network Security · Linux Security · Zero Trust
- **Networking:** OSPF · BGP
- **Infrastructure:** Kubernetes
- **Programming:** Java · PHP

---

## Certification

- **Cisco Networking Academy: CCNAv7 Introduction to Networks**

---

## Languages

**French:** Native  
**English:** C1

---

## Currently Exploring

**DevSecOps · Cloud Infrastructure · Network Security · Infrastructure Automation**
