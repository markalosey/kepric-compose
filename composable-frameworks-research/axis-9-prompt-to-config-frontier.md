# Axis 9 — The prompt→config frontier (14 entries; the second lens's evidence — captured, NOT adjudicated)

**1. n8n AI + official MCP** — shipped, mature (the frontier's reference implementation)
- what ships: AI Workflow Builder (native prompt→workflow: canvas JSON); **the official n8n MCP server** (n8n.io/mcp) — connects Claude/ChatGPT/IDE agents to a live instance to "build, edit, and test workflows... understand, audit, and improve" them; agents emit workflow JSON, the instance validates/imports; copy-paste JSON round-trip documented.
- community datum: third-party n8n-mcp packages feed agents all ~525 node schemas ("what took 45 minutes with errors now takes 3 minutes" — community quote, capture-grade); hallucinated node schemas that fail the UI's JSON loader are the named failure mode.
- why it matters for the lens: the highest-traffic prompt→config pipeline in the open world — LLM emits a declarative artifact, the platform's schema is the validator, the human reviews on canvas.
- sources: n8n.io/mcp; community.n8n.io threads (verified).

**2. Drupal AI** — shipped (the exemplar lineage's own answer)
- what ships: the `ai` module ecosystem (AI Core — provider abstraction over OpenAI/Claude/etc.); **AI Agents — "text-to-action" agents that create/modify fields, content types, taxonomies, views** from natural language, via the AI Assistant chatbot; shipped with Drupal CMS (launched Jan 15 2025); Canvas AI (prompt→structured page from Mercury components) in Drupal CMS 2.0-era.
- governance datum: **"nothing gets pushed live automatically — every AI-generated change waits in a review queue"** (the human-review-loop doctrine, first-party); agents are lockable ("can't be talked past their own instructions" — the WebWash session datum).
- why it matters for the lens: the Drupal-6 lineage itself (TTW building by business users → exportable config) is now shipping LLM→entity/field/Views config — prompt→config in the exemplar's own house.
- sources: DrupalCon Atlanta 2025 "AI is the new UI"; optasty/thedroptimes write-ups; WebWash sessions (verified).

**3. Appsmith AI — the arc** — shipped, then pivoted (the cost datum)
- timeline: OpenAI integration Dec 2023 (150+ genAI apps on platform in 3 months) → **Appsmith AI** (Feb 2024) — free managed AI datasource (tokens paid by vendor) → custom-widget copilot + managed hosting (early 2025) → **Appsmith Agents** (Apr 2025 — embedded assistants) → managed AI datasource **shut down July 2026**; Agents closed to new sign-ups; refocus on builder-side "Ask AI" assistance; company layoffs 2023 (~25%) on record.
- why it matters for the lens: the clearest evidence that free-token AI-as-datasource is a cost model that dies, while builder-side assist survives — a strategy datum, not a verdict.
- cross-ref: axis-4 entry 1. Sources: appsmith.com/blog/announcing-appsmith-ai; primo.ai wiki timeline (verified).

**4. Budibase AI — deterministic-first contrast** — shipped (assist class)
- what ships: auto-generated CRUD screens from datasource schema (**deterministic, not LLM**); "Generate with AI" for JS (bindings/transformations); AI column in BudibaseDB (OpenAI-backed; BYO-model option); community channel for building Budibase apps with Codex/Claude Code ("keep the builder" — the manual-tweak-over-prompt preference, quoted from the maintainer-thread datum).
- honest-contradiction datum: independent review — "not a generative UI tool... you are the architect; the AI is just the assistant."
- cross-ref: axis-4 entry 2. Sources: budibase.com; hostadvice review; github discussion #19578 (verified).

**5. Saltcorn AI copilot** — shipped, early (the small-project datum)
- what ships: Saltcorn 1.6.0/1.6.1 (2026) — "visual workflow editor, enhanced view builder and a **loop-based AI copilot app builder**" (first-party release notes) — prompt→tables/views/pages config on an MIT solo-scale platform.
- why it matters: prompt→config exists below the venture-funded tier — the feature is cheap to ship when the config surface is already declarative.
- cross-ref: axis-4 entry 8. Sources: blog.saltcorn.com release posts (verified).

**6. Kestra AI — the validated-YAML loop** — shipped, mature (the cleanest review-loop in the corpus)
- what ships: **AI Copilot Edit mode** — "searches for the right plugins, generates the flow YAML, **and validates it before proposing the change**, so the flow is marked Valid when you see the proposal" (first-party docs — generate→validate→human-accept, exactly the theory's loop, in production); incremental edit (touch only the asked-about part); revisions + Git sync on accept; "Fix with AI" on failed executions; **MCP server + Agent Skills** for Claude Code/Cursor (agent-authored flows with live schema/docs access); kestractl as the no-AI deterministic lane.
- why it matters: validation-before-acceptance as the UX itself — the frontier's governance pattern, shipped.
- cross-ref: axis-5 entry 6. Sources: kestra.io/docs/ai-tools (verified).

**7. AI-on-automation cluster (Windmill · Activepieces · ToolJet · Strapi)** — shipped (assist-class survey entry)
- Windmill: AI generation of scripts/flows from the editor (prompt→script/step; the flows are files — AGPL core).
- Activepieces: **every one of 770+ pieces exposed as MCP tools** — agent-driven automation as a shipped feature; MIT pieces monorepo.
- ToolJet: in-builder AI (NL→query/JS).
- Strapi: **Strapi AI is a paid content-assist tier** (Growth $45/mo, 1,000 credits) — content generation, not config generation; the content-vs-config distinction named on a single vendor.
- cross-refs: axis-4 entries 2-3; axis-5 entries 3-4. Sources: windmill.dev; activepieces.com/mcp; tooljet.com; strapi.io/pricing (verified).

**8. Visual LLM-app builders (Flowise · Langflow · Dify)** — the adjacent category, all active
- the family: open-source canvas builders whose own app surface is a workflow/component JSON — Flowise (Apache-2.0 core + commercial enterprise modules; npm-quick; LangChain-JS canvas); **Langflow (MIT; DataStax-hosted; every flow auto-serves as an MCP server** — "each flow becomes a tool" paste-a-JSON-into-Claude); Dify (modified Apache-2.0: **multi-tenant SaaS restricted, logo must stay** — the license nuance pinned; full-stack LLMOps: apps, datasets, workflows).
- why it matters for the lens: the newest config-driven app family (axis-4/axis-5 hybrid) is itself already prompt-composable via MCP — prompt→config-to-build-prompt-handling-configs (the recursion named, not judged).
- sources: toolhalla/saasbonus/pondero comparisons pinned against each project's LICENSE (verified).

**9. Rasa** — the conversational config exemplar
- compose: **domain.yml + stories/rules — the declarative dialogue-config archetype** (intents, slots, forms, response templates as YAML); interactive learning (corrective data capture — a TTW-class loop); Rasa Open (Apache-2.0, active) + paid Platform.
- llm-config fit: maximal — the whole behavior surface is schema-shaped YAML; prompt→story-generation is community-standard practice.
- why it matters: pre-LLM proof that a hard AI domain (dialogue) could live on declarative config — the lineage the LLM-agent builders inherited without citing.
- sources: rasa.com; github.com/RasaHQ/rasa.

**10. Bot Framework Composer (Microsoft)** — the declarative-dialog sibling
- compose: adaptive dialogs — **.dialog JSON schema files** (a declarative conversation language) + Language Generation (.lg templates); the visual Composer (2020) authored the JSON.
- status: **sunset-adjacent** (consolidation into Copilot Studio-era products; the Composer quiet), SDK (MIT, active) — a dead-but-influential config surface.
- llm-config fit: .dialog JSON is a constrained target; prompt→dialog-schema is straightforward and was demoed in the product's own lineage.
- cross-ref: axis-5-class composition as JSON. Sources: microsoft.com/bot-framework (Composer docs).

**11. Structured outputs & constrained decoding — the enabling tech** — shipped, now provider-standard
- the datum: **OpenAI Structured Outputs (Aug 2024) — 100% schema conformance vs <40% for prompted gpt-4-0613** on their complex-schema eval (first-party); `strict: true` compiles the JSON Schema into constrained decoding — malformed records are **unreachable**, not merely unlikely.
- the timeline (captured as one line): Geng et al. (May 2023, grammar-constrained beats fine-tuning) → Willard & Louf (Jul 2023, FSM decoding) → llama.cpp GBNF (Jul 2023) → DOMINO (Mar 2024, sub-word fix) → OpenAI flag (Aug 2024) → **Anthropic/Google/Bedrock schema-guaranteed modes by late 2025-early 2026** — constrained decoding became a checkbox on every major API.
- supporting tools: Outlines, Microsoft Guidance, Microsoft TypeChat (type-checking LLM output), XGrammar (serving-stack standard), JSON Schema as the format substrate (json-schema.org's "JSON Schema for AI agents" work — EPL/MIT tooling).
- why it matters for the lens: the theory's premise — "LLMs emitting constrained, validated configuration" — became an infrastructure guarantee, not a prompt-engineering hope, two years ago; captured, not adjudicated.
- sources: openai.com/index/introducing-structured-outputs-in-the-api; sesen.ai; tmls.nyc (verified).

**12. LLM codegen security findings** — the empirical literature (the "why not free-form code" evidence)
- **"Asleep at the Keyboard"** (Pearce, Ahmad, Tan, Dolan-Gavitt, Karri — IEEE S&P workshop 2022/arXiv 2108.09293): 89 scenarios, 1,689 Copilot programs — **~40% vulnerable** (C: 50.29%; Python: 38.35%; top-confidence suggestions: 44.44% vulnerable); the context-steering datum: secure SQL patterns in context → 0 vulnerable suggestions; vulnerable patterns → **17 of 18** vulnerable (the model mirrors its context).
- **"Lost at C"** (Sandoval, Pearce, Nys, Karri et al., USENIX Security 2023): users with an AI assistant wrote **significantly more insecure code** while believing themselves **more secure** — the assisted-confidence inversion.
- Sandoval et al. follow-up: novices with the assistant produced more vulnerable code and over-trusted it — the exact population the lens worries about, measured.
- the 2025-26 aggregate wave: Escape.tech — **>2,000 critical vulnerabilities across 1,400 vibe-coded apps**; **CVE-2025-48757 (Lovable)** — a platform-level flaw affecting all its generated apps at once; CSA research note on the AI-code CVE surge (vendor-assessment guidance); Georgia Tech's 56-CVE flagging; the University of Virginia Dec 2025 study — agents passed functional tests **61%** of the time; of those passing, **only 10.5% were secure** ("six of ten work; one of ten is safe").
- status: an active empirical literature, 2022→, converging on one direction — captured for hyoka, not adjudicated by this seat.
- sources: arXiv 2108.09293; USENIX Sec '23 proceedings; CSA lab note; secondary aggregates (hedged where not primary).

**13. LLM codegen reliability + the vibe-coding discourse** — the discourse layer
- reliability datum: SWE-bench trajectory — from ~2% (early GPT-4-era, 2023) to ~49%-class on SWE-bench Verified (2024-25 agentic era; capture-grade figures) — the ceiling rose but plateaued well below deterministic; unresolved cases remain the norm's tail.
- the term: **Karpathy, Feb 2025** — "fully give in to the vibes... forget that the code even exists"; the explicit no-review doctrine, 4.5M-view reach; Collins English Dictionary word of the year 2025 ("vibe coding") — the cultural datum.
- **the recantation: Karpathy's Feb 2026 pivot to "agentic engineering"** — "orchestrate and supervise" replaces "accept without reading": the doctrine's own author retracted it, on the record.
- market data (secondary, hedged): 45%-fail-security-tests and 2.74x-more-flaws aggregates; Gartner's 60%-of-new-code-AI-generated-by-2026 prediction; the supervisory-tooling response (security scanners for vibe-coded apps appearing as a product category — the market pricing the risk).
- status: discourse, rapidly consolidating toward "structure + supervision" — captured, not adjudicated.
- sources: primary Karpathy posts (Feb 2025 / Feb 2026); secondary aggregates (hedged).

**14. Skyve's AI-agent metadata positioning — the unprompted datum** — cross-ref body: axis-4 entry 12 (the full entry lives there; INDEX breaker #2)
- the datum: a small LGPL-2.1 Java platform's README (2026-era) markets its XML metadata model as giving "**both human developers and AI agents immediate, deterministic feedback on correctness**" — and its static-validation-on-every-build metadata as the alternative to "generating thousands of lines of code that must be manually audited for security flaws."
- why it matters for the lens: config-first platforms are beginning to court LLMs as authors **unprompted** — the theory surfacing organically in a README, not in a vendor keynote. Captured verbatim-grade; not adjudicated.
- sources: github.com/skyvers/skyve README (verified).

*Adjacencies (named, not entries): **MCP itself** (Anthropic's Model Context Protocol, open spec, 2024→ — the transport standard every corpus AI feature above now rides; referenced corpus-wide); the agentic IDEs (Cursor, Claude Code, Codex — closed tools; the author-side of the frontier); LangChain/LlamaIndex (the OSS substrate libraries); Botpress-class LLM-bot platforms (left out — license-uncertain at capture, the INDEX gap #8); Replit Agent/v0/Lovable (closed prompt→code platforms — cross-ref axis-8 adjacencies and entry 12's security findings).*
