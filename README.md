<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Gagan S Goraya, software architect and founder. AI agents, e-commerce, blockchain infrastructure." src="assets/banner-light.svg" width="100%">
</picture>
</p>
 
I'm a software architect with nearly 20 years of experience. I take products from idea to live: the architecture, the build, the infrastructure and the launch. My work runs from order flow auctions on Ethereum to AI agents that act inside online stores, neural networks that race each other, and hardware-isolated computing.
 
**Open to remote architect and principal engineer roles.** Based in Chandigarh, India. I work Asian, European or New York hours.
 
[Email](mailto:gsgoraya@gmail.com) · [Website](https://gagangoraya.com) · [LinkedIn](https://www.linkedin.com/in/gagan-goraya) · [X](https://x.com/GaganSGoraya) · [Telegram](https://t.me/gagan_s_goraya)
 
## Building now
 
### [Skufloor](https://skufloor.com): see it before you buy it
**Co-founder and sole developer.** One ordinary product photo becomes a live preview that shoppers can personalise, with no 3D model.
 
- Text, logos and artwork follow the product's shape and light, in print, embroidery and metallic foil finishes.
- Every order produces a print-ready file for each print area.
- Prices are calculated on the server and signed into the cart, so they can't be edited in the browser.
- Merchants on the Growth plan and up can set up products by describing them to Claude, ChatGPT or Grok.
- Live at [skufloor.com](https://skufloor.com).
 
### [Agentmatica](https://agentmatica.com): an AI agent that does the work
**Co-founder and lead architect.** It answers from a store's own pages with citations, builds carts, tracks orders and hands over to a person when it should.
 
```mermaid
flowchart LR
    A[Shopper asks] --> B[Work out intent]
    B --> C{Next step?}
    C -- needs data --> D[MCP tools: catalogue, cart, orders]
    D --> C
    C -- ready --> E[Answer with citations]
    C -- unsure --> F[Hand over to a person]
```
 
- A model-agnostic agent loop with several tool calls per turn, and automatic failover between model providers.
- MCP integrations for Shopify and WooCommerce, with handover to Slack, Zendesk and Telegram.
- Grounded retrieval on PostgreSQL with pgvector and row-level security.
- Its own evals: a second AI model checks real replies against the store's website, and a human reviews every flag.
 
### [NeuroPrix](https://neuroprix.com): neural networks that learn to race
**Founder and sole engineer.** Players train an AI driver in the browser, then race it on a circuit it has never seen. That's the banner above: the yellow lines are how a driver senses the edges of the track and the car ahead.
 
- Reinforcement learning environment with a PPO baseline, seeded tracks and configurable rewards.
- Drivers make 15 decisions a second from ray distances, sight lines, yaw rate and sideslip.
- Open-source [PyTorch SDK](https://github.com/NeuroPrix/neuroprix-sdk), plus runners that let players train on their own machines.
- Live streamed races with time trials, pit stops and replays. [Watch my driver lose by 0.01 seconds](https://www.youtube.com/watch?v=UgDuZZa65cw).
 
## Also built
 
| Product | What it does | Role |
| --- | --- | --- |
| [Teeify](https://teeify.xyz) | Working prototype: confidential computing for AI agents on AWS Nitro Enclaves. Rust egress proxy that ends TLS inside the enclave, reproducible Nix builds, and proofs anyone can check | Founder and lead architect |
| [HiveSense](https://hivesense.co) | Renders a real Shopify storefront, finds where it loses sales, and ranks the fixes by recoverable revenue | Co-founder and lead architect |
| [Smart Checkout Widgets](https://smartcheckoutwidgets.com) | Checkout rules and thank-you page widgets for every Shopify plan | Co-founder |
| [Cart Rocket](https://cartrocket.dev) | Links that fill the cart, apply the discount and go straight to checkout | Co-founder |
| [TB Bundles](https://thoughtbulb.dev/smart-bundles) | Bundles, quantity breaks and gifts, applied as one discount | Co-founder |
 
## Where I've worked
 
**Merkle.io, blockchain developer** · December 2024 to February 2026<br>
Joined an existing order flow auction system, written in Go, to maintain it, improve it and add features, including work on the Servo bidder. Across the whole team, the system handled more than 15 million transactions a day. When Blink acquired the business, I led the transfer. Also built the Fiber L1 iOS trading app on my own, with a full trading interface and a real-time trade index.
 
**Arctic Grey, solutions architect** · June to December 2024<br>
Go-to architect for 15 to 20 developers across several teams, designing enterprise storefronts on Shopify Hydrogen, React and Remix.
 
**Lab0324 / Aikido, senior full-stack developer** · January 2022 to June 2024<br>
Built smart contracts and the front end for an Ethereum product that paid open-source developers, including ERC-4337 account abstraction and gasless transactions.
 
<details>
<summary><b>Before that: a decade of WordPress products</b></summary>
<br>
 
- **Oxygen Builder**, senior developer, 2015 to 2019
- **WPMU DEV**, developer, 2014 to 2015
- **OxyPlugins, OxyExtras, BetterWP, DailyWP and DailyTabs**, co-founder
- **Nimbufy**, founder
 
</details>
 
## What I work with
 
| Area | Tools |
| --- | --- |
| **Languages** | TypeScript and JavaScript, Go (4+), Solidity (4+), Rust (2+), Python, PHP |
| **Front end** | React, Remix, Shopify Hydrogen |
| **AI** | MCP, multi-step agents, RAG, evals, PyTorch, PPO |
| **Blockchain** | Order flow auctions, MEV, EVM internals, Reth and Geth, ERC-4337 |
| **Confidential computing** | AWS Nitro Enclaves, remote attestation, KMS key sealing, reproducible Nix builds |
| **E-commerce** | Shopify apps, WooCommerce, checkout and pricing |
| **Infrastructure** | AWS CDK, PostgreSQL, pgvector, Redis, Docker |
 
## How I work
 
I direct AI coding agents and own what they can't: how the pieces fit together, anything that touches money or customer data, and the final yes before it goes live.
 
**Hiring, or have something hard to build?** [Email me](mailto:gsgoraya@gmail.com) or [message me on LinkedIn](https://www.linkedin.com/in/gagan-goraya).
 
