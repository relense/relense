# Hi, I'm Miguel 👋

Full-stack engineer with 8+ years shipping production web and mobile products in fintech, open banking and betting. Based in Portugal. I build end to end: API, mobile, web, and the boring parts that make them work in production.

## What I'm building: Politicando

[Politicando](https://www.politicando.pt) is a neutral, open-data site about Portuguese politics. It reads the news from dozens of outlets, links each article to the parties, deputies and proposals it mentions, and puts it next to what actually happened: how each party voted, what's on the agenda, what the President signed, election results since 1975, the State Budget and public contracts. The goal is to be fair to every voter: show the record, never take sides.

- **Stack:** TypeScript end to end. Fastify + Zod + Drizzle + PostgreSQL API, Next.js + TanStack Query frontend, Claude for summaries and matching.
- **Things I'm proud of:**
  - a news pipeline that groups articles from many outlets into stories and detects breaking ones as they happen;
  - imports from the parliament's open data (deputies, initiatives and votes back to the first legislature), the President's agenda, CNE election results and BASE public contracts;
  - a public JSON API with OpenAPI docs.
- **Studio:** an internal tool that runs the daily editorial routine on its own. It writes a 5-minute morning podcast with an AI voice, social posts, carousels and reel scripts from the previous day's news and votes, schedules them, and tracks what actually brings visits.
- Code: [backend](https://github.com/relense/politicando-backEnd) · [frontend](https://github.com/relense/politicando-frontEnd)

## Systems programming

I'm working through systems fundamentals from scratch, on the side, because I want to understand what the runtimes I use every day are doing.

- 🔧 [**mini-redis-c**](https://github.com/relense/mini-redis-c): a simplified Redis in C. Multi-threaded TCP server, RESP parser/encoder, thread-safe in-memory store, verified with AddressSanitizer.
- 📓 [**systems-programming-journey**](https://github.com/relense/systems-programming-journey): notes and exercises, C first, Rust next.

## Day to day

- **Frontend:** React, Next.js, React Native (Expo), TypeScript, TanStack Query, Tailwind
- **Backend:** Node.js, Fastify, GraphQL, REST, Prisma, Drizzle, PostgreSQL, MongoDB
- **Infra & tooling:** Docker, AWS, Azure, GitHub Actions, Jenkins

## Other projects

- 🦦 [**Otterbond**](https://otterbond.app): a budget and savings app for couples in Portugal, built around one daily number: what you can spend today until payday. Live on web and Android; I maintain it but no longer develop it full time. Node.js + GraphQL + Prisma API, Expo app, Astro site with 18 free calculators for Portugal (net salary, IRS, IMT, recibos verdes…).
- [**graphql-blog-api**](https://github.com/relense/graphql-blog-api): nested resolvers, DataLoader batching, query complexity limits.
- [**Influencer Markt**](https://github.com/relense/influencer-markt): brands ↔ influencers platform (Next.js, tRPC, Prisma, MySQL).
- **Cold Outreach Companion**: AI-assisted outreach tool ([UI](https://github.com/relense/companion-ui) · [API](https://github.com/relense/companion-api)).

## Get in touch

- 📫 miguelmofurtado@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/miguelmofurtado)
- 🗳️ [politicando.pt](https://www.politicando.pt)
