# What Is an Open Recipe?

**Not open source. Open recipe.**

Traditional open-source software ships one author's finished codebase and asks every user to live inside the author's exact trade-offs, auth provider, storage vendor, and hosting setup.

An **Open Recipe** ships **zero lines of application source code**. Instead, it ships the complete, battle-tested architectural specification of a real personal application — distilled into:

1. **The Living Intent Stack (`IKIGAI.md`, `VERIFY.md`, `NEVER.md`)** — three 1-screen files at the root settling *why* the software exists ([ikigai.wynter.ai](https://ikigai.wynter.ai)), *what observable laws prove it works* ([verify.wynter.ai](https://verify.wynter.ai)), and *what visual and product anti-patterns it refuses* ([never.wynter.ai](https://never.wynter.ai)).
2. **An Agent Entry Point (`AGENTS.md`)** — exact reading order, execution rules, and hard invariants.
3. **An Interactive Interview (`interview/`)** — auto-detects the builder's environment, confirms their own intent stack, asks at most 7 high-leverage questions, and generates a validated `.recipe/lock.yaml` tailored to their stack, auth, and storage choices.
4. **Curated Profiles (`profiles/`)** — sensible starting combinations from a local zero-dependency server to a cloud-hosted MCP proof server.
5. **A Strict Normative Spec (`spec/` & `decisions/`)** — principles, architecture, unified thermal-receipt data model, design system tokens, lifecycle rules, machine-readable JSON Schema / OpenAPI 3.1 / MCP contracts, and short ADRs explaining *why* non-obvious decisions (and cuts) exist.
6. **Phased Vertical Slices (`phases/` & `modules/`)** — bounded build stages and opt-in capability modules so an AI coding agent builds something real and working in one session before layering extras.
7. **Black-Box Acceptance Criteria (`acceptance/`)** — declarative scenarios and synthetic fixtures that prove each phase actually works.

## Why Build Software This Way?

- **You own 100% of the code.** Your AI builds your version in your stack (Node, Go, Python, Rails, Bun), wired to your auth provider and storage bucket, with zero upstream lock-in.
- **No bloat, no novelty creep.** Want just a calm personal proof server and MCP endpoint without multi-tenant team accounts or external webhooks? Keep only the modules you choose during the interview.
- **Knowledge travels cleaner than code.** Code carries one person's personal domain, SSO client IDs, and deployment quirks. An Open Recipe strips all of that out and shares only the architecture and design craft that actually work.

---

*[Open Recipe](https://openrecipe.wynter.ai) is a format for sharing personal, agent-buildable software blueprints created by [Wynter Jones](https://wynter.ai). This repository is the Open Recipe for [Receipt](https://receipt.wynter.ai).*
