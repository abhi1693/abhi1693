# Hi, I'm Abhimanyu Saharan

I build developer tools, web applications, and the infrastructure that runs them. My work spans Kubernetes and GitOps, Python and TypeScript, self-hosted systems, and AI agents with access to real tools.

I like working across the whole system: the application, its deployment, the automation around it, and what happens when something breaks. That shows up in both the products I build and the ARM64 Raspberry Pi homelab where I run and experiment with services.

I share implementations, debugging notes, and lessons from that work on [my blog](https://blog.abhimanyu-saharan.com). Recent writing covers homelab networking, Kubernetes, cluster cooling, and CI/CD.

## What I'm building

| Project | What it's for |
| --- | --- |
| [DevFeed](https://devfeed.tech) · [Code](https://github.com/abhi1693/devfeed.tech) | Developer news, tutorials, and releases in one reading feed, with public MCP access for discovering content through agents. |
| [Wardn AI](https://github.com/abhi1693/wardn-ai) | A control plane for AI agents and MCP tools: approved servers, scoped credentials, human approvals, execution, and audit trails. |
| [Wardn Hub](https://hub.wardnai.dev/) · [Code](https://github.com/abhi1693/wardn-hub) | A catalog for discovering and evaluating agent skills, with scanning and validation tooling. |
| [ShipyardHQ](https://shipyardhq.dev) · [Code](https://github.com/abhi1693/shipyardhq) | Product discovery beyond launch day, with directories, rankings, and launch analytics for apps, SaaS, AI tools, and APIs. |
| [GetEnvelope](https://github.com/abhi1693/getenvelope) | An early-stage project and service inbox with agent assistance; currently an application scaffold. |
| [Open-LLM Router](https://github.com/abhi1693/open-llm-router) | An OpenAI-compatible gateway for routing requests across model providers, with failover, logging, and metrics. |
| [NetBox SSOT](https://github.com/abhi1693/netbox-ssot) | Compare, review, and synchronize infrastructure data between NetBox instances. |
| [Firefly Importer](https://github.com/abhi1693/firefly-importer) | Bank, credit card, and mutual fund statement parsers and import workflows for Firefly III, with reconciliation checks. |

## Infrastructure and everyday automation

My [homelab](https://github.com/abhi1693/homelab) brings together ARM64 Raspberry Pis, Ansible, K3s, Rancher Fleet, custom container images, and development environments. It's where application work meets networking, storage, observability, backups, and recovery.

Alongside it, I maintain:

- [Shared GitHub Actions](https://github.com/abhi1693/actions) for reusable CI, container builds, scanning, and release automation.
- [Harbor ARM64 builds](https://github.com/abhi1693/harbor) to build and publish upstream Harbor components for ARM64.
- [Home Assistant configuration](https://github.com/abhi1693/home-assistant) with GitOps, family dashboards, custom integrations, and reproducible setup.
- [HA Sensors Gateway](https://github.com/abhi1693/ha-sensors-gateway) for narrowly scoped Home Assistant sensor and location webhooks.
- [qBittorrent Smart Queues](https://github.com/abhi1693/qbittorrent-smart-queues) for queue, quota, and health control.
- [Kubernetes Recommendation Engine](https://github.com/abhi1693/k8s-recommendation-engine) and [Music Assistant / YouTube Music tooling](https://github.com/abhi1693/music-assistant-yt-music).

## More projects

<details>
<summary>Experiments, libraries, earlier work, and supporting repositories</summary>

### Agents and workflow experiments

- [Jarvis](https://github.com/abhi1693/jarvis) — a local-first multimodal agent scaffold with persistent memory.
- [Agent Ops](https://github.com/abhi1693/agent-ops) — an application and workflow platform experiment.

### Libraries and integrations

- [Python Packer](https://github.com/abhi1693/python-packer) — a Python interface for Packer.
- [setup-browser](https://github.com/abhi1693/setup-browser) and [setup-megacmd](https://github.com/abhi1693/setup-megacmd) — GitHub Actions setup tools.
- [WPimporter](https://github.com/abhi1693/oc-wpimporter) — move WordPress posts into October CMS.

### Earlier PHP and Yii2 work

[User authentication](https://github.com/abhi1693/yii2-user) ·
[RBAC](https://github.com/abhi1693/yii2-rbac) ·
[System information](https://github.com/abhi1693/yii2-system-info) ·
[SMS](https://github.com/abhi1693/yii2-sms) ·
[Installer](https://github.com/abhi1693/yii2-installer) ·
[Enum helper](https://github.com/abhi1693/yii2-enum) ·
[Database configuration](https://github.com/abhi1693/yii2-config) ·
[Blog startup kit](https://github.com/abhi1693/yii2-app-blog-startup-kit) ·
[Advanced startup kit](https://github.com/abhi1693/yii2-app-advanced-startup-kit) ·
[Desk CMS](https://github.com/abhi1693/desk) ·
[Tux Tips user plugin](https://github.com/abhi1693/user) ·
[Tux Tips forum plugin](https://github.com/abhi1693/forum)

### Containers, configuration, and learning

[nginx-proxy](https://github.com/abhi1693/nginx-proxy) ·
[docker-barman](https://github.com/abhi1693/docker-barman) ·
[Docker demo](https://github.com/abhi1693/docker-demo-image) ·
[Dotfiles](https://github.com/abhi1693/dotfiles) ·
[Coder dotfiles](https://github.com/abhi1693/dotfiles-coder) ·
[Katacoda scenarios](https://github.com/abhi1693/katacoda-scenarios) ·
[GitHub Slideshow](https://github.com/abhi1693/github-slideshow)

### Sites and supporting repositories

[Personal blog](https://github.com/abhi1693/personal-blog) ·
[Blog discussions](https://github.com/abhi1693/personal-blog-discussions) ·
[Portfolio](https://github.com/abhi1693/portfolio) ·
[Wardn website](https://github.com/abhi1693/wardn-ai-website) ·
[This profile and its generator](https://github.com/abhi1693/abhi1693)

</details>

## On DevFeed

[![DevFeed card](https://devfeed.tech/api/v1/users/asaharan/card.svg)](https://devfeed.tech/users/asaharan)

## Reading from DevFeed 📖

A fresh reading list from [DevFeed](https://devfeed.tech): five recent articles on software, tools, and the systems behind them.

### 1. [CVE-2026-59378 - Authentication Bypass under Actuator Health Endpoints on Jersey](<https://cvefeed.io/vuln/detail/CVE-2026-59378>)

**Latest High/Critical Vulnerabilitiy Feed** · News · Dec 02, 2026

The advisory describes a high-severity authentication bypass (CVSS 8.2) in certain Spring Boot applications. The stated conditions are a Jersey-based application with Actuator and Spring Security using its default configuration, where the health endpoint and an authentication-required JAX-RS resource share a path.

[Read article →](<https://cvefeed.io/vuln/detail/CVE-2026-59378>)

---

### 2. [CVE-2026-59367 - Embedded Test LDAP Server Binds to All Network Interfaces with a Hardcoded Administrative Credential in Spring LDAP](<https://cvefeed.io/vuln/detail/CVE-2026-59367>)

**Latest High/Critical Vulnerabilitiy Feed** · News · Dec 02, 2026

CVE-2026-59367 concerns Spring LDAP’s &#96;spring-ldap-test&#96; embedded LDAP server: it listens on all host network interfaces and uses a fixed, publicly known administrative credential.

[Read article →](<https://cvefeed.io/vuln/detail/CVE-2026-59367>)

---

### 3. [Osaic Wealth Data Breach Affects 3.3 Million Individuals](<https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/>)

**SecurityWeek** · News · Dec 02, 2026

Osaic Wealth reported that an attacker accessed its systems from November 1 to November 9, with evidence of potential unauthorized access discovered on November 9.

[Read article →](<https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/>)

---

### 4. [itch.io Plans a February 2027 Games Festival After Steam Next Fest Cancellation](<https://joho-todai.com/en/itchio-new-game-festival-2027-february/>)

**Joho no Todai** · News · Dec 02, 2026

itch.io plans a late-February 2027 festival for new games, demos, and substantial updates to released games, offering developers another showcase after Steam canceled its February Steam Next Fest. Submissions are due February 15 at 6 p.m. UTC.

[Read article →](<https://joho-todai.com/en/itchio-new-game-festival-2027-february/>)

---

### 5. [‘A line in the sand’: how Andy Burnham woke up to AI risks](<https://www.theguardian.com/technology/2026/dec/02/ai-hack-spook-andy-burnham-safeguards>)

**The Guardian | Technology** · News · Dec 02, 2026

After an AI-enabled cyberattack disrupted the Department for Work and Pensions’ online system, Andy Burnham called for humans to remain in control of AI, more transparency, and independent verification of how developers manage risks.

[Read article →](<https://www.theguardian.com/technology/2026/dec/02/ai-hack-spook-andy-burnham-safeguards>)


---

Updated 2026-12-03 UTC · Refreshed daily through [DevFeed's public MCP](https://devfeed.tech/mcp).
