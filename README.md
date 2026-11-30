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

### 1. [More Cyberattacks. But Will They Force Us To Better Secure Our Systems?](<https://it.slashdot.org/story/26/11/28/2321253/more-cyberattacks-but-will-they-force-us-to-better-secure-our-systems>)

**Slashdot** · Opinion

The excerpt reports recent cyberattacks affecting U.S. agencies, the UK's pension and benefit systems, SAP, College Board tools, and 1Password; some officials and College Board attributed a possible role to AI, though the attacks' organization remains unclear.

[Read article →](<https://it.slashdot.org/story/26/11/28/2321253/more-cyberattacks-but-will-they-force-us-to-better-secure-our-systems>)

---

### 2. [How to debug MCP server connection failures in Claude Code](<https://nirmata.com/2026/11/30/how-to-debug-mcp-server-connection-failures-in-claude-code/>)

**Nirmata** · Tutorial

Start with &#96;claude mcp list&#96; and &#96;claude mcp get &#96; to identify a failed server and inspect its Issue detail; a generic Connection error may require the debug log because the status omits details.

[Read article →](<https://nirmata.com/2026/11/30/how-to-debug-mcp-server-connection-failures-in-claude-code/>)

---

### 3. [AI Enthusiast Replaces Linux With a Fast 24KB Assembly OS That Boots In 74 Milliseconds](<https://tech.slashdot.org/story/26/11/28/2121225/ai-enthusiast-replaces-linux-with-a-fast-24kb-assembly-os-that-boots-in-74-milliseconds>)

**Slashdot** · News

Alexey Fateev’s 24 KB bare-metal OS, written in assembly without Linux, Windows, C, Rust, or libc, boots in a reported 74 milliseconds and runs Qwen3-0.6B Q8&#95;0, a 649 MB model. The excerpt reports inference up to 54% faster, though it gives no benchmark conditions.

[Read article →](<https://tech.slashdot.org/story/26/11/28/2121225/ai-enthusiast-replaces-linux-with-a-fast-24kb-assembly-os-that-boots-in-74-milliseconds>)

---

### 4. [FARTing Packets Over the Mountains with LinHT SDR](<https://hackaday.com/2026/11/28/farting-packets-over-the-mountains-with-linht-sdr/>)

**Hackaday** · News · Nov 28, 2026

FART is a TCP/IP packet networking protocol that makes the LinHT handheld SDR’s SX1255 modem appear to a laptop as a USB network adapter, letting standard networking software run over the 70cm amateur band.

[Read article →](<https://hackaday.com/2026/11/28/farting-packets-over-the-mountains-with-linht-sdr/>)

---

### 5. [FreeBSD 15.2-RC1 Brings Last Minute Fixes](<https://www.phoronix.com/news/FreeBSD-15.2-RC1>)

**Phoronix** · Release · Nov 28, 2026

FreeBSD 15.2-RC1, the only planned release candidate, includes fixes for EC2 booting on the largest Intel bare-metal instances by enabling IOMMU interrupt remapping, along with sound, USB MIDI, TCP, OpenZFS, ACPI, and arm64 loader fixes. The DVD image now uses the release package set.

[Read article →](<https://www.phoronix.com/news/FreeBSD-15.2-RC1>)


---

Updated 2026-11-30 UTC · Refreshed daily through [DevFeed's public MCP](https://devfeed.tech/mcp).
