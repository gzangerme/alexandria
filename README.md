# 🐐 GOAT Project — Personal Engineering Library

> Mission: develop the judgment and hands-on ability to design, build, test, deploy, operate, and improve reliable software and AI systems.
>
> Reviewed: 2026-12-28 · Scope assumed: software engineering and production AI engineering, with optional ML/model specialization.

## Legend

- `- [ ]` ❌ Missing / ownership unconfirmed; change to `- [x]` ✅ when acquired.
- 🔥 S — Essential for the stated goal; 🟢 A — Highly recommended; 🟡 B — Useful, conditional, or overlapping; 🟠 C — Optional; 🔴 D — Skip/obsolete.
- ♾️ Durable principles; ⚡ Current concepts with fast-aging tooling or examples.
- Ratings are editorial judgments, not publisher ratings. Descriptions are paraphrased from linked publisher/author pages. Dates refer to the indicated edition (print and digital publication dates can differ).
- Ownership is not known: all books start unchecked. Availability/prices are not tracked.

## 1. Original wishlist — evaluation and acquisition tracker (18 books)

### Software engineering foundations

- [ ] 🔥 **A Philosophy of Software Design** — John Ousterhout · 2nd ed., 2021 · ♾️
  - **Theme:** Software design and complexity management.
  - **Description:** Deep modules, information hiding, abstraction, interfaces, and reducing the cognitive burden of changing code.
  - **Verdict:** Must-read. Especially relevant when reviewing or maintaining AI-generated code. Not outdated; its design principles are language-independent.
  - **Source:** [Author's Stanford page](https://web.stanford.edu/~ouster/cgi-bin/aposd.php)
- [ ] 🔥 **The Pragmatic Programmer: Your Journey to Mastery** — David Thomas & Andrew Hunt · 2nd ed. (20th anniversary), 2019 · ♾️
  - **Theme:** Engineering craftsmanship and professional judgment.
  - **Description:** Practical habits for maintainable software, automation, debugging, contracts, adaptability, and responsibility.
  - **Verdict:** Must-read. Some examples age, but the habits matter more when AI makes producing code easy.
  - **Source:** [Publisher](https://pragprog.com/titles/tpp20/)
- [ ] 🔥 **Software Engineering at Google: Lessons Learned from Programming Over Time** — Titus Winters, Tom Manshreck & Hyrum Wright · 2020 · ♾️
  - **Theme:** Engineering at organizational scale.
  - **Description:** Code review, testing, documentation, knowledge sharing, dependency management, and software sustainability over time.
  - **Verdict:** Must-read. Adapt Google-scale practices to your actual team instead of copying its infrastructure.
  - **Source:** [Free official online edition](https://abseil.io/resources/swe-book)
- [ ] 🟢 **The Missing README: A Guide for the New Software Engineer** — Chris Riccomini & Dmitriy Ryaboy · 2021 · ♾️
  - **Theme:** Professional software engineering workflows.
  - **Description:** Working with existing code, reviews, deployments, technical debt, tests, on-call work, and design documents.
  - **Verdict:** High value for early-career engineers; experienced engineers can skim. Not obsolete.
  - **Source:** [No Starch Press](https://nostarch.com/missing-readme)
- [ ] 🟢 **A Common-Sense Guide to Data Structures and Algorithms** — Jay Wengrow · 2nd ed., 2020 · ♾️
  - **Theme:** Computer science fundamentals.
  - **Description:** Big O, arrays, hash tables, trees, graphs, recursion, heaps, and dynamic programming, with exercises.
  - **Verdict:** Essential if these fundamentals are weak; otherwise a refresher. The algorithms have not expired.
  - **Source:** [Publisher](https://pragprog.com/titles/jwdsal2/)

### Data and distributed systems

- [ ] 🔥 **Designing Data-Intensive Applications** — Martin Kleppmann & Chris Riccomini · **2nd ed., 2026** · ♾️
  - **Theme:** Data-intensive and distributed systems.
  - **Description:** Storage, data models, replication, partitioning, transactions, consistency, distributed failures, and batch/stream processing.
  - **Verdict:** Must-read. Prefer the 2026 edition over the original 2017 edition if acquiring now. The older edition remains useful, but the new one is updated.
  - **Source:** [Author's second-edition announcement](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html) · [Publisher](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/)
- [ ] 🟢 **Data Engineering Design Patterns: Recipes for Solving the Most Common Data Engineering Problems** — Bartosz Konieczny · 2025 · ♾️ / ⚡
  - **Theme:** Reliable data pipelines.
  - **Description:** Reusable patterns for ingestion, idempotency, error handling, storage, security, quality, and observability.
  - **Verdict:** Highly applicable to RAG ingestion, event processing, analytics, and ML data pipelines. Read after or alongside data engineering fundamentals.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/data-engineering-design/9781098165826/)

### Production AI and ML systems

- [ ] 🔥 **AI Engineering: Building Applications with Foundation Models** — Chip Huyen · 2025 · ♾️ / ⚡
  - **Theme:** Production foundation-model applications.
  - **Description:** Model selection, evaluation, prompting, retrieval, fine-tuning, inference optimization, and application architecture.
  - **Verdict:** Must-read and first AI systems book to prioritize. Use current documentation for model APIs and agent tooling.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)
- [ ] 🔥 **Designing Machine Learning Systems: An Iterative Process for Production-Ready Applications** — Chip Huyen · 2022 · ♾️ / ⚡
  - **Theme:** End-to-end production ML engineering.
  - **Description:** Data, feature engineering, objectives, model deployment, distribution shifts, monitoring, and continual improvement.
  - **Verdict:** Must-read for the combined SWE/AI goal, especially if you own model/data lifecycles. Lower priority than AI Engineering for API-only applications; not obsolete because it predates modern LLMs.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/designing-machine-learning-systems/9781098107956/)
- [ ] 🟢 **LLM Engineer's Handbook: Master the Art of Engineering Large Language Models from Concept to Production** — Paul Iusztin & Maxime Labonne · 2024 · ⚡
  - **Theme:** Practical LLMOps and system implementation.
  - **Description:** Builds an end-to-end LLM Twin project incorporating data pipelines, retrieval, fine-tuning, deployment, and inference optimization.
  - **Verdict:** Excellent implementation companion to Chip Huyen. Reproduce the architecture rather than blindly copying 2024 dependencies; check the project repository and current APIs.
  - **Source:** [Packt](https://www.packtpub.com/en-gb/product/llm-engineers-handbook-9781836200062) · [Author](https://pauliusztin.ai/book)
- [ ] 🟢 **Building Applications with AI Agents** — Michael Albada · 2025 · ⚡
  - **Theme:** Agentic software architecture.
  - **Description:** Tools, memory, orchestration, single- and multi-agent systems, cost, reliability, evaluation, and feedback.
  - **Verdict:** Highly relevant if building agentic products. Focus on architecture and evaluation, not framework-specific syntax. Start with simple workflows before multi-agent designs.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/building-applications-with/9781098176495/)
- [ ] 🟡 **Prompt Engineering for LLMs: The Art and Science of Building Large Language Model-Based Applications** — John Berryman & Albert Ziegler · 2024 · ⚡
  - **Theme:** Prompting and model interaction.
  - **Description:** Model behavior, context construction, prompt design, tool usage, and conversational application design.
  - **Verdict:** Useful reference, not a first purchase. Prompting remains useful, but modern applications also require context management, schemas, tools, evaluation, and security. Some API and model-specific advice is dated.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/prompt-engineering-for/9781098156145/)

### LLM internals and applied ML

- [ ] 🟢 **The Hundred-Page Language Models Book** — Andriy Burkov · 2025 · ♾️ / ⚡
  - **Theme:** Concise language-model foundations.
  - **Description:** Math and code progressing from classical language models through recurrent networks to transformers and fine-tuning.
  - **Verdict:** Excellent primer. Read before Raschka if new to ML; optional if already confident with transformers and PyTorch.
  - **Source:** [Author's read-first, buy-later site](https://thelmbook.com/)
- [ ] 🔥 **Build a Large Language Model (From Scratch)** — Sebastian Raschka · 2024 · ♾️ / ⚡
  - **Theme:** Implementing LLM internals.
  - **Description:** Build a GPT-style transformer in PyTorch, understand tokenization and attention, then pretrain and fine-tune it.
  - **Verdict:** Must-read for deep LLM understanding in the GOAT project. GPT-2-style examples are educational, not a recipe for a frontier model. For API-only work, this is a depth investment rather than a prerequisite.
  - **Source:** [Manning](https://www.manning.com/books/build-a-large-language-model-from-scratch)
- [ ] 🟢 **Build a Reasoning Model (From Scratch)** — Sebastian Raschka · 2026 · ⚡
  - **Theme:** Reasoning models and post-training.
  - **Description:** Text generation, evaluation, inference-time scaling, reinforcement learning, and distillation using an existing pretrained model.
  - **Verdict:** Highly recommended for model-focused AI engineers, and useful for agent developers who want to understand accuracy, latency, and cost trade-offs. Read after the first Raschka book or with equivalent knowledge.
  - **Source:** [Manning](https://www.manning.com/books/build-a-reasoning-model-from-scratch) · [Author's release announcement](https://sebastianraschka.com/blog/2026/build-a-reasoning-model-from-scratch-is-out.html)
- [ ] 🟢 **Hands-On Large Language Models: Language Understanding and Generation** — Jay Alammar & Maarten Grootendorst · 2024 · ♾️ / ⚡
  - **Theme:** Applied language-model techniques.
  - **Description:** Visual explanations and implementations of embeddings, semantic search, generation, retrieval, classification, and fine-tuning.
  - **Verdict:** Excellent practical complement to Raschka. Some library/model examples age, but conceptual material holds up. You can selectively read overlapping chapters.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/)

### AI literacy and mathematical intuition

- [ ] 🟡 **Why Machines Learn: The Elegant Math Behind Modern AI** — Anil Ananthaswamy · 2024 · ♾️
  - **Theme:** Mathematical and historical intuition behind machine learning.
  - **Description:** A narrative introduction to the math underlying learning algorithms, including linear algebra and calculus.
  - **Verdict:** Useful enrichment, not an engineering manual. Read for intuition; use problem sets and implementations to develop actual mathematical proficiency.
  - **Source:** [Penguin](https://www.penguin.co.uk/books/446849/why-machines-learn-by-ananthaswamy-anil/9780241680117)
- [ ] 🟠 **Co-Intelligence: Living and Working with AI** — Ethan Mollick · 2024 · ♾️ / ⚡
  - **Theme:** Human-AI collaboration.
  - **Description:** How people can work, learn, and make decisions with AI tools while accounting for their limitations.
  - **Verdict:** Optional for a technical mastery project. General principles are valuable, but examples reflect an earlier generation of AI tools. Do not substitute it for engineering practice.
  - **Source:** [Penguin](https://www.penguin.co.uk/books/460207/co-intelligence-by-mollick-ethan/9780753560778)

## 2. Recommended additions (8 books)

- [ ] 🔥 **Evals for AI Engineers** — Shreya Shankar & Hamel Husain · 2026 · ⚡
  - **Theme:** AI evaluation and reliability.
  - **Description:** Error analysis, evaluation datasets, automated checks, human review, LLM judges, tool-use evaluation, and iterative improvement.
  - **Why add:** The largest gap in the original list. Without meaningful evaluation, model or agent improvements cannot be measured reliably.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/evals-for-ai/9798341660717/)
- [ ] 🔥 **Fundamentals of Software Architecture: A Modern Engineering Approach** — Mark Richards & Neal Ford · 2nd ed., 2025 · ♾️ / ⚡
  - **Theme:** System architecture and technical trade-offs.
  - **Description:** Modularity, architecture styles, quality attributes, governance, architectural decisions, and leadership.
  - **Why add:** Learn when to choose a modular monolith, event-driven system, or microservices rather than defaulting to fashionable patterns.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/fundamentals-of-software/9781098175504/)
- [ ] 🔥 **Effective Software Testing: A Developer's Guide** — Maurício Aniche · 2022 · ♾️
  - **Theme:** Systematic software verification.
  - **Description:** Specification-based and structural testing, testability, edge cases, and maintainable test suites.
  - **Why add:** Critical for verifying both human-written and AI-generated software. Pair with AI evals for probabilistic features.
  - **Source:** [Manning](https://www.manning.com/books/effective-software-testing)
- [ ] 🔥 **Observability Engineering** — Charity Majors, Liz Fong-Jones, George Miranda & Austin Parker · 2nd ed., 2026 · ♾️ / ⚡
  - **Theme:** Understanding and operating production software.
  - **Description:** Instrumentation, telemetry, debugging, production feedback loops, progressive delivery, and performance/cost analysis.
  - **Why add:** A top engineer must be able to diagnose real failures; especially useful for distributed and AI-powered systems.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/observability-engineering-2nd/9781098179915/)
- [ ] 🔥 **Release It!: Design and Deploy Production-Ready Software** — Michael T. Nygard · 2nd ed., 2018 · ♾️
  - **Theme:** Resilience and production failure modes.
  - **Description:** Stability patterns, failure isolation, timeouts, circuit breakers, deployment, and operational resilience.
  - **Why add:** Still applicable to cloud services, model-provider outages, and unreliable external tools. Some infrastructure examples are old; the failure patterns are durable.
  - **Source:** [Publisher catalog](https://partners.pragprog.com/catalog/488)
- [ ] 🟢 **Software Architecture: The Hard Parts** — Neal Ford, Mark Richards, Pramod Sadalage & Zhamak Dehghani · 2021 · ♾️
  - **Theme:** Difficult distributed architecture decisions.
  - **Description:** Service boundaries, coupling, distributed transactions, workflows, and data ownership.
  - **Why add:** Develop the ability to defend architectural trade-offs rather than memorize patterns. Read after architecture foundations and DDIA.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/)
- [ ] 🟢 **Fundamentals of Data Engineering** — Joe Reis & Matt Housley · 2022 · ♾️ / ⚡
  - **Theme:** End-to-end data architecture.
  - **Description:** The data lifecycle from generation and ingestion through storage, transformation, orchestration, and serving, with security and governance.
  - **Why add:** Complements DDIA and Konieczny; especially valuable for retrieval, dataset quality, and ML pipelines.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/)
- [ ] 🟢 **API Security in Action** — Neil Madden · 2020 · ♾️ / ⚡
  - **Theme:** Secure software interfaces.
  - **Description:** Authentication, authorization, API protection, token-based security, and securing service-to-service interactions.
  - **Why add:** AI agents and their tools are still software with security boundaries. Supplement with current OAuth, dependency, and AI-specific security guidance; don't copy old defaults blindly.
  - **Source:** [Manning](https://www.manning.com/books/api-security-in-action)

## 3. Suggested acquisition / reading order

Start with these ten rather than buying everything at once. Alternate software engineering and AI to apply both immediately.

1. A Philosophy of Software Design
2. The Pragmatic Programmer
3. AI Engineering
4. Effective Software Testing
5. Evals for AI Engineers
6. Software Engineering at Google
7. Designing Data-Intensive Applications (2nd ed.)
8. Fundamentals of Software Architecture (2nd ed.)
9. Observability Engineering (2nd ed.)
10. Build a Large Language Model (From Scratch)

**Branch by goal:**

- Production AI applications: AI Engineering → Evals for AI Engineers → Building Applications with AI Agents → LLM Engineer's Handbook.
- Model internals: Hundred-Page Language Models Book (if needed) → Build a Large Language Model → Build a Reasoning Model.
- Backend and distributed systems: DDIA → Fundamentals of Software Architecture → Release It! → Software Architecture: The Hard Parts.
- ML and data platforms: Designing Machine Learning Systems → Fundamentals of Data Engineering → Data Engineering Design Patterns.
- If CS or professional fundamentals are weak, move Wengrow and The Missing README to the beginning.

## 4. Apply the knowledge to one evolving GOAT project

A suggested capstone (adapt to your actual project): a production-grade AI application with document retrieval and a small, permissioned tool-using workflow. Start with the smallest useful version; only add distributed infrastructure if measurements justify it.

| Milestone | Demonstrate | Read alongside |
| --- | --- | --- |
| 1 — Maintainable core | A versioned API, simple architecture, design document, automated tests and CI | Philosophy of Software Design; Pragmatic Programmer; Effective Software Testing |
| 2 — Data foundation | Repeatable ingestion, schema/version handling, idempotency, retrieval and data quality | DDIA; Data Engineering Design Patterns |
| 3 — AI feature | Baseline RAG system, measured model choice, representative eval dataset, structured outputs | AI Engineering; Evals for AI Engineers |
| 4 — Agent workflow | Scoped tool permissions, time/cost budgets, approval for consequential actions, failure handling | Building Applications with AI Agents; API Security in Action |
| 5 — Production operations | Deployment, traces, quality/latency/cost dashboards, SLOs, incident recovery and rollback | Observability Engineering; Release It! |
| 6 — Model depth (optional) | Small transformer and reasoning experiments with reproducible comparisons | Both Raschka books; Designing Machine Learning Systems |

For every book, produce one tangible artifact: a design decision, a code improvement, a benchmark, an evaluation suite, a test suite, or an operational runbook. Reading is not mastery until you can apply and explain the trade-offs.

## 5. Living references (not books)

Use these alongside the library because AI SDKs and security guidance move faster than print editions.

- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/) — agent-specific security and mitigation guidance.
- [Google's free Software Engineering at Google](https://abseil.io/resources/swe-book) — official online text.
- [OpenTelemetry documentation](https://opentelemetry.io/docs/) — current instrumentation and tracing standards and implementation guidance.
- Keep the official documentation of your chosen model provider, agent SDK, database, and deployment platform bookmarked; verify examples against installed versions.

## 6. Reading log template

Copy for each book or chapter:

```markdown
### Book / chapter
- Status: Not started / In progress / Finished
- Key idea:
- Where it applies to GOAT:
- Implementation or experiment:
- Evidence / benchmark / test:
- Trade-off or limitation:
- Follow-up reference:
```

**Library size:** 26 books (18 requested titles, counting Raschka's two books separately, plus 8 additions). No original title was removed; optional ones remain in the tracker. The evaluation reflects the assumed combined SWE/AI goal, not a specific project specification or your current skill level.
