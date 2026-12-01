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

### 1. [A Week of Symfony #1039 (November 23–29, 2026)](<https://symfony.com/blog/a-week-of-symfony-1039-november-23-29-2026>)

**Symfony** · Release · Nov 29, 2026

Symfony 8.2.0 reached stable release this week, alongside maintenance updates for Symfony 5.4, 6.4, 7.4 and 8.1, plus Twig 3.31.0, Twig 4.0.0-beta1 and Symfony UX 3.8.

[Read article →](<https://symfony.com/blog/a-week-of-symfony-1039-november-23-29-2026>)

---

### 2. [Hackers Got Into the Air Force Cloud Computing System but Critical Parts Not Impacted](<https://www.securityweek.com/hackers-got-into-the-air-force-cloud-computing-system-but-critical-parts-not-impacted/>)

**SecurityWeek** · News · Nov 29, 2026

A person familiar with the incident said hackers infiltrated the Air Force’s Cloud One platform in early 2026, but the breach did not affect mission critical or classified systems.

[Read article →](<https://www.securityweek.com/hackers-got-into-the-air-force-cloud-computing-system-but-critical-parts-not-impacted/>)

---

### 3. [New in Symfony 8.2: Misc Changes (Part 1)](<https://symfony.com/blog/new-in-symfony-8-2-misc-changes-part-1>)

**Symfony** · Release · Nov 29, 2026

Symfony 8.2 adds practical APIs and configuration across several components. PropertyAccess can read wildcard paths across iterable values when wildcard reads are enabled; results gain a nesting level per wildcard and do not preserve keys, and wildcard writes throw.

[Read article →](<https://symfony.com/blog/new-in-symfony-8-2-misc-changes-part-1>)

---

### 4. [More Cyberattacks. But Will They Force Us To Better Secure Our Systems?](<https://it.slashdot.org/story/26/11/28/2321253/more-cyberattacks-but-will-they-force-us-to-better-secure-our-systems>)

**Slashdot** · Opinion

The excerpt reports recent cyberattacks affecting U.S. agencies, the UK's pension and benefit systems, SAP, College Board tools, and 1Password; some officials and College Board attributed a possible role to AI, though the attacks' organization remains unclear.

[Read article →](<https://it.slashdot.org/story/26/11/28/2321253/more-cyberattacks-but-will-they-force-us-to-better-secure-our-systems>)

---

### 5. [ESP32 DevKit Becomes Retro-Style Desk Gadget](<https://hackaday.com/2026/11/28/esp32-devkit-becomes-retro-style-desk-gadget/>)

**Hackaday** · Article · Nov 29, 2026

Phosphor turns a Waveshare ESP32-S3-Touch-LCD-3.49 dev board into a retro-styled desk gadget. It uses the board’s 640×172 touchscreen, buttons and accelerometer for a clock, timer, weather display, internet radio and games; in blackjack, a knock on the desk triggers a hit-or-sit choice.

[Read article →](<https://hackaday.com/2026/11/28/esp32-devkit-becomes-retro-style-desk-gadget/>)


---

Updated 2026-12-01 UTC · Refreshed daily through [DevFeed's public MCP](https://devfeed.tech/mcp).
