<div align="center">

<!-- Optional banner: replace assets/banner.png with your own image, or remove this block. -->
<!-- <img src="./assets/banner.png" alt="Banner for Iago Braga da Silva - Linux Systems Engineer, Infrastructure Automation, DevOps" width="100%" /> -->

# Iago Braga da Silva

**Linux Systems Engineer | Infrastructure Automation | DevOps**

[![Linux](https://img.shields.io/badge/Linux-Systems_Engineering-FCC624?style=for-the-badge&logo=linux&logoColor=111111)](#technology-stack)
[![Automation](https://img.shields.io/badge/Automation-Infrastructure-0A66C2?style=for-the-badge&logo=ansible&logoColor=white)](#what-i-do)
[![DevOps](https://img.shields.io/badge/DevOps-Platform_Practices-1F6FEB?style=for-the-badge&logo=kubernetes&logoColor=white)](#personal-lab--currently-exploring)

<p>
  <a href="https://github.com/iagobragadasilva">
    <img src="https://komarev.com/ghpvc/?username=iagobragadasilva&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views counter for iagobragadasilva" />
  </a>
</p>

</div>

---

## Professional Summary

I'm a Linux Systems Engineer with **5+ years of experience** across IT, systems, infrastructure, and operations. My background combines large-scale Linux administration, production database operations, and hands-on automation development.

I work close to the operational reality of infrastructure: keeping systems reliable, reducing manual toil, improving observability, and building internal tools that solve real problems. My professional experience includes supporting enterprise Linux environments, while my personal projects reflect continuous learning in infrastructure engineering, DevOps, platform practices, and automation.

> **Credibility note:** I distinguish clearly between production experience and personal lab learning. Technologies listed below reflect a mix of professional use, operational exposure, and hands-on study — not equal mastery across every tool.

## What I Do

| Area | Focus |
| --- | --- |
| 🐧 **Linux Operations** | Administration, troubleshooting, incident response, and operational documentation in enterprise Linux environments. |
| ⚙️ **Infrastructure Automation** | Building and maintaining internal tooling with Go, Python, Bash, Ansible, and AWX to standardize and scale operations. |
| 📊 **Monitoring & Observability** | Checkmk operations, custom metric collectors, and telemetry integrations for infrastructure visibility. |
| 🗄️ **Database Operations** | Oracle Database backup/recovery support and operational workflows in production environments. |
| 🧪 **Platform Learning** | Personal labs with containers, Kubernetes/K3s, IaC, CI/CD, and application delivery patterns. |

## Technology Stack

<div align="center">

### Operating Systems
<img src="https://skillicons.dev/icons?i=linux,windows&perline=8" alt="Operating system icons: Linux and Windows" />

`Oracle Linux` · `RHEL` · `Linux` · `Windows`

### Automation & Scripting
<img src="https://skillicons.dev/icons?i=ansible,bash,python,go&perline=8" alt="Automation and scripting icons: Ansible, Bash, Python, Go" />

`Ansible` · `AWX` · `Bash` · `Python` · `Go`

### Infrastructure as Code
<img src="https://skillicons.dev/icons?i=terraform,ansible&perline=8" alt="Infrastructure as Code icons: Terraform and Ansible" />

`OpenTofu` · `Terraform` · `Ansible`

### Containers & Orchestration
<img src="https://skillicons.dev/icons?i=docker,kubernetes&perline=8" alt="Container and orchestration icons: Docker and Kubernetes" />

`Docker` · `Docker Compose` · `Kubernetes` · `K3s`

### Monitoring & Observability
`Checkmk` · `Custom Metric Collectors` · `OCI SDK Telemetry Integrations`

### Databases
<img src="https://skillicons.dev/icons?i=postgres&perline=8" alt="Database icon: PostgreSQL" />

`Oracle Database` · `PostgreSQL` · `Firebird`

### Cloud
<img src="https://skillicons.dev/icons?i=oracle&perline=8" alt="Cloud icon: Oracle Cloud Infrastructure" />

`Oracle Cloud Infrastructure (OCI)`

### Identity & Access Management
`Keycloak` · `RBAC`

### Development
<img src="https://skillicons.dev/icons?i=go,python,svelte,ts&perline=8" alt="Development icons: Go, Python, Svelte, TypeScript" />

`Go` · `Python` · `SvelteKit` · `TypeScript`

</div>

> Badges and icons are visual aids. They represent technologies I have used professionally, operationally, or in personal labs — not proficiency percentages.

## Professional Highlights

### Professional Experience Snapshot

- **2,000+ Linux servers** administered/operated in enterprise environments.
- **300+ Oracle production databases** supported in operational contexts.
- Linux environments based on **Oracle Linux** and **RHEL**.
- Experience with **internal infrastructure automation tools**, incident response, troubleshooting, and operational documentation.

### Selected Achievements

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>Checkmk Agent Upgrade Automation</h4>
      <p><strong>Context:</strong> Production Linux fleet maintenance.</p>
      <p><strong>What I built:</strong> A Go tool to automate Checkmk agent upgrades across approximately <strong>800 production Linux servers</strong>.</p>
      <p><strong>Operational care:</strong> Implemented backups and automatic rollback.</p>
      <p><strong>Outcome:</strong> Reduced maintenance lead time by approximately <strong>80%</strong>.</p>
      <p><sub>Professional / internal tooling</sub></p>
    </td>
    <td width="33%" valign="top">
      <h4>Config Panel</h4>
      <p><strong>Context:</strong> Internal infrastructure management and automation platform.</p>
      <p><strong>Stack:</strong> Go, PostgreSQL, Docker, Keycloak, Ansible, AWX, SvelteKit, TypeScript.</p>
      <p><strong>Scope:</strong> Standardized configurations across <strong>333 environments</strong>, audited <strong>332 hosts</strong>, and orchestrated <strong>19 operational playbooks</strong>.</p>
      <p><strong>Controls:</strong> RBAC, audit logging, and SSH/SFTP-based infrastructure operations.</p>
      <p><sub>Professional / internal platform — private, no public repository</sub></p>
    </td>
    <td width="33%" valign="top">
      <h4>Monitoring Integrations</h4>
      <p><strong>Context:</strong> Extending observability for Oracle infrastructure.</p>
      <p><strong>What I built:</strong> Custom Python and Go metric collectors.</p>
      <p><strong>Integration:</strong> Connected Oracle Cloud Infrastructure (OCI) SDK telemetry for Oracle Exadata and VMCluster environments into Checkmk.</p>
      <p><strong>Value:</strong> Improved visibility through purpose-built monitoring integrations.</p>
      <p><sub>Professional / internal integrations</sub></p>
    </td>
  </tr>
</table>

## Featured Projects

### dumpflow — Open Source

<a href="https://github.com/iagobragadasilva/dumpflow">
  <img src="https://img.shields.io/badge/Repository-iagobragadasilva%2Fdumpflow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repository badge for dumpflow" />
</a>

**An open-source modular Oracle Database backup and disaster recovery framework.**

`dumpflow` is a personal/open-source project focused on structuring Oracle backup and recovery workflows with automation and reproducibility in mind.

**Technologies and concepts:**
- Bash
- Oracle RMAN
- Oracle Data Pump
- Ansible
- OpenTofu
- Makefiles
- Oracle Linux 8.10
- Oracle Database 19c

**Project focus:**
- Modular backup and recovery workflows
- Automation-oriented operational design
- Infrastructure reproducibility and documentation

> This is an open-source project. Review the repository for current scope, implementation details, and maturity.

### mklearn — Personal DevOps Lab

<a href="https://github.com/iagobragadasilva/mklearn">
  <img src="https://img.shields.io/badge/Repository-iagobragadasilva%2Fmklearn-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repository badge for mklearn" />
</a>
<img src="https://img.shields.io/badge/Status-Personal_Learning_Lab-6A737D?style=for-the-badge" alt="Status badge: Personal Learning Lab" />

**A personal hands-on learning environment for infrastructure engineering and DevOps practices.**

`mklearn` is where I experiment, integrate tools, document decisions, and learn by building. It is **not production infrastructure** and should not be read as evidence of expert-level mastery across every technology listed.

**Technologies explored:**
- Linux
- Ansible
- OpenTofu / Terraform
- Docker / Docker Compose
- Kubernetes / K3s
- Gitea / CI/CD
- Go
- SvelteKit / TypeScript

**What the lab includes:**
- Go API
- SvelteKit web interface
- Docker Compose environments
- Ansible playbooks and roles
- Kubernetes manifests
- Infrastructure provisioning with OpenTofu
- Gitea and CI/CD experimentation
- Technical documentation and architecture decisions

> AI-assisted development may be used as a learning accelerator in this lab. The value of the project is in the hands-on practice, integration work, and documented technical decisions.

## Personal Lab / Currently Exploring

I'm actively deepening my understanding of infrastructure and platform engineering through practical labs and documentation.

- 🧩 **Platform workflows:** CI/CD, GitOps concepts, deployment patterns, and environment automation.
- ☸️ **Kubernetes fundamentals:** manifests, services, ingress, rollout behavior, and operational troubleshooting.
- 🏗️ **Infrastructure as Code:** reproducible local infrastructure with OpenTofu/Terraform and Ansible.
- 🔐 **Platform concerns:** identity, RBAC, secrets handling, and operational guardrails.
- 📚 **Engineering habits:** architecture decision records, runbooks, and learning-by-doing documentation.

## GitHub Statistics

<div align="center">

<!-- Cards by GitHub Stats Extended; third-party services may be rate-limited or unavailable. -->
<img src="https://github-stats-extended.vercel.app/api?username=iagobragadasilva&show_icons=true&theme=transparent&hide_border=true&rank_icon=github" alt="GitHub statistics card for iagobragadasilva" height="165" />
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=iagobragadasilva&layout=compact&theme=transparent&hide_border=true&langs_count=8" alt="Top languages card for iagobragadasilva" height="165" />

<br />

<img src="https://streak-stats.demolab.com?user=iagobragadasilva&theme=transparent&hide_border=true" alt="GitHub streak statistics for iagobragadasilva" height="165" />

</div>

<details>
  <summary><strong>Stats fallback / notes</strong></summary>

  - Cards are powered by GitHub Stats Extended, GitHub Streak Stats, and GitHub Readme Activity Graph. They are third-party services and may be temporarily unavailable, rate-limited, or changed by their providers.
  - If a card does not render, visit my profile directly: [github.com/iagobragadasilva](https://github.com/iagobragadasilva).
  - I intentionally avoid fake metrics, inflated badges, or static screenshots pretending to be live statistics.

</details>

## Activity Graph

<div align="center">

<!-- Activity graph by GitHub Readme Activity Graph; third-party service. -->
<img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=iagobragadasilva&theme=github-compact&hide_border=true" alt="GitHub contribution activity graph for iagobragadasilva" width="100%" />

</div>

> The activity graph is optional and depends on an external service. Remove it if you prefer a fully self-contained profile.

## Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-iagobragadasilva-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iagobragadasilva)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-iagobragadasilva-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iagobragadasilva/)
[![Email](https://img.shields.io/badge/Email-iago.braga.581%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iago.braga.581@gmail.com)

</div>

---

<div align="center">
  <sub>Built with care for clarity, credibility, and technical substance.</sub>
</div>
