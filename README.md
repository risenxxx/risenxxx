<div align="center">
  <h1>Evgenii Zakharov · risen</h1>
  <h3>Full-Stack &amp; Platform Engineer</h3>
  <p>
    At work I build the whole path — the interface, the services behind it, and the cluster they run on — and keep all of it in code.<br/>
    In my own time I make free, open source apps for Windows and macOS.
  </p>
  <p>
    <a href="https://risen.dev">Website</a> • <a href="https://www.linkedin.com/in/risenx">LinkedIn</a> • <a href="https://t.me/risenx">Telegram</a> • <a href="mailto:to@risen.dev">to@risen.dev</a>
  </p>
  <p>
    <a href="https://github.com/sponsors/risenxxx"><img src="https://img.shields.io/badge/Sponsor-my_free_apps-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor my free apps"></a>
  </p>
  <p>
    <sub><b>Open to Senior Full-Stack and Platform / DevOps roles</b> — remote (contractor or EOR), or hybrid in Yerevan</sub>
    <br/>
    <sub>Previously: X5 Group (food.ru, ~7.5M MAU) · SberEducation · Haiku Dev</sub>
  </p>
</div>

---

## Free apps

Free and open source, and I want them to stay that way: no paid tier, no ads, no features held back for a subscription. If one of them saves you time, [sponsoring](https://github.com/sponsors/risenxxx) is what lets me give them more of mine.

### [Frame Player](https://github.com/risenxxx/frame-player): video player for Windows and macOS
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Tauri](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white) ![Svelte](https://img.shields.io/badge/Svelte_5-FF3E00?style=flat-square&logo=svelte&logoColor=white) ![libmpv](https://img.shields.io/badge/libmpv-691F63?style=flat-square) ![Stars](https://img.shields.io/github/stars/risenxxx/frame-player?style=flat-square&label=stars)

335 commits and 133 releases since August 2026.

- **Casts to the TV untouched:** a 4K HEVC HDR file with Dolby audio goes to the television as-is, over Google Cast or DLNA, while the window stays a working remote. A copy is made only when the set can't take the original, and even then the video is stream-copied.
- **Torrents play while they download:** piece priority follows the playhead, the seekbar shades what has arrived, and the next episode is prefetched.
- **Watch together:** playback stays in sync between people in different places.
- **A real interface over mpv:** mpv renders into a native view behind a transparent webview, with the UI composited on top as HTML. On macOS that meant patching libmpv, which had no `--wid` support.
- **Measured, not assumed:** seek previews land on the exact frame (naive keyframe mapping showed the wrong scene 60% of the time), and audio and subtitle choices are re-found in the next episode by language and codec, never by track index.

[Download](https://github.com/risenxxx/frame-player/releases/latest) • [How it's built](https://github.com/risenxxx/frame-player/tree/main/docs)

### Small tools

- **[dubsync](https://github.com/risenxxx/dubsync)**: moves a dubbed audio track from one copy of a film onto a better-quality copy, aligned with GCC-PHAT segment by segment to ~50 ms. Every match carries a confidence score, so a bad one is reported instead of shipped. Windows, macOS and Linux, GUI and CLI.
- **[DeskVolt](https://github.com/risenxxx/DeskVolt)**: a battery widget for wireless peripherals from six vendors (Logitech HID++ 2.0, SteelSeries, Corsair, HyperX, DualSense) over reverse-engineered HID protocols. Native Win32 with Direct2D, under 10 MB resident.
- **[LangLock](https://github.com/risenxxx/LangLock)**: switches input language with Caps Lock by asking the window directly instead of emulating keystrokes, so games' anti-cheat and fast typing don't trip over it.

### Libraries

- **[nestjs-zod](https://www.npmjs.com/package/nestjs-zod)**: original author. ~8M downloads/month; one schema serves validation, types and API docs. Transferred to another maintainer in 2024.
- **[craco-alias](https://github.com/risenxxx/craco-alias)**: author. Webpack and Jest aliases for Create React App, ~100K downloads/month.
- **[eslint-kit](https://github.com/eslint-kit/eslint-kit)**: author. A preset-based ESLint config, now obsolete since Biome. It was the right answer while ESLint was the only option.

---

## Engineering

### How I work

- **Infrastructure is a repository.** Machines, clusters, deploys, dashboards and alerts are declared and reconciled by GitOps. Nothing in production is changed by hand.
- **Broken states shouldn't compile.** Typed contracts from the database to the UI, validation at every boundary, and enough metrics to know something is wrong before a user reports it.
- **The interface gets the same bar as the backend.** States, motion, accessibility and the exact frame under the cursor are designed and measured, not left to whatever a generator outputs.
- **Agents type, I specify.** Requirements, constraints and failing tests come first. Nothing ships until edge cases, security and performance bars pass.

### Stack

| Domain | Technologies |
| :--- | :--- |
| **Platform** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Talos Linux](https://img.shields.io/badge/Talos_Linux-FF6F00?style=flat-square&logo=linux&logoColor=white) ![Pulumi](https://img.shields.io/badge/Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-623CE4?style=flat-square&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![FluxCD](https://img.shields.io/badge/Flux-330099?style=flat-square&logo=flux&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **Backend** | ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black) ![NATS](https://img.shields.io/badge/NATS-27AAE1?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) ![Temporal](https://img.shields.io/badge/Temporal-1f2023?style=flat-square&logo=temporal&logoColor=white) |
| **Frontend** | ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white) |
| **Desktop** | ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Tauri](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white) |

### Tolkly: a support chat for websites where an AI answers first and never makes an answer up
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-316192?style=flat-square&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

Built alone, from the widget to the cluster.

- **Answers carry their proof:** every claim links to the page it came from and quotes the line behind it, and the quote is checked by code, not by the model. On twenty questions about GrowthBook's docs it got all 15 they cover right and declined all 5 they don't.
- **Knows when to hand off:** what the site's rules don't cover goes to a person, in the inbox or the team's Telegram, with the order number already attached. The handoff classifier makes the right call in 92 of 94 cases across 4 businesses and 5 languages.
- **Fits any site:** the widget reads the site's colours, font and corners by itself, without a headless browser. The launcher is 8.8 KB of Web Components, and the chat loads only when opened.
- **A flood, handled in a day:** an L7 flood hit the app at ~4M requests a minute. Within a day the pages moved to Cloudflare's edge, the node started accepting traffic only from Cloudflare, rate limits went in per request class, and a watcher in the cluster now puts flooding networks under a challenge on its own. Normal origin load fell from 4.4 to 0.4 requests a second.

Talos on Hetzner via Pulumi, Flux GitOps, CloudNativePG, one Postgres instead of Postgres plus Redis, a queue and a vector database.

[tolkly.io](https://tolkly.io) • *Private repository — happy to walk through it on a call.*

### Gift Fight: real-time PvP Telegram game, and four generations of its cluster
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![Temporal](https://img.shields.io/badge/Temporal-1f2023?style=flat-square&logo=temporal&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)

Built with a business partner. Launched to ~1,500 players and closed on funnel data: free channels were bringing in players who didn't pay.

- **Provably fair, not "trust us":** HMAC over a server seed committed before the round and a client seed the player controls. The commitment is published first and the seed revealed after, so anyone can recompute the outcome.
- **Rounds survive a deploy:** each game lives in a Temporal workflow, not in a server's memory. p95 state-sync latency was 120 ms in load tests with 300 concurrent sessions.
- **Money is idempotent:** TON and Telegram Stars payments go through transfer and settlement services that are separate from gameplay.

| Cluster generation | Why it changed |
| :--- | :--- |
| Ansible roles + kubeadm on VPS | the hosts had no API and no Terraform provider |
| Terraform + Talos on DigitalOcean | an API arrived, but values like registry credentials were awkward to build |
| Terragrunt | brought in for templating, and turned into nesting nobody could follow |
| Pulumi + Talos + Flux | everything in code, no generated config |

Bare metal and cloud in one cluster. Secrets come from Infisical through External Secrets and never live in the repo. Cloudflare and DragonflyDB sit at the edge. Releases and rollbacks take under 3 minutes.

[Infrastructure](https://github.com/gift-fight/gift-fight-infra) • [Codebase](https://github.com/gift-fight/gift-fight)
