<h1 align="center">Hi, I'm bakeery</h1>
<h3 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://latex.codecogs.com/svg.image?\Large\color{white}\text{State}&space;=&space;\text{SOC&space;Analyst},\quad&space;\frac{d(\text{Role})}{dt}&space;\to&space;\text{Security&space;Engineering}">
    <img alt="State = SOC Analyst, d(Role)/dt -> Security Engineering" src="https://latex.codecogs.com/svg.image?\Large\text{State}&space;=&space;\text{SOC&space;Analyst},\quad&space;\frac{d(\text{Role})}{dt}&space;\to&space;\text{Security&space;Engineering}">
  </picture>
</h3>

<p align="center">
  Detection • Incident Response • Digital Forensics • Security Automation
</p>

<p align="center">
  <a href="https://bakeery.me/"><img src="https://img.shields.io/badge/Portfolio%20%26%20Blog-bakeery.me-blue?style=for-the-badge" /></a>
  <a href="https://github.com/ethic-bakeery"><img src="https://img.shields.io/github/followers/ethic-bakeery?label=Followers&logo=github&style=for-the-badge" /></a>
</p>

<!-- EDIT: Pick ONE portfolio URL (bakeery.me or the vercel one) and use it everywhere. Add LinkedIn here too. -->

---

## About Me

I work as a SOC Analyst. Every day I triage alerts, investigate suspicious activity, and decide what is real and what is noise.

That work taught me something: the best fix for a repeated problem is usually a tool or a better detection, not more manual effort. So I build small, practical tools that make investigations faster and more accurate. I'm now growing from analyst toward **security engineering**, where I design the detections, automation, and systems that help a SOC work at scale.

The way I think about the path:

```text
Security Engineer = ( SOC Experience
                    + Detection Engineering
                    + Cloud Security
                    + Automation ) × Consistency
```

If consistency is zero, everything else is zero. That is the term I protect the most.

**What I focus on**
- Investigating incidents and finding the root cause
- Digital forensics, from browser artifacts to network activity
- Automating repetitive SOC tasks
- Turning what I learn in investigations into better detections

---

## What I'm Working On Now

- **[DFIR and Incident Response Handbook](https://github.com/ethic-bakeery/Desktop-DFIR-and-Incident-Response-Handbook)**: a practical desktop reference for responders
- Deepening my skills in **detection engineering and security automation**

<!-- EDIT: Keep this list honest and short. Only list what you are actively doing this month. Replace stale items. -->

---

## Tools I've Built

Each of these started as a problem I ran into at work or while learning.

| Tool | What it does |
|------|--------------|
| [**Anomix**](https://github.com/ethic-bakeery/anomix) | Analyzes phishing emails so you can quickly see what is suspicious and why |
| [**Browser Forensic Explorer**](https://github.com/ethic-bakeery/bfx/) | Command-line tool that turns raw browser databases into something a human can read and investigate |
| [**SOCer Toolkit**](https://github.com/ethic-bakeery/SOCer-Toolkit) | A set of scripts that automate common SOC tasks |
| [**CIS Benchmark Auditor**](https://github.com/ethic-bakeery/linux-audit-script) | Checks Linux and Windows systems against CIS Benchmarks |
| [**Active Connection Viewer**](https://github.com/ethic-bakeery/active-connections-viewer) | GUI to monitor live network connections, with IP lookups |

<!-- EDIT: For your top 2-3 tools, add one line on real results: who uses it, what it saved, what it detected, or what you tested it against. Proof beats adjectives. -->

---

## Detection Engineering

I write detections for hosts, files, and network traffic using **Sigma**, **YARA**, and **Suricata**, and I take them from a rule on paper to a detection running in a real environment.

A rule is never "done". This is the loop I work in:

```mermaid
flowchart LR
    A["Attacker behavior<br/>(MITRE ATT&CK)"] --> B["Write the rule<br/>Sigma · YARA · Suricata"]
    B --> C["Test it<br/>replay or simulate the attack"]
    C --> D["Deploy<br/>SIEM · IDS"]
    D --> E["Triage the alerts<br/>real or noise?"]
    E --> F["Tune<br/>cut false positives"]
    F --> B
```

<!-- EDIT: This section is only worth keeping if you link proof. Create a public detections repo and link it here, e.g.
- [**My Detection Rules**](link): Sigma, YARA, and Suricata rules, each mapped to MITRE ATT&CK, with test data and notes on false positives.
Do not publish this section with no link. -->

---

## Skills

| Layer | What I do | Tools and skills |
|:------|:----------|:-----------------|
| **Detect** | Turn attacker behavior into working detections | ![Sigma](https://img.shields.io/badge/Sigma-1f6feb?style=flat-square) ![YARA](https://img.shields.io/badge/YARA-1f6feb?style=flat-square) ![Suricata](https://img.shields.io/badge/Suricata-1f6feb?style=flat-square) |
| **Respond** | Triage alerts, investigate, contain | ![Alert Triage](https://img.shields.io/badge/Alert%20Triage-d73a4a?style=flat-square) ![Incident Response](https://img.shields.io/badge/Incident%20Response-d73a4a?style=flat-square) ![Threat Hunting](https://img.shields.io/badge/Threat%20Hunting-d73a4a?style=flat-square) ![Phishing Analysis](https://img.shields.io/badge/Phishing%20Analysis-d73a4a?style=flat-square) |
| **Investigate** | Find out what happened and prove it | ![Browser Forensics](https://img.shields.io/badge/Browser%20Forensics-8250df?style=flat-square) ![Log Analysis](https://img.shields.io/badge/Log%20Analysis-8250df?style=flat-square) ![Network Analysis](https://img.shields.io/badge/Network%20Analysis-8250df?style=flat-square) |
| **Cloud** | Secure and monitor cloud environments | ![AWS](https://img.shields.io/badge/AWS-ff9900?style=flat-square) ![Azure](https://img.shields.io/badge/Azure-0078d4?style=flat-square) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-learning-34a853?style=flat-square) |
| **Automate** | Replace repeated manual work with code | ![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white) ![Scripting](https://img.shields.io/badge/Scripting%20%26%20Automation-555?style=flat-square) ![CIS Auditing](https://img.shields.io/badge/CIS%20Compliance%20Auditing-555?style=flat-square) |

> Green "learning" means I'm still building that skill. I'd rather say so than pretend.

<!-- EDIT: Be specific under Cloud. Name the services and logs you actually worked with (for example CloudTrail, GuardDuty, Entra ID sign-in logs, Defender) instead of just the platform name. Add your SIEM/EDR tools too. List only what you can defend in an interview. -->

---

## Writing

I publish write-ups and project breakdowns on my [**blog**](https://bakeery.me/). Writing things down is how I check that I really understand them.

---

## Let's Connect

I'm always happy to talk about SOC work, DFIR, and detection engineering, or to get feedback on my tools. Issues and pull requests are welcome on any of my repos.

<!-- EDIT: Add LinkedIn and/or email here. -->
