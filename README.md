# 🐐 GOAT Project — Personal Engineering Library

> Mission: develop the judgment and hands-on ability to design, build, test, deploy, operate, and improve reliable software and AI systems.
>
> Reviewed: 2026-12-28 · Scope assumed: software engineering and production AI engineering, with optional ML/model specialization.

## Legend

- `- [ ]` ❌ Missing / ownership unconfirmed; change to `- [x]` ✅ when acquired.
- 🔥 S — Essential for the stated goal; 🟢 A — Highly recommended; 🟡 B — Useful, conditional, or overlapping. Only S, A and B tiers are included.
- ♾️ Durable principles; ⚡ Current concepts with fast-aging tooling or examples; ➕ Recommended addition.
- Ratings are editorial judgments, not publisher ratings. Descriptions are paraphrased from linked publisher/author pages. Dates refer to the indicated edition (print and digital publication dates can differ).
- Ownership is not known: all books start unchecked. Availability/prices are not tracked.

**Library:** 24 books (16 retained original titles + 8 recommended additions).

| Priority | Books |
| --- | ---: |
| 🔥 S — Essential | 12 |
| 🟢 A — Highly recommended | 11 |
| 🟡 B — Supplementary | 1 |

## 1. Curated acquisition tracker

### Software design and engineering foundations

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

- [ ] 🔥 **Effective Software Testing: A Developer's Guide** — Maurício Aniche · 2022 · ♾️ · ➕
  - **Theme:** Systematic software verification.
  - **Description:** Specification-based and structural testing, testability, edge cases, and maintainable test suites.
  - **Verdict:** Critical for verifying both human-written and AI-generated software. Pair with AI evals for probabilistic features.
  - **Source:** [Manning](https://www.manning.com/books/effective-software-testing)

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

### Architecture and distributed systems

- [ ] 🔥 **Designing Data-Intensive Applications** — Martin Kleppmann & Chris Riccomini · **2nd ed., 2026** · ♾️
  - **Theme:** Data-intensive and distributed systems.
  - **Description:** Storage, data models, replication, partitioning, transactions, consistency, distributed failures, and batch/stream processing.
  - **Verdict:** Must-read. Prefer the 2026 edition over the original 2017 edition if acquiring now. The older edition remains useful, but the new one is updated.
  - **Source:** [Author's second-edition announcement](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html) · [Publisher](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/)

- [ ] 🔥 **Fundamentals of Software Architecture: A Modern Engineering Approach** — Mark Richards & Neal Ford · 2nd ed., 2025 · ♾️ / ⚡ · ➕
  - **Theme:** System architecture and technical trade-offs.
  - **Description:** Modularity, architecture styles, quality attributes, governance, architectural decisions, and leadership.
  - **Verdict:** Learn when to choose a modular monolith, event-driven system, or microservices rather than defaulting to fashionable patterns.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/fundamentals-of-software/9781098175504/)

- [ ] 🟢 **Software Architecture: The Hard Parts** — Neal Ford, Mark Richards, Pramod Sadalage & Zhamak Dehghani · 2021 · ♾️ · ➕
  - **Theme:** Difficult distributed architecture decisions.
  - **Description:** Service boundaries, coupling, distributed transactions, workflows, and data ownership.
  - **Verdict:** Develop the ability to defend architectural trade-offs rather than memorize patterns. Read after architecture foundations and DDIA.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/)

### Production reliability and security

- [ ] 🔥 **Observability Engineering** — Charity Majors, Liz Fong-Jones, George Miranda & Austin Parker · 2nd ed., 2026 · ♾️ / ⚡ · ➕
  - **Theme:** Understanding and operating production software.
  - **Description:** Instrumentation, telemetry, debugging, production feedback loops, progressive delivery, and performance/cost analysis.
  - **Verdict:** A top engineer must be able to diagnose real failures; especially useful for distributed and AI-powered systems.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/observability-engineering-2nd/9781098179915/)

