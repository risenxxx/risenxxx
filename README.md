<div align="center">
  <h1>Evgenii Zakharov · risen</h1>
  <h3>Full-Stack Product Engineer</h3>
  <p>
    I take software from an idea to people using it: the interface, the services behind it and the infrastructure it runs on.<br/>
    TypeScript, React and Node.js at work. Free, open source desktop apps in my own time.
  </p>
  <p>
    <a href="https://risen.dev">Website</a> • <a href="https://www.linkedin.com/in/risenx">LinkedIn</a> • <a href="https://t.me/risenx">Telegram</a> • <a href="mailto:to@risen.dev">to@risen.dev</a>
  </p>
  <p>
    <a href="https://github.com/sponsors/risenxxx"><img src="https://img.shields.io/badge/Sponsor-my_free_apps-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor my free apps"></a>
  </p>
  <p>
    <sub><b>Open to Senior Product and Full-Stack Engineer roles</b>: remote (contractor or EOR), or hybrid in Yerevan</sub>
    <br/>
    <sub>Previously: X5 Group (UGC platform, 7.5M monthly users) · SberEducation</sub>
  </p>
</div>

<table align="center">
  <tr>
    <td align="center" width="280"><h3>3,000+</h3>people use<br/><a href="https://frameplayer.app">Frame Player</a><br/><br/></td>
    <td align="center" width="280"><h3>7.4M</h3>downloads a month for<br/><a href="https://www.npmjs.com/package/nestjs-zod">nestjs-zod</a>, which I created<br/><br/></td>
    <td align="center" width="280"><h3>92 of 94</h3>right calls on when to hand a chat<br/>to a person, in <a href="https://tolkly.io">Tolkly</a> evals<br/><br/></td>
  </tr>
</table>

---

## Projects

### [Frame Player](https://github.com/frameplayer/frame-player): a free video player for Windows and macOS
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![Svelte](https://img.shields.io/badge/Svelte_5-FF3E00?style=flat-square&logo=svelte&logoColor=white) ![libmpv](https://img.shields.io/badge/libmpv-691F63?style=flat-square) ![Stars](https://img.shields.io/github/stars/frameplayer/frame-player?style=flat-square&label=stars) ![Latest release](https://img.shields.io/github/v/release/frameplayer/frame-player?include_prereleases&style=flat-square&label=release)

3,000+ users. 1,600+ commits and 180+ releases since August 2026.

- **Version 2 is native, now in beta:** the interface no longer runs in a web view. 4K fullscreen on Windows takes 5.1% of one core instead of 15.9%, on macOS 36.5% instead of 50.3% ([benchmarks](https://github.com/frameplayer/frame-player/blob/main/docs/benchmarks.md)).
- **Casts to the TV untouched:** a 4K HDR file goes to the television as it is over Google Cast or DLNA, and the window becomes the remote. It is converted only when the TV can't play the original.
- **Torrents play while they download**, and the next episode is fetched ahead.
- **Watch together:** playback stays in sync between people in different places.
- **The exact frame under the cursor:** the usual keyframe shortcut showed the wrong scene 60% of the time.
- **Users are heard:** bugs and ideas can be sent from the player itself, without a GitHub account.

[Website](https://frameplayer.app) • [Download](https://github.com/frameplayer/frame-player/releases/latest) • [How it's built](https://github.com/frameplayer/frame-player/tree/main/docs) • [Write-up (RU)](https://habr.com/ru/articles/1089272/)

### [Tolkly](https://tolkly.io): a support chat where an AI answers first and shows its sources
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-316192?style=flat-square&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

Built alone, from the widget to the cluster.

- **Answers carry their proof:** every claim links to its page and quotes the line behind it, and code checks the quote, not the model. On twenty questions about GrowthBook's docs it got all 15 they cover right and declined all 5 they don't.
- **Knows when to hand off:** the right call in 92 of 94 cases across 4 businesses and 5 languages. The keyword rules it replaced managed 33 of 51.
- **Fast:** median response time went from 1,100 to 617 ms.
- **Fits any site:** the widget takes the site's colors, font and corners. The launcher is 8.8 KB.

*Private repository, happy to walk through it on a call.*

### [Gift Fight](https://github.com/gift-fight/gift-fight): a real-time PvP game in Telegram
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Temporal](https://img.shields.io/badge/Temporal-1f2023?style=flat-square&logo=temporal&logoColor=white) ![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)

Built with a business partner, launched to ~1,500 players, closed on funnel data: free channels were bringing in players who didn't pay.

- **Rounds survive a deploy:** each game lives in a Temporal workflow. p95 state sync was 120 ms in load tests with 300 concurrent sessions.
- **Provably fair:** the server seed is committed before the round and revealed after, so anyone can recompute the outcome.
- **Money is idempotent:** TON and Telegram Stars payments settle in services separate from gameplay.

[Codebase](https://github.com/gift-fight/gift-fight) • [Infrastructure](https://github.com/gift-fight/gift-fight-infra), four generations of it, from kubeadm on VPS to Pulumi, Talos and Flux

### Libraries

- **[nestjs-zod](https://github.com/BenLorantfy/nestjs-zod)**: original author. 7.4M downloads a month. One schema serves validation, types and API docs. Handed to a new maintainer in 2024.
- **[craco-alias](https://github.com/risenxxx/craco-alias)**: author. Webpack and Jest aliases for Create React App, ~100K downloads a month.

### Small tools

- **[dubsync](https://github.com/risenxxx/dubsync)**: moves a dubbed audio track onto a better-quality copy of a film, aligned to ~50 ms. A bad match is reported, not shipped.
- **[DeskVolt](https://github.com/risenxxx/DeskVolt)**: battery levels for wireless peripherals from six vendors, under 10 MB of memory.
- **[LangLock](https://github.com/risenxxx/LangLock)**: switches input language with Caps Lock without emulating keystrokes.

---

## How I work

- **Data decides what's next.** Funnels, evals and benchmarks come before opinions, including the decision to close a project.
- **The interface gets the same bar as the backend.** States, motion and accessibility are designed and measured.
- **Broken states shouldn't compile.** Typed contracts from the database to the UI, validation at every boundary.
- **Agents type, I specify.** Requirements, constraints and tests come first. Nothing ships until edge cases, security and performance pass.

| Area | Tools |
| :--- | :--- |
| **Frontend** | TypeScript, React, Next.js, Svelte, Tailwind |
| **Backend** | Node.js, NestJS, Hono, Bun, Temporal, .NET |
| **Data** | PostgreSQL, Redis, ClickHouse, RabbitMQ, NATS |
| **AI** | RAG, LLM evals, structured outputs, MCP |
| **Platform** | Kubernetes, Talos, Pulumi, FluxCD, Cloudflare, Prometheus, Grafana |
| **Desktop** | Rust, libmpv |
