[![Shayan M Hussain — On-chain state. In-flight requests. Animated traffic passes the limiter while excess requests receive 429.](./request-path.gif)](https://shayan.jointops.dev)

# On-chain state. In-flight requests.

I’m **Shayan M Hussain**, a backend architect building infrastructure and developer tools for Node.js, Bun, and Solana.

📍 **Karachi** · 🌍 **Remote, worldwide** · 📦 **[JointOps](https://github.com/JointOps)**

**[🌐 Enter the portfolio ↗](https://shayan.jointops.dev)** · [✉️ Email](mailto:shayanhussain48@gmail.com) · [🔗 LinkedIn](https://www.linkedin.com/in/shayanhussainsb)

---

## ⚡ A request walks into a server.

Too many arrive. Something needs limiting. A deployment starts while work is still in flight.

That’s where I tend to build.

| Along the route | What I built | Take it apart |
| :--- | :--- | :--- |
| **01 · Who gets in?** | **🛡️ hitlimit** — rate limiting for Node.js and Bun. Six frameworks, eight storage backends, zero core dependencies. | [Website](https://hitlimit.jointops.dev) · [Source](https://github.com/JointOps/hitlimit-monorepo) · [Flood the limiter](https://shayan.jointops.dev/#all-hitlimit) |
| **02 · Where does it go?** | **⚡ bunWay** — the Express API on Bun. Familiar `(req, res, next)`, with 26 middleware built in. | [Website](https://bunway.jointops.dev) · [Source](https://github.com/JointOps/bunway) · [Peel off the middleware](https://shayan.jointops.dev/#all-bunway) |
| **03 · What survives a deploy?** | **🔌 kaput** — graceful shutdown. Stop admitting traffic, finish in-flight requests, close resources in order. One import. | [Website](https://kaput-website.vercel.app) · [Source](https://github.com/JointOps/kaput) · [Send SIGTERM](https://shayan.jointops.dev/#all-kaput) |

The demos run the actual packages in your browser. Go ahead. Be unreasonable.

## ⛓️ Before the request, there was a chain.

My Solana work started with NFT communities and grew into the infrastructure behind games: smart contracts, compressed state, indexers, and APIs.

At **Honeycomb Protocol**, I worked on game infrastructure and compressed on-chain state, and built the generator that turns **one GraphQL schema into SDKs for JavaScript, Unity, Unreal Engine, and Godot**.

At **GameShift**, I worked on NestJS aggregation services, indexers, WebSockets, and in-game payment APIs.

<details>
<summary><b>🧱 Follow the earlier blocks</b></summary>

Work for **Sol Patrol, The Fracture, BONK, and Mad Lads** spanned Anchor/Rust smart contracts, with GraphQL, Node.js, and React around them. Later work reached into Rust, gRPC, and digital asset tooling.

Along the way: **Sandstorm 2023 winner**, **Grizzlython third place**, and **Civic Hackathon winner**.

[Follow the journey on the portfolio →](https://shayan.jointops.dev)

</details>

## 🧪 Beyond the server

**[📜 Scroller](https://shayanhussainsb.github.io/scroller/)** lets you read with your hands free. Adjustable speed, per-site memory, Chrome and Firefox. Sometimes the bottleneck is your thumb. [Source](https://github.com/ShayanHussainSB/scroller)

**[🎯 jhunt](https://shayanhussainsb.github.io/jhunt/)** is a free, open-source job search dashboard that runs on your own computer. It finds jobs, scores your fit honestly, tailors ATS resumes and tracks every application. No auto-apply. [Source](https://github.com/ShayanHussainSB/jhunt)

**[🚀 Mission Vigil](https://mission-vigil.vercel.app)**: wake a sleeping Mars base and keep it alive in your browser, with real NASA data. Built with team JointOps for the NASA Space Apps Challenge 2026. Chapter 1 of 6 is playable; the rest is building. [Source](https://github.com/JointOps/mission-vigil)

**🟢 Live early · private repositories**

- **[🎟️ Usher](https://usher-five.vercel.app)**: cinema management and ticketing, designed to prevent two counters from selling the same seat. Phase 1 is live; sales, gates and food are building.
- **[⛏️ Quarry](https://quarrystudio.us)**: lead intelligence with evidence behind every score. Invite-only alpha.

The portfolio includes interactive models of their rules.

**🚧 Building · private repositories**

- **🤝 Sathi**: connects people in Karachi with verified nearby workers for errands and skilled services.
- **♟️ Kinged**: a multi-variant checkers and draughts platform, with one Rust rules engine running natively and in WebAssembly.
- **🏠 homesight**: a home network manager that lists every device on your network. Rust agent, Svelte dashboard.

[See every project, including the interactive models →](https://shayan.jointops.dev/#all)

## 🛠️ Tools of the trade

**🔧 TypeScript · Node.js · Bun · NestJS · GraphQL · WebSockets**<br>
**🦀 Rust · Anchor · Solana · gRPC**<br>
**🗄️ PostgreSQL · Redis**

<details>
<summary><b>🗝️ There is a less conventional way to read my portfolio.</b></summary>

Open [shayan.jointops.dev](https://shayan.jointops.dev), press the backtick key, and enter this in the site’s terminal:

```sh
ssh guest@shayan
```

Answer `yes`. Then:

```sh
ls -a
cat about.txt
```

You are now browsing the portfolio as a filesystem. `help` lists the commands. The hidden file has an agenda.

The browser console and response headers have things to say, too.

</details>

---

**Every system I’ve built started as somebody’s request. Send me yours.**

[✉️ Write to me →](mailto:shayanhussain48@gmail.com) · [🌐 Explore the portfolio →](https://shayan.jointops.dev)

<details>
<summary><b>🔌 Send SIGTERM</b></summary>

Six requests in flight. One shutdown signal. Watch the work finish.

![Illustrated graceful shutdown: admission closes, six requests finish, HTTP, workers, cache and database close in order, then exit 0.](./shutdown.gif)

[Try the working kaput demo →](https://shayan.jointops.dev/#all-kaput)

</details>