- [ ] 🔥 **Release It!: Design and Deploy Production-Ready Software** — Michael T. Nygard · 2nd ed., 2018 · ♾️ · ➕
  - **Theme:** Resilience and production failure modes.
  - **Description:** Stability patterns, failure isolation, timeouts, circuit breakers, deployment, and operational resilience.
  - **Verdict:** Still applicable to cloud services, model-provider outages, and unreliable external tools. Some infrastructure examples are old; the failure patterns are durable.
  - **Source:** [Publisher catalog](https://partners.pragprog.com/catalog/488)

- [ ] 🟢 **API Security in Action** — Neil Madden · 2020 · ♾️ / ⚡ · ➕
  - **Theme:** Secure software interfaces.
  - **Description:** Authentication, authorization, API protection, token-based security, and securing service-to-service interactions.
  - **Verdict:** AI agents and their tools are still software with security boundaries. Supplement with current OAuth, dependency, and AI-specific security guidance; don't copy old defaults blindly.
  - **Source:** [Manning](https://www.manning.com/books/api-security-in-action)

### Data engineering

- [ ] 🟢 **Fundamentals of Data Engineering** — Joe Reis & Matt Housley · 2022 · ♾️ / ⚡ · ➕
  - **Theme:** End-to-end data architecture.
  - **Description:** The data lifecycle from generation and ingestion through storage, transformation, orchestration, and serving, with security and governance.
  - **Verdict:** Complements DDIA and Konieczny; especially valuable for retrieval, dataset quality, and ML pipelines.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/)

- [ ] 🟢 **Data Engineering Design Patterns: Recipes for Solving the Most Common Data Engineering Problems** — Bartosz Konieczny · 2025 · ♾️ / ⚡
  - **Theme:** Reliable data pipelines.
  - **Description:** Reusable patterns for ingestion, idempotency, error handling, storage, security, quality, and observability.
  - **Verdict:** Highly applicable to RAG ingestion, event processing, analytics, and ML data pipelines. Read after or alongside data engineering fundamentals.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/data-engineering-design/9781098165826/)

### Production AI, ML and agents

- [ ] 🔥 **AI Engineering: Building Applications with Foundation Models** — Chip Huyen · 2025 · ♾️ / ⚡
  - **Theme:** Production foundation-model applications.
  - **Description:** Model selection, evaluation, prompting, retrieval, fine-tuning, inference optimization, and application architecture.
  - **Verdict:** Must-read and first AI systems book to prioritize. Use current documentation for model APIs and agent tooling.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)

- [ ] 🔥 **Evals for AI Engineers** — Shreya Shankar & Hamel Husain · 2026 · ⚡ · ➕
  - **Theme:** AI evaluation and reliability.
  - **Description:** Error analysis, evaluation datasets, automated checks, human review, LLM judges, tool-use evaluation, and iterative improvement.
  - **Verdict:** The largest gap in the original list. Without meaningful evaluation, model or agent improvements cannot be measured reliably.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/evals-for-ai/9798341660717/)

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

### LLM internals and model development

