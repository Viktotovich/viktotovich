# Vladimir Laskin

Co-founder of [V and Bruno](https://vandbruno.net/), a web design and development studio in Sharjah, UAE, with designer Gabriela Bruno. We build websites, web applications, and local-first AI tools for businesses: software that is easy to set up, clear at a glance, and checked by code rather than trusted on faith. Clients own the code, and own the means to change it (through VB Harness).

I also write at [vandbruno.net/articles](https://vandbruno.net/articles).

### Flagship: [VB Harness](https://github.com/V-and-Bruno/vb-harness-for-agentic-building)

Gets real coding work out of AI models, including small models running on an ordinary computer. **The model proposes, plain code checks, you decide.**

- TypeScript run directly by Node.js, zero runtime dependencies, Apache-2.0. Desktop app and CLI ([docs](https://vb-harness.vandbruno.net)).
- Isolated git worktrees, written safety invariants tested on every change (111 test files), `SECURITY.md`, and a full architecture log (`docs/decisions.md`).
- Checked locally in one command (`npm run check`) before changes are merged. No hosted CI.
- Built on measurements and facts: in an internal benchmark on 14 hard tasks with one small local model, the plain model and the first harness version both solved 1 of 14. Diagnosing why led to a planning fix that raised first-try file targeting from 5/78 to 20/78 — full end-to-end re-measurement is in progress.

### Also building

- **[VB Scoot](https://github.com/V-and-Bruno/vb-scoot)** *(early, v0.6.4)* — A web framework for Cloudflare designed so small local models can drive it: the model answers small questions, and VB Scoot makes the structural decisions, writes the code, and checks the output. Supports static sites or web apps with sign-in and a team panel. TypeScript, 36 test files, Apache-2.0. Agentic era Ruby on Rails, targeting smaller local models.

- **[astro-7-finetune-kit](https://github.com/V-and-Bruno/astro-7-finetune-kit)** *(v0.1 snapshot)* — A verified Q&A dataset and pipeline for Astro 7 (1,467 examples toward a 3,500 target), with deterministic rule checks, `astro check` validation on code blocks, semantic deduplication, and 427 hand-written judge verdicts. Apache-2.0.

### How I work

- **Stack:** TypeScript, Astro, AdonisJS, React, Tailwind CSS, Cloudflare Workers, D1, and Drizzle, tested with Vitest and Playwright.
- **Process:** Decisions written down, safety rules enforced in tests, and benchmarks reported with their failures intact.

### Contact

[vandbruno.net](https://vandbruno.net/) · [Articles](https://vandbruno.net/articles) · [LinkedIn](https://linkedin.com/in/viktorovich) · [X](https://x.com/VladimirAtHQ) · [Reddit](https://reddit.com/user/v-and-bruno)
