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

### 1. [ChatGPT Read Aloud Can Revert to Legacy Voices Only Until January 5: Setting Available on the Web Only](<https://joho-todai.com/en/chatgpt-voice-revert-january-5-deadline/>)

**Joho no Todai** · Article · Jan 02, 2027

ChatGPT’s Read Aloud voices began changing on a rolling basis from December 15. Switching back to the old voices requires the web settings, and users will automatically move to the new voices after January 5.

[Read article →](<https://joho-todai.com/en/chatgpt-voice-revert-january-5-deadline/>)

---

### 2. [Will the AI Bubble Pop in 2027?](<https://slashdot.org/story/26/12/31/0350209/will-the-ai-bubble-pop-in-2027>)

**Slashdot** · Opinion

"Are we in an AI bubble...? I would say unambiguously, yes." That's the opinion of the former chair of America's Securities and Exchange Commission (from 2021 to 2025) Gary Gensler, speaking earlier this month to Nobel Prize-winning economist Paul Krugman.

[Read article →](<https://slashdot.org/story/26/12/31/0350209/will-the-ai-bubble-pop-in-2027>)

---

### 3. [Torvalds Finds 22 Errors in 20 Linux Documentation Files With AI, Including Claims Wrong for 20 Years](<https://joho-todai.com/en/linux-ai-fact-check-22-errors-20-files/>)

**Joho no Todai** · News · Jan 02, 2027

An AI review commissioned by Linus Torvalds found 22 errors across 20 Linux kernel documentation files, including a 20-year-old claim that a limit of 2,048 was one million and sample code with reversed success and failure checks.

[Read article →](<https://joho-todai.com/en/linux-ai-fact-check-22-errors-20-files/>)

---

### 4. [Iran’s Internet Nearly Shut Down as Connectivity Falls to 8%: About Seven Months After a Record 88-Day Blackout Ended](<https://joho-todai.com/en/iran-internet-shutdown-8-percent-connectivity/>)

**Joho no Todai** · News · Jan 02, 2027

Iran’s internet connectivity fell to 8% of normal levels, NetBlocks confirmed on January 2, 2027, JST, coinciding with new U.S. and Israeli military attacks. The renewed shutdown comes about seven months after the end of 2026’s 88-day blackout, the world’s longest.

[Read article →](<https://joho-todai.com/en/iran-internet-shutdown-8-percent-connectivity/>)

---

### 5. [ChatGPT Desktop Can Read Files Outside the Work Folder Without Confirmation, Even With Full Access Disabled](<https://joho-todai.com/en/chatgpt-desktop-reads-files-outside-work-folder/>)

**Joho no Todai** · Opinion · Jan 02, 2027

Selecting a work folder in ChatGPT desktop does not prevent it from reading other files on the PC without confirmation: OpenAI’s sandbox intentionally permits broad reads while restricting writes. Users have also reported SSH private keys being read.

[Read article →](<https://joho-todai.com/en/chatgpt-desktop-reads-files-outside-work-folder/>)


---

Updated 2027-01-02 UTC · Refreshed daily through [DevFeed's public MCP](https://devfeed.tech/mcp).