- [ ] 🔥 **Build a Large Language Model (From Scratch)** — Sebastian Raschka · 2024 · ♾️ / ⚡
  - **Theme:** Implementing LLM internals.
  - **Description:** Build a GPT-style transformer in PyTorch, understand tokenization and attention, then pretrain and fine-tune it.
  - **Verdict:** Must-read for deep LLM understanding in the GOAT project. GPT-2-style examples are educational, not a recipe for a frontier model. For API-only work, this is a depth investment rather than a prerequisite.
  - **Source:** [Manning](https://www.manning.com/books/build-a-large-language-model-from-scratch)

- [ ] 🟢 **The Hundred-Page Language Models Book** — Andriy Burkov · 2025 · ♾️ / ⚡
  - **Theme:** Concise language-model foundations.
  - **Description:** Math and code progressing from classical language models through recurrent networks to transformers and fine-tuning.
  - **Verdict:** Excellent primer. Read before Raschka if new to ML; optional if already confident with transformers and PyTorch.
  - **Source:** [Author's read-first, buy-later site](https://thelmbook.com/)

- [ ] 🟢 **Hands-On Large Language Models: Language Understanding and Generation** — Jay Alammar & Maarten Grootendorst · 2024 · ♾️ / ⚡
  - **Theme:** Applied language-model techniques.
  - **Description:** Visual explanations and implementations of embeddings, semantic search, generation, retrieval, classification, and fine-tuning.
  - **Verdict:** Excellent practical complement to Raschka. Some library/model examples age, but conceptual material holds up. You can selectively read overlapping chapters.
  - **Source:** [O'Reilly](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/)

- [ ] 🟢 **Build a Reasoning Model (From Scratch)** — Sebastian Raschka · 2026 · ⚡
  - **Theme:** Reasoning models and post-training.
  - **Description:** Text generation, evaluation, inference-time scaling, reinforcement learning, and distillation using an existing pretrained model.
  - **Verdict:** Highly recommended for model-focused AI engineers, and useful for agent developers who want to understand accuracy, latency, and cost trade-offs. Read after the first Raschka book or with equivalent knowledge.
  - **Source:** [Manning](https://www.manning.com/books/build-a-reasoning-model-from-scratch) · [Author's release announcement](https://sebastianraschka.com/blog/2026/build-a-reasoning-model-from-scratch-is-out.html)

## 2. Complete reading order

Follow this single sequence across all 24 books. The order is based on learning dependencies, not priority alone: foundational A-tier books can precede advanced S-tier books. Each phase builds on the previous one. Reading checkboxes below track completion independently of the acquisition checkboxes above.

### Phase 1 — Software engineering foundations

Build core programming, professional workflow, design, and verification skills.

1. [ ] 🟢 **A Common-Sense Guide to Data Structures and Algorithms** — Build algorithmic reasoning and understand time and space complexity.
2. [ ] 🟢 **The Missing README** — Learn how professional teams work with existing code, reviews, and deployments.
3. [ ] 🔥 **The Pragmatic Programmer** — Develop engineering habits, debugging discipline, and automation skills.
4. [ ] 🔥 **A Philosophy of Software Design** — Learn to manage complexity through abstractions and module boundaries.
5. [ ] 🔥 **Effective Software Testing** — Learn to verify behavior systematically before scaling software.
6. [ ] 🔥 **Software Engineering at Google** — Extend those practices to long-lived codebases and engineering teams.

### Phase 2 — Architecture and distributed systems

Progress from software design to system-level decisions.

7. [ ] 🔥 **Fundamentals of Software Architecture** — Learn architecture styles, quality attributes, and trade-offs.
8. [ ] 🔥 **Designing Data-Intensive Applications** — Understand storage, replication, consistency, and distributed failure modes.
9. [ ] 🟢 **Software Architecture: The Hard Parts** — Apply architecture and distributed-system concepts to service boundaries and data ownership.

### Phase 3 — Reliable and secure production systems

Learn how to secure, observe, and operate the systems you design.

10. [ ] 🟢 **API Security in Action** — Understand authentication, authorization, and trust boundaries.
11. [ ] 🔥 **Release It!** — Recognize production failure modes and design resilient systems.
12. [ ] 🔥 **Observability Engineering** — Use telemetry and production feedback to diagnose real failures.

### Phase 4 — Data and machine learning engineering

Build the data and model lifecycle foundations needed for dependable AI.

13. [ ] 🟢 **Fundamentals of Data Engineering** — Understand the end-to-end data lifecycle.
14. [ ] 🟢 **Data Engineering Design Patterns** — Learn reusable approaches to reliable pipelines, quality, and ingestion.
15. [ ] 🔥 **Designing Machine Learning Systems** — Connect data engineering to model development, deployment, and monitoring.

### Phase 5 — Language models and applied techniques

Understand how LLMs work before engineering applications around them.

16. [ ] 🟢 **The Hundred-Page Language Models Book** — Build a concise conceptual and mathematical foundation.
17. [ ] 🔥 **Build a Large Language Model (From Scratch)** — Implement the transformer, training, and fine-tuning concepts yourself.
18. [ ] 🟢 **Hands-On Large Language Models** — Apply embeddings, semantic search, generation, and fine-tuning.

### Phase 6 — Production AI applications and agents

Apply model knowledge to measurable, reliable AI products.

19. [ ] 🔥 **AI Engineering** — Learn foundation-model application architecture, model choice, retrieval, and optimization.
20. [ ] 🔥 **Evals for AI Engineers** — Establish systematic evaluation before optimizing prompts or introducing agents.
21. [ ] 🟡 **Prompt Engineering for LLMs** — Deepen prompt and context design with evaluation-driven iteration; lower-priority supplementary reading.
22. [ ] 🟢 **LLM Engineer's Handbook** — Integrate data, retrieval, model adaptation, deployment, and inference in an end-to-end implementation.
23. [ ] 🟢 **Building Applications with AI Agents** — Extend evaluated AI applications with tools, orchestration, and agent workflows.

### Phase 7 — Advanced reasoning models

Finish with advanced model-level techniques once the LLM and evaluation foundations are in place.

24. [ ] 🟢 **Build a Reasoning Model (From Scratch)** — Study reasoning evaluation, inference-time scaling, reinforcement learning, and distillation.

## 3. Living references (not books)

Use these alongside the library because AI SDKs and security guidance move faster than print editions.

- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/) — agent-specific security and mitigation guidance.
- [Google's free Software Engineering at Google](https://abseil.io/resources/swe-book) — official online text.
- [OpenTelemetry documentation](https://opentelemetry.io/docs/) — current instrumentation and tracing standards and implementation guidance.
- Keep the official documentation of your chosen model provider, agent SDK, database, and deployment platform bookmarked; verify examples against installed versions.

## 4. Reading log template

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

**Curation note:** All eight recommended additions are integrated into the relevant technical categories. The library retains S- and A-tier books and one B-tier supplementary reference.
