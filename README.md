# Mateusz Nowak

I'm a backend engineer and software architect who likes building products end to end: from the idea and
the architecture decisions to production and what happens after.

In 2026 I was a Staff backend engineer at a company where coding agents wrote all of the production code.
I owned the architecture, the contracts and the review: 460+ merged pull requests on a Rust microservices
platform and a new feature from PRD to production roughly every week. Before that, more than ten years on
backend systems that move money and data at scale.

**Now:** open to Staff / Principal backend, platform and software architect roles, employment or B2B contract.
· [LinkedIn](https://www.linkedin.com/in/matsnowak/)

## What I'm building now

- **Kuźnia**: a software factory as a product. A Claude Code plugin that sets up a company's delivery run
  by agents (builder, verifier, planner) and gives the owner one panel for decisions, approvals and corrections.
  v0.1.0, runs locally.
- **virtual-architect** (Ilarix Labs): turns an idea or an existing codebase into checked architecture:
  decisions with fitness rules proven by a seeded violation, a C4 model and a threat model per trust boundary.
- **vSOC** (design stage): agent-run security operations, where every likely incident has a rehearsed
  playbook and improvisation is the last resort.
- **A lead platform for cooperative banks**: a public mortgage comparison site that turns applications into
  leads for banks, with a bank panel and a small CRM to work them (Rust, Next.js).

## What I've built

- **AI-native delivery (Matchday, 2026).** Directed and reviewed agent-written code from PRD to production.
  Cut p95 latency of a batch-redemption flow by 81%, measured before and after under load.
- **Real-time data at scale (Playbook, 2023–2026).** Responsible for a real-time sports-event data platform (Kafka,
  PostgreSQL, ScyllaDB, 30k RPS peak); operated multi-cluster Kubernetes across 14 GKE clusters with Istio and
  Zero-Trust network policies. Led architecture and security reviews, wrote the ADRs, audited our services and
  fixed what I found.
- **Money movement (WorldRemit / Zepz, 2019–2023).** Led a team of 8 on an event-driven money-delivery platform
  handling up to 300 transfers per second; designed it with DDD and hexagonal architecture.
- Before that: Ocado Technology, CRIF and Motorola Solutions, where I started in 2013.

## Open source

**[kafka-scribe](https://github.com/matsnowak/kafka-scribe)** (Rust): record Kafka traffic to JSON Lines and replay
it byte for byte, with keys, headers, partitions and timestamps intact. Safe to point at production: it never
joins a consumer group or commits an offset.

<a href="https://github.com/matsnowak/kafka-scribe">
  <img src="https://raw.githubusercontent.com/matsnowak/kafka-scribe/master/docs/demo.svg" width="720"
       alt="Terminal session: kscribe captures 200 messages from a topic, summarizes the file, and replays the failed orders selected with jq into a staging topic.">
</a>

Most of my work is in private repositories; the pinned ones are public and maintained.

**Stack:** Rust, Kotlin, Java, Scala, Python · Kafka, PostgreSQL, ScyllaDB · Kubernetes, Istio, GCP, AWS ·
DDD, hexagonal architecture, Zero Trust · Claude Code multi-agent workflows, skills, MCP
