<div align="center">

# Iago Braga da Silva

**DevOps & Platform Engineer | Kubernetes · Ansible · Go · Linux | Open to remote**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-K3s_in_production-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#selected-work)
[![Ansible](https://img.shields.io/badge/Ansible-AWX-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](#selected-work)
[![Go](https://img.shields.io/badge/Go-Internal_platforms-00ADD8?style=for-the-badge&logo=go&logoColor=white)](#selected-work)
[![Linux](https://img.shields.io/badge/Linux-2%2C000%2B_servers-FCC624?style=for-the-badge&logo=linux&logoColor=111111)](#about-me)

<p>
  <a href="https://github.com/iagobragadasilva">
    <img src="https://komarev.com/ghpvc/?username=iagobragadasilva&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views counter for iagobragadasilva" />
  </a>
</p>

</div>

---

## About Me

I build and run the internal platforms that keep a large Linux estate under control.

At **2Com Consulting** I work in an environment of **2,000+ Oracle Linux/RHEL servers** and **300+ production Oracle databases**. In three years I went from monitoring analyst to automation engineer (three promotions, skipping a level), and today I design, build and maintain most of the team's tooling.

I work daily with AI coding agents (Claude Code, Codex). It is how my company builds software, and I study the fundamentals behind every piece I ship.

Currently deepening: **AWS**, **Terraform in production** and **managed Kubernetes**.

> **Honesty note:** most of my professional work lives in private company repositories. Below I separate what runs in production at work from what I practice in my personal lab.

## Selected Work

<sub>Professional, internal and private: no public repositories.</sub>

| Project | What it is | Stack |
| --- | --- | --- |
| **Config Panel** | Operations platform that audits and applies server configuration on **1,100+ hosts** over SSH, with RBAC, encrypted credentials (AES-256-GCM), SSO and a full audit trail. Runs AWX/Ansible jobs on up to 2,000 hosts per batch. | Go, SvelteKit, PostgreSQL 17, Keycloak, AWX |
| **Production platform on K3s** | The platform Config Panel runs on, provisioned with Ansible, with one-command rebuild, release, rollback and tested backup/restore. | K3s, AWX Operator, Keycloak, Traefik, cert-manager, Prometheus/Grafana |
| **CI/CD** | Pipelines that ship the product from dev to production. | Jenkins (Docker Compose, Jenkinsfiles) |
| **MCP server** | Lets analysts operate the platform through AI agents without ever receiving SSH credentials. | Go, OAuth, Model Context Protocol |
| **Ansible automation** | ~20 roles published as AWX job templates (backup install/update/rollback, Checkmk onboarding, database backups), dry-run by default. | Ansible, AWX |
| **OCI Monitor** | Collects Oracle Cloud resources and metrics (Compute, OKE, Exadata, databases, networking, storage) into Checkmk. | Go, OCI SDK, Checkmk |
| **Checkmk agent upgrader** | Upgrades the monitoring agent on **800 servers** with backup and automatic rollback, cutting maintenance time by **~80%**. | Go |
| **Oracle backup framework** | RMAN, Data Pump and disk-aware retention running across hundreds of servers, reporting backup health to Checkmk. | Bash, Ansible |

## Open Source

### [dumpflow](https://github.com/iagobragadasilva/dumpflow)
Modular backup automation for Oracle Database (RMAN + Data Pump) with disk-aware retention and CDB/PDB support, deployed with Bash, Ansible and OpenTofu. PostgreSQL and MySQL/MariaDB on the roadmap.

### [myroles](https://github.com/iagobragadasilva/myroles)
My personal Ansible roles for daily Linux, Oracle and PostgreSQL administration. MIT licensed.

## Personal Lab

### [mklearn](https://github.com/iagobragadasilva/mklearn)
<img src="https://img.shields.io/badge/Status-Personal_learning_lab-6A737D?style=flat" alt="Status: personal learning lab" />

A small online-course platform I use as a DevOps playground. It is **not production infrastructure**: it is where I practice and document decisions.

- **GitOps:** Argo CD (app-of-apps) on K3s
- **CI:** GitHub Actions publishing images to GHCR
- **IaC:** OpenTofu (libvirt) + Ansible
- **App:** Go API and SvelteKit front end
- **Docs:** architecture decision records and guides

## Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=linux,kubernetes,docker,ansible,terraform,go,python,bash,postgres,svelte,grafana,prometheus,jenkins,githubactions&perline=7" alt="Technology icons: Linux, Kubernetes, Docker, Ansible, Terraform, Go, Python, Bash, PostgreSQL, Svelte, Grafana, Prometheus, Jenkins, GitHub Actions" />

</div>

| Area | Production at work | Personal lab |
| --- | --- | --- |
| **Linux** | Oracle Linux, RHEL (2,000+ servers) | |
| **Containers & orchestration** | K3s, Docker, Docker Compose, Traefik, cert-manager | Kubernetes, Argo CD |
| **Automation & IaC** | Ansible, AWX | OpenTofu / Terraform |
| **CI/CD** | Jenkins | GitHub Actions, GHCR |
| **Observability** | Checkmk, Prometheus, Grafana | |
| **Languages** | Go, Bash, Python, TypeScript (SvelteKit) | |
| **Databases** | Oracle (RMAN, Data Pump), PostgreSQL | |
| **Cloud** | Oracle Cloud Infrastructure (OCI) | AWS (studying) |
| **Identity & AI** | Keycloak SSO, RBAC, OAuth, MCP servers | |

## GitHub Statistics

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=iagobragadasilva&show_icons=true&theme=transparent&hide_border=true&rank_icon=github" alt="GitHub statistics card for iagobragadasilva" height="165" />
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=iagobragadasilva&layout=compact&theme=transparent&hide_border=true&langs_count=8" alt="Top languages card for iagobragadasilva" height="165" />

</div>

<sub>Most of my day-to-day commits go to private company repositories, so these cards show only part of my activity.</sub>

## Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-iagobragadasilva-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iagobragadasilva/)
[![Email](https://img.shields.io/badge/Email-iago.braga.581%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iago.braga.581@gmail.com)

</div>
