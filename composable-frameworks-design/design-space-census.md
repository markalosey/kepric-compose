# discover/design-space-census.md — the design-space census: the corpus's layer evidence + the fresh capture

**Effort:** `composable-frameworks-design` · **Packet:** `discover/design-space-census` · **Seat:** tansa (探査) · **Capture date:** 2026-12-06
**Method:** (1) a complete read of the prior effort's corpus — all 15 files (INDEX.md, axes 1–9 + X, understanding-mechanisms.md, synthesis-landscape-report.md, assessment-llm-config-theory.md, collaborator-addenda.md, README.md; 147 systems); (2) a web-verified fresh capture in the prior census's discipline — search-grade fact checks on licenses, versions, statuses, and architectures, hedge-marked where not verified. **No verdicts, no build recommendations** — this is a census, the discovery layer; the design synthesis belongs to the downstream seats. Dead projects retained — lineage matters.

**Counts:** 12 implementation layers enumerated · corpus frames carried as organizers: 5 composition lineages, 6 export classes, 8 security classes, the four-part loop, the adjudicated theory (supported as direction; unproven as direct comparison; refuted nowhere; four named bounds) · ~36 fresh-capture candidate rows, every one license-verified or hedge-marked · 6 system layer-stacks captured where the corpus lacked them · 10 named gaps.

**The lens that rides every row:** the target is NOT programmers — regular humans who don't care what the tech is underneath; the conversational UX is the only surface they see. Every layer row is framed by what it does *to that population* (reach, ownership, safety), per the corpus's own lesson that composition "dies on the artifact side and the ownership side, not the expressiveness side" (mech §5.3).

**Citation key:** **(axis-N §E)** = the 147-entry census (entry § within the axis file) · **(mech §S)** = understanding-mechanisms.md · **(synth §S)** = synthesis-landscape-report.md · **(INDEX gap N)** = the census's named gaps — all capture-grade 2026-12-05, trusted here as ground. **[V]** = web-verified this capture (2026-12-06, source named inline) · **[H]** = hedge-marked (stable knowledge or single-source; not verified this capture) · **[C]** = corpus-carried (capture-grade 2026-12-05). License-honesty law throughout: fair-code/BSL/source-available named for what they are, never brand-trusted.

---

## PART A — THE ENUMERATED LAYER SET, AND THE CORPUS'S LAYER EVIDENCE

### A.0 The layer set (the seed four + what the corpus surfaced)

The collaborator named persistence, users, state management, operational/runtime as the seed set. The corpus surfaces eight more. Twelve layers total:

| # | Layer | What it is (one line) |
|---|---|---|
| L1 | Persistence | where data and configuration live at rest |
| L2 | Users & authorization | identity, roles, permissions over the composition |
| L3 | State management | runtime state, config state, events, reactivity |
| L4 | Operational/runtime | process model, execution, background work |
| L5 | Artifact & serialization | the shape of the config artifact itself |
| L6 | Versioning & export | the D6 discipline: TTW → versioned, diffable text |
| L7 | Composition/component model | what a component IS; the five lineages; the exchange economy |
| L8 | UI delivery | how composition reaches a screen |
| L9 | Conversational/LLM loop | the four-part loop, MCP, models, review |
| L10 | Security & authorship | the eight classes; the escape hatch |
| L11 | Integration & connectors | the node/piece/datasource economies |
| L12 | Hosting, deployment & tenancy | self-host, multi-tenant, packaging |

For each layer: the corpus's evidence (family by family, cross-cuts woven), and what the corpus does NOT establish — the pointer into Part B's fresh capture or the named gaps.

---

### L1 — Persistence

**Corpus evidence.** The five lineages persist differently, and the difference is load-bearing. *Metadata-dictionary:* the dictionary itself is DB data — iDempiere's AD_* tables ("tables/columns/windows/tabs/fields defined as *data*", axis-3 §10), Frappe's DocType ("a DocType is itself DB data", axis-3 §1), Plone/Zope's ZODB (axis-1 §5), ERP5's ZODB + Business Templates (axis-3 §5). *Flow:* scenario/workflow JSON in DB rows (Huginn axis-5 §5; Activepieces axis-5 §4; Automatisch axis-5 §8) vs file-first (Node-RED `flows.json`, axis-5 §2; Kestra YAML, axis-5 §6; Windmill git-native files + Postgres, axis-5 §3). *Block:* content DB-bound (WordPress block markup as HTML comments in post_content, axis-1 §2; Notion cloud-resident block trees, axis-8 §7) vs local-first files (AppFlowy protobuf trees, axis-4 §9; AFFiNE CRDT/y-octo, axis-4 §10). *Table/4GL:* the table IS the artifact (dBase DBF, axis-7 §1; Grist "documents (SQLite-backed)", axis-4 §7; NocoDB "data stays in your DB", axis-4 §5) — with binary containers as the canonical failure (Access .mdb/.accdb, axis-7 §5). *Declarative-UI-markup:* files by construction — persistence *is* the filesystem/git (mech §1.1 class A). Cross-cut: DB-bound persistence is the default export failure mode (mech classes C–D); the closed best persists in-org but exports via discipline (Salesforce Metadata API, axis-8 §10).
**What the corpus does not establish:** which database engines, ORMs, or storage backends the strongest systems actually run on — the corpus records *where state lives*, not the substrate. → Filled in B.3 (six system stacks) and B.1 (PostgreSQL/SQLite/MariaDB/Redis license rows).

### L2 — Users & authorization

**Corpus evidence.** Permissions track the composition unit — authorization is declarative data wherever composition is: WordPress roles/caps/nonces (axis-1 §2); Drupal permissions + node-access subsystem (axis-1 §1); Frappe "role permissions per DocType/field" (axis-3 §1); Odoo record rules (ir.rule) — row-level security as config (axis-3 §3); iDempiere "role/column-level security in the AD" (axis-3 §10); Directus policy rules on fields/rows (axis-1 §14); Grist declarative Access Rules — row/column ACLs (axis-4 §7); Quickbase "fine-grained field-level/record-level permissions — historically ahead of the open family" (axis-8 §18); Salesforce "profiles/permission sets/field-level + declarative sharing rules — the enterprise gold standard" (axis-8 §10); Notes granular ACLs on every document (axis-7 §7); FileMaker Accounts & Privilege Sets (axis-7 §6); Skyve roles at document/customer/tenant level, multi-tenancy native (axis-4 §12); Corteza RBAC at namespace/module/record level (axis-4 §11). The pattern: the metadata model makes the *permission model* generatable and reviewable like any other config — the same D6 property.
**What the corpus does not establish:** authentication infrastructure (sessions, SSO, OIDC, standalone identity providers) — nearly silent. → Filled in B.1 (Django auth; Keycloak/Zitadel/Ory rows).

### L3 — State management

**Corpus evidence.** The corpus's deepest finding here is the D6 doctrine itself: "The D6 test is really a test of *where state lives*" (mech finding 1) — composition-state placement decides ownership. Reactivity precedents: spreadsheets — "declarative reactive programming with automatic dependency resolution," the most-deployed end-user reactive system ever (axis-7 §12); QML property bindings — "a reactive dependency graph, spreadsheet-style" (axis-7 §21); Godot node trees with wired signals (axis-x §3); Drupal's render arrays + cache-metadata bubbling (axis-1 §1, via CMI/render system); Home Assistant's state machine + event bus under YAML config twins (axis-x §4); Kestra's "YAML is the source of truth, the UI edits YAML" (axis-5 §6); Windmill "Postgres state" (axis-5 §3). The state-placement classes are the six export classes (mech §1.1) — state management and artifact placement are the same design decision seen twice.
**What the corpus does not establish:** internal state machinery (event buses, queues, state machines) of the strongest systems. → Filled in B.3.

### L4 — Operational/runtime

**Corpus evidence.** Engines and process models by family: the BPMN engine family — "engines execute; the modeler is TTW for process analysts," code escapes via delegates/connectors (axis-5 §7); Node-RED's runtime + palette (axis-5 §2); n8n self-host perimeter (axis-5 §1); Windmill per-worker nsjail-class isolation (axis-5 §3); Home Assistant integrations + Docker add-ons (axis-x §4); Kubernetes controllers reconciling declarative manifests — "the most-scaled instance of TTW edit, versioned artifact, automated reconcile" (axis-x §1); OFBiz's service engine + minilang DSL — "a historic constrained-language attempt" (axis-3 §8); the CMS family's shared-nothing PHP web runtimes (axis-1 throughout); Godot's in-process GDScript trust model (axis-x §3); OSGi's bundle/service runtime (axis-2 §9). The runtime layer is where the escape hatch executes: unsandboxed module PHP, Code nodes, server scripts (mech §5.2).
**What the corpus does not establish:** the concrete process architectures (web server, workers, queues, process managers) of the flagship systems. → Filled in B.3.

### L5 — Artifact & serialization

**Corpus evidence.** The corpus's own deepest layer — the six mechanism classes (mech §1.1; synth §3.2): **A** file-first-by-construction (October/Winter, TYPO3, Lowdefy, Kestra, Node-RED, Godot, HA, QML/XAML...); **B** TTW-with-designed-export (Drupal CMI YAML, Frappe fixtures JSON, ERP5 BT5, iDempiere 2Pack, Strapi schema.json, Saltcorn packs, SurveyJS JSON...); **C** DB-bound-with-snapshot (Directus, Budibase, Odoo Studio...); **D** DB-bound-no-export (MODX, Joomla, LimeSurvey...); **E** code-output generators (Amplication, FlutterFlow, Webflow...) — "versioning perfect, config→code boundary dissolves"; **F** binary containers (Access, FileMaker, Notes, PBL — "the canonical failure class"). The irreducible unit every family re-derives: "a named record with typed fields, plus rules for rendering and behavior over it" (mech §2.3). Format census: YAML (Drupal, HA, Kestra, Lowdefy), JSON (Frappe, n8n, Grist docs, Strapi), XML (OFBiz, BPMN, 2Pack, Metadata API), text scene files (Godot).
**Fresh capture pointer:** none needed — this layer is corpus-saturated. It is the design's inheritance.

### L6 — Versioning & export (the D6 discipline)

**Corpus evidence.** The Drupal-6 reference test and its true meaning — "where does composition state live at edit time?" (synth §3.1); delta-level vs site-level granularity — "delta granularity is what makes review feasible" (mech §1.3); round-trip-as-supported-workflow (sfdx source-tracking, ServiceNow update sets as dev→prod promotion, synth §3.4); **the closed-world irony** — the best export stories AND the worst are closed (synth §3.3; INDEX breaker #1); the open exemplars that already have the discipline (Frappe fixtures "the purest modern pass," Strapi schema.json, Drupal CMI, Saltcorn packs, git-based CMSes "pass *perfectly*," synth §3.5); license-pivot forks as the governance shadow over artifact ownership (October→Winter; Sugar→SuiteCRM; OpenBlocks→Lowcoder; LiveCode's reversion — synth §4.2).
**The design-lens datum:** ownership is a user-facing property — "users got composition but not ownership" (Airtable, mech §5.3) is the reach-killer the export discipline exists to prevent.

### L7 — Composition/component model

**Corpus evidence.** The five convergent lineages (mech §2.2; synth §2): **metadata-dictionary** (OFBiz entitymodel → AD_* dictionary → Frappe DocType → Salesforce metadata — "schema-as-data, UI generated from the schema, customization recorded as more data"); **flow** (FBP → Pipes → Node-RED → n8n/Kestra/Windmill — "canvas graph + JSON serialization + interpreter"); **block** (HyperCard → Notes → Gutenberg → Notion — "typed, nestable content units with per-type edit forms"); **table/4GL** (dBase → Access/FileMaker → Airtable → NocoDB/Baserow/Grist — "named table + typed column + view/form"); **declarative-UI-markup** (XForms → LZX/MXML → QML/XAML → SDUI JSON trees). The **exchange economy** — the corpus's repeated compensating structure: Home Assistant blueprints ("a genuine config-component exchange economy," axis-x §4), Drupal recipes, Saltcorn packs, Notion templates, the Notes template-library culture — "every mass-reach success paired a closed behavior vocabulary with a legible artifact or a compensating exchange economy" (mech §5.3).
**What the corpus does not establish:** no precedent fuses the lineages under one conversation-first surface — see Named gap 1.

### L8 — UI delivery

**Corpus evidence.** The delivery spectrum: htmx — "HTML attributes as the composition algebra... the server renders UI fragments" (axis-6 §11); SDUI interpreter-only clients — "server sends data-not-code... the pattern's safety claim" (axis-6 §21, §19–20); schema-form renderers (rjsf, JSON Forms — axis-6 §1–2); canvas builders (GrapesJS — "designed to be embedded inside CMSs," axis-6 §12); in-context TTW editing (Concrete — "genuinely strong TTW for business users," axis-1 §10; Apostrophe axis-1 §17); the portal-era fragment composition (axis-2); Gutenberg's block editor at ~43% of the web (axis-1 §2); Puck's validated-content/composed-code split — "the platform's whole bet" (axis-6 §13). The reach evidence for non-programmers is the C6a adjudication (mech §5.3).
**Fresh capture pointer:** the collaborator's UI candidates (Web Components, Shoelace/Web Awesome, Bootstrap, HTMX) — → B.1.

### L9 — Conversational/LLM loop

**Corpus evidence.** The four-part loop — "(1) the target artifact is already declarative data in a closed vocabulary; (2) the platform can validate it mechanically; (3) the artifact is diffable text, so a human can review a delta; (4) acceptance is a separate, human-gated act" (mech §4.4; synth §6.3) — a property of the artifact class, not an add-on. Shipped: n8n AI Builder + official MCP ("the highest-traffic prompt→config pipeline in the open world," axis-9 §1); Drupal AI's review-queue doctrine — "nothing gets pushed live automatically" (axis-9 §2); Kestra's validate-before-accept — "the flow is marked Valid when you see the proposal" (axis-9 §6); Home Assistant NL→automation-YAML "shipped 2024 to millions of installs" with local-model option (axis-x §4); Saltcorn's copilot — "cheap to ship when the config surface is already declarative" (axis-9 §5). Enabling tech: constrained decoding — "100% schema conformance vs <40%," provider-standard since (axis-9 §11). MCP itself: open spec, the transport every corpus AI feature now rides (axis-9 adjacencies). The bounds: escape-hatch prevalence, review-loop effectiveness, and C6b (business users driving LLM→config) all unproven (mech gaps 10–11; adjudication C2/C6b).
**What the corpus does not establish:** the model-serving dependency surface (which inference stacks and model weights satisfy the open-source constraint) — → B.1/B.2; and the conversational-first gap — Named gap 1.

### L10 — Security & authorship

**Corpus evidence.** The eight classes (mech §3.1; synth §5.1): no-sandbox escape hatch (class 1, the CMS/plugin default) · sandboxed DSL/restricted runtime (class 2: Notes ECL, Zope proxies, QML restricted JS, RestrictedPython, Power Fx) · interpreter-only client (class 3: SDUI/HXML/Beagle) · admission-time schema validation (class 4: Kubernetes CRDs at "industrial scale") · engine-constrained declarative graphs (class 5: BPMN core, Lowdefy operators, Scratch blocks, MPS projectional editing) · process/VM isolation (class 6: Grist pyodide, Node-RED NodeSandbox, Windmill nsjail) · self-host perimeter trust (class 7) · class-level encapsulation (class 8: OSGi — "failed its security ambition"). The four-decade learning curve: "away from sandboxing code toward not having code in the artifact at all" (mech §3.2). The authorship split — untrusted-authorship-safe vs trusted-self-host (mech §3.3) — and its sharpest counterexample: Home Assistant's deployment-posture security bill ("mechanism-safe authorship does not make a system safe"). The escape-hatch boundary: the hatch "converts the generation problem from 'emit valid structure' to 'emit valid structure AND code'" (mech §5.2). Codegen-security literature as the contrast pole (axis-9 §12–13: ~40% vulnerable Copilot output; the 61%-pass/10.5%-secure datum).
**Fresh capture pointer:** the Grist pyodide-on-Node security advisory [V] — a hard datum that *nuances the corpus's own "best sandbox story" framing*; n8n 2.x external task runners [V] — the Code-node hatch now process-isolated by default. → B.3; and Named gap 5.

### L11 — Integration & connectors

**Corpus evidence.** The connector economy is where open platforms most resemble the closed archetype they answer: Node-RED's 5000+ palette nodes (axis-5 §2); n8n's ~525 node schemas — now served to agents (axis-9 §1); Activepieces' 770+ pieces — "every one exposed as MCP tools" (axis-9 §7); Lowcoder's 60+ datasources (axis-4 §4); Zapier as the closed connector archetype (axis-8 §12); Home Assistant's integration vocabulary (axis-x §4); form.io's "forms as a service" (axis-6 §6). The structural datum: closed vocabularies are what make connectors both safe (admission/validation, mech §4.1) and servable to LLMs (node schemas as the served surface, axis-9 §1).
**What the corpus does not establish:** how connector contracts are defined/versioned at the platform level — the closed-vocabulary schema design is implied everywhere but never dissected. Named as a residual gap (part of gap 8's scope).

### L12 — Hosting, deployment & tenancy

**Corpus evidence.** Self-host perimeter trust as the open family's deployment class (mech §3.1 class 7; axis-4 throughout); multi-tenancy natively designed: Skyve ("multi-tenancy native — Docker-layer-style tenant override," axis-4 §12), Corteza namespaces (axis-4 §11), Frappe's site-per-tenant bench (axis-3 §1); Home Assistant's consumer deployment reality — "large exposed-instance counts... config freedom has a security bill" (axis-x §4); Kubernetes as the reconciliation-deployment doctrine (axis-x §1); SaaS/cloud splits as the funding pattern (Baserow premium SaaS, Grist SaaS, Frappe Cloud — axis rows throughout).
**Fresh capture pointer:** deployment shapes of the six flagship systems → B.3.

---

## PART B — THE FRESH CAPTURE (web-verified 2026-12-06)

### B.1 The candidate technologies (the collaborator's suggestions, license-verified)

**Django — Python web framework (the "batteries-included, possibly" candidate)** [V]
- **License: BSD-3-Clause** — first-party docs FAQ; governed by the Django Software Foundation (copyright aggregation via CLAs + trademark policy) — foundation-governed, no license pivot in 20+ years. The profit-hypothesis datum: a major platform sustained by a nonprofit foundation, not a commercial owner.
- **v6-era state [V]:** Django 6.0 released (background **Tasks framework** built in — "running code outside the HTTP request-response cycle without... Celery," per InfoQ; native **Content Security Policy** middleware + settings; **template partials** for component-based templating; Python 3.12–3.14). 6.0.7 security release July 7 2026; Django 6.1 current (docs URL structure [V]; 6.1.3, Nov 3 2026, latest point [V single-source — hedge]).
- **The batteries the design would inherit [H-stable, confirmed by docs structure]:** ORM + schema migrations, the auto-generated **admin UI over models**, auth (users/groups/permissions/sessions), forms + validation, template engine, URL routing, signals, cache framework, i18n — shared-nothing architecture (docs FAQ).
- **The honest boundary:** Django models are Python classes — **code-first**. Django's admin is metadata-driven *over code-defined models*; it provides **no schema-as-data layer**. The D6 read: class A (file-first by construction) for code config; no TTW schema authorship in Django itself.
- **The substrate precedent [V]:** **Wagtail** — BSD-3-Clause, Django-based CMS (Torchbox), **StreamField**: editors compose pages from typed, reorderable blocks stored as **JSON**, developers define block types in Django models underneath; **no commercial edition** ("no feature is held back for a paid tier"); LTS published (7.4 → Nov 2027). The corpus's block lineage, running on Django's substrate. And **django-streamfield** (MIT) ports the idea to plain Django admin [V]. What no captured system does: a full metadata-dictionary (DocType-class) layer on Django — Named gap 4.

**HTMX — the hypermedia library** [V]
- **License: 0BSD (Zero-Clause BSD)** — public-domain-equivalent. The creator, on the record: "my all stuff is BSD-0, which is basically public domain... there is no monetizing this. I think the good thing about that license is it takes that whole question off the table" — the cleanest profit-hypothesis-aligned governance datum in the capture.
- **State [V]:** htmx **4.0.0** stable Aug 28, 2026 (Wikipedia); 2.x remains supported ("we're going to keep 2.0 supported... just like 1.0" — creator, Big Sky DevCon 2026); the stated project direction is stability ("the future of HTMX looks very much like the present of HTMX"). Dependency-free.
- **Architecture (corpus + fresh):** HTML attributes as the composition algebra; the server renders fragments; "the app is templates in git; what-you-see-is-what-exports" (axis-6 §11 — D6 class A); end users see only HTML — the non-programmer lens is native. Escape hatch: inline scripts/events are embraced ("XSS care is on the author" — the corpus's honest line).

**Web Components — the platform standard** [V]
- **License: none needed** — a browser platform standard (Custom Elements v1, Shadow DOM v1, HTML templates, slots, ES modules), native in all evergreen browsers. Not a dependency; the specs are open W3C/WHATWG documents.
- **State [V]:** **Declarative Shadow DOM reached Baseline February 2024** (~93% of browsers worldwide; tracking Widely Available ~Aug 2026) — server-rendered shadow DOM without client JS; React 19 custom-element interop landed; `ElementInternals` in every major browser. Honest limit [V]: customized built-in elements (extending `<button>` etc.) were rejected at the spec level (WebKit) — autonomous custom elements only.
- **The vehicle [V]:** **Lit** — BSD-3-Clause, Google's Polymer lineage (Polymer 2013 → LitElement 2018 → Lit 2021), ~5KB core; "Lit doesn't define the component model — the HTML spec does... the result is an HTML element" (interoperability datum). Home Assistant's frontend is Lit-based web components [H-stable].

**Shoelace → Web Awesome — the component library (license state verified carefully, as directed)** [V]
- **Shoelace: MIT, but SUNSET** — "no active development" on the shoelace-style repo; final 2.20.1 (March 2025); remains available under MIT for existing use. A dead-but-lineage-matters row.
- **Web Awesome** (the successor, from the Font Awesome family): **Core is MIT — "that part was never negotiable"** (first-party blog) — 66–70 free components (vs Shoelace's 58), 8+ themes, CSS utilities, cascade layers, **server-side rendering support**, native element styles; active (3.10.0 June 2026; 3.11 era). **Web Awesome Pro is a COMMERCIAL license** — charts, comboboxes, and the "second library" class of components; the monorepo shows MIT but "it doesn't apply to non-free assets which are not publicly visible" (maintainer, GitHub discussion #1795 — the license-honesty nuance pinned). Migration: ~2/3 of components are `sl-`→`wa-` renames.
- **The constraint reading:** Core satisfies the open-source mandate; Pro components do not — the split must be carried as a design-time boundary (the corpus's "mixed-surface class — check which half you're depending on," synth §4.2).

**Bootstrap — the CSS/JS framework** [V]
- **License: MIT** (GitHub LICENSE, 2011–2026, verified). **State:** 5.3.9 stable (Nov 11 2026); **Bootstrap 6 in alpha** (6.0.0-alpha.1 Oct 8 2026, alpha.2 Nov 23 2026) — ESM + TypeScript direction [V via package listings].
- **What it provides [V/H]:** responsive grid, styled form controls, navigation bars, modals, hundreds of utility classes; CSS variables + utility API (since 5); color modes/dark mode via `data-bs-theme` (since 5.3); jQuery and IE dropped (since 5). The trade, stated by the source itself: "you learn a vocabulary of class names, Bootstrap supplies the design decisions."

**CQRS — the pattern and its open-source implementations** [V unless hedge-marked]
- **The pattern itself:** an open architectural pattern (no license applies) — Greg Young/Fowler-era provenance [H-stable knowledge]. The design rides CQRS as a *shape*, not a dependency.
- **Axon Framework (Java)** — core **Apache-2.0 "since 2009... through every wave of open-source relicensing"** (AxonIQ first-party): the `org.axonframework` namespace is Apache-2.0 "always"; the `io.axoniq` namespace is **commercial** — "production use is the boundary" (free for evaluation/dev). Axon Server ships free and paid editions. The namespace-as-license-signal is a governance pattern worth naming.
- **Marten (.NET event store + CQRS projections)** — **MIT**, active, 29.6M downloads / 3.4K stars [V]. "An easy solution for Event Sourcing within CQRS solutions because of its 'event store in a box' inclusion of both the event store and asynchronous projection model within one single library and database engine" — PostgreSQL as the single backing store [V, CODE Magazine]. The permissive-license reference implementation of the pattern.
- **MediatR (.NET in-process mediator — the CQRS plumbing class)** — the mid-life relicensing datum: "Earlier versions remain governed by their original open-source licenses (Apache 2.0 or MIT) and continue to be free to use under those terms"; **MediatR 13.0.0+ and AutoMapper 15.0.0+ ship under new (commercial) terms** [V — mediatr.io first-party]. The pattern's own October→Winter-class license-pivot event, inside the design's own candidate list: even a tiny in-process library is subject to governance churn — pin versions, verify per release.
- **RailsEventStore (Ruby/Rails)** — **MIT** (Arkency-maintained), active [H — stable knowledge; **not re-verified this capture**, hedge-marked]. The Ruby lane's permissive event-sourcing implementation.
- **Lagom (Lightbend, Scala/Akka)** — **Apache-2.0** [H]; **dormant/quiet** — the captured article is from its active 1.2.x era, and the framework has since receded from active development [H — hedged; status not re-verified]. A dead-but-lineage-matters row: CQRS+event-sourcing as a *framework's entire doctrine*, now quiet — the cautionary datum that pattern-frameworks fold faster than the patterns.
- **EventStoreDB → KurrentDB (the event-store database class)** — **Kurrent License v1 for the server — "not an OSI-approved open-source license"**; the Java client is **Apache-2.0** [V — third-party comparison, first-party-confirmed shape]. The infrastructure layer of CQRS trends source-available, not OSI — the same license-honesty class as Directus (BSL 1.1) and n8n (fair-code) in the prior corpus.
- **Cratis Chronicle (JVM)** — **MIT** for Chronicle and the JVM client [V]; other Cratis products retain their own license boundaries.
- **Axon Server** (completing the Axon row) — free and paid editions with different capabilities; production use is the commercial boundary [V].

**The CQRS honest close.** The pattern is open; the implementations split cleanly into (a) permissive, production-free cores — Marten (MIT), Axon `org.axonframework` (Apache-2.0), RailsEventStore (MIT, hedged), Cratis (MIT) — and (b) the commercial/source-available periphery — Axon's `io.axoniq` namespace, MediatR 13+, KurrentDB's server license. The layer the design actually needs (command/query separation as a *shape*, over ordinary storage) has no license exposure at all; the exposure lives only in prebuilt event-store infrastructure, which the shape does not require.

### B.2 The model-serving dependency surface (the conversational loop's model lane, license-verified)

The hard constraint applies to the LLM layer too — the conversational UX is the product, so the model lane must satisfy the open-source mandate. Verified:

**Inference stacks (the serving layer)** [V — 2026 comparison surveys]:

| Tool | License | Class | Note |
|---|---|---|---|
| llama.cpp | **MIT** | engine | any hardware (CUDA/ROCm/Metal/CPU); OpenAI- and Anthropic-compatible server |
| Ollama | **MIT** | dev-UX runtime | llama.cpp/MLX backends; OpenAI-compatible REST; the Home Assistant local-model precedent's engine [C: axis-x §4] |
| vLLM | **Apache-2.0** | serving engine | multi-user servers, high throughput; the production lane |
| SGLang / LMDeploy / MLC-LLM / TensorRT-LLM | **Apache-2.0** | engines | the serving long tail, all Apache-class (TensorRT-LLM NVIDIA-runtime-bound) |
| Jan / GPT4All / mlx-lm | **Apache-2.0 / MIT / MIT** | desktop UX | the non-programmer-local lane; GPT4All explicitly "non-technical users" |
| Aphrodite Engine | **AGPL-3.0** | engine | copyleft option |
| LM Studio | **proprietary (closed)** | desktop GUI | named and excluded — the lane's one closed convenience option |

The survey's own headline, verified across its table: "almost everything in it [the inference layer] is fully open source, permissively licensed" — the lane is license-clean.

**Model weights (the other half of the dependency — open-weight vs. open-source distinction enforced)** [V]:

| Model family | Weights license | The honest class |
|---|---|---|
| Qwen (3 / 3.5 / 3.6, Alibaba) | **Apache-2.0** | unrestricted; the single-GPU workhorse class |
| DeepSeek (V3 / R1 / V4, DeepSeek) | **MIT** | unrestricted; frontier-class, multi-GPU |
| GPT-OSS (20B / 120B, OpenAI) | **Apache-2.0** | unrestricted |
| Gemma (4, Google) | **Apache-2.0** | now "genuinely OSI-clean after the license change" [V survey]; earlier Gemma carried usage-guideline conditions [H] — version-dependent, verify per release |
| Phi-4 (Microsoft) | **MIT** | unrestricted |
| Mistral Small / Mistral 7B | **Apache-2.0** | unrestricted |
| OLMo (AI2), IBM Granite, Nomic Embed | **Apache-2.0** | unrestricted |
| GLM-5.1 (Zhipu) | **MIT** | unrestricted; datacenter-class [H — single survey source] |
| Llama 4 (Meta) | **Llama License (conditional)** | "the only license in this group with strings attached" — 700M-MAU cap + usage terms; **NOT OSI** — named for what it is |
| Command R+ class (Cohere) | **CC-BY-NC** | **non-commercial — excluded by the constraint** |
| Lovable/v0/Claude/GPT-class served models | closed | excluded — the API-dependent lane violates the constraint |

The design-lens datum: **the conversational loop can be satisfied end-to-end under the hard constraint** — llama.cpp/Ollama (MIT) or vLLM (Apache-2.0) serving Apache/MIT-licensed weights (Qwen, DeepSeek, GPT-OSS class), with the Home Assistant precedent already in the corpus ("NL→automation YAML... supported models including local (Ollama) — prompt→config with a privacy-respecting option, shipped, mass-adopted," axis-x §4). The capability floor is hardware-bound, not license-bound [V survey, hedged as survey-grade]: single-24GB-GPU class models now carry ~73% SWE-bench-Verified-class scores (Qwen3.6-35B-A3B, Apache-2.0); frontier-class MIT models (DeepSeek V4) need multi-GPU infrastructure. **Named, not measured:** what hardware floor yields an *acceptable conversational-UX* quality/latency for the non-programmer population — gap 7.

### B.2.1 The consolidated license table (every candidate named in this census)

| Candidate | License | The honest reading |
|---|---|---|
| Django | **BSD-3-Clause** (DSF-governed) | fully open, foundation-held, no pivot in 20+ years [V] |
| Wagtail | **BSD-3-Clause** | "no commercial edition... no license to audit" [V] |
| htmx | **0BSD** | public-domain-equivalent; creator on record: "there is no monetizing this" [V] |
| Web Components | platform standard | no license applies — browser-native [V] |
| Lit | **BSD-3-Clause** | the Web Components vehicle; Polymer lineage [V] |
| Shoelace | **MIT — SUNSET** | dead-but-lineage; remains usable under MIT [V] |
| Web Awesome Core | **MIT** | "that part was never negotiable" [V first-party] |
| Web Awesome **Pro** | **commercial** | excluded by the constraint — the split is a design boundary [V] |
| Bootstrap | **MIT** | fully open; 5.3.9 stable / 6.0-alpha [V] |
| CQRS pattern | open pattern | no license exposure in the shape itself |
| Axon Framework core | **Apache-2.0** | "since 2009... no exceptions"; namespace = license signal [V] |
| Axon Server / `io.axoniq` | free tiers + **commercial** | production-use boundary [V] |
| Marten | **MIT** | permissive, active [V] |
| MediatR ≤12 | **Apache-2.0/MIT** | free under original terms [V] |
| MediatR 13+ | **commercial terms** | mid-life relicensing datum — pin versions [V] |
| RailsEventStore | **MIT** [H] | not re-verified this capture — hedge-marked |
| Lagom | **Apache-2.0** [H] | dormant — hedged status |
| KurrentDB (EventStoreDB) | server: **Kurrent License v1 (NOT OSI)**; Java client Apache-2.0 [V] | the event-store infrastructure class trends source-available |
| Cratis Chronicle | **MIT** [V] | permissive JVM lane |
| llama.cpp / Ollama | **MIT** [V] | the local engine lane |
| vLLM | **Apache-2.0** [V] | the serving lane |
| Qwen / GPT-OSS / Gemma 4 / Mistral / OLMo / Granite weights | **Apache-2.0** [V] | unrestricted commercial use |
| DeepSeek / Phi / GLM weights | **MIT** [V] | unrestricted |
| Llama 4 weights | **Llama License** [V] | conditional — NOT OSI, named for what it is |
| PostgreSQL / SQLite | PostgreSQL License (MIT-class) / **public domain** [H — stable knowledge] | the boring, safe substrate |
| MariaDB | **GPL-2.0** (client libs LGPL) [H — stable knowledge] | copyleft server, permissive client use |
| Redis | **tri-license: SSPLv1 / RSALv2 / AGPLv3** (since 8.0, May 2025) [V] | AGPL is OSI — but governance churn is the datum |
| Valkey | **BSD-3-Clause, Linux Foundation** [V] | the Redis fork — "cannot be quietly relicensed by a single company" |
| Keycloak | **Apache-2.0** (CNCF Incubating) [V] | the identity-provider reference |
| Zitadel | **AGPL-3.0-only** (since v3; carve-outs Apache/MIT; commercial license sold) [V] | copyleft boundary attaches on modification-as-service |
| Ory / SuperTokens / Authentik | **Apache-2.0**-class [V, survey-grade] | the permissive IdP lane |
| Grist | **Apache-2.0 core** [C: axis-4 §7] | permissive core, SaaS split |
| n8n | **Sustainable Use License — fair-code, NOT OSI** [C: axis-5 §1] | carried from the prior corpus, unchanged |

License-pivot events verified *this* capture, joining the corpus's pattern list (synth §4.2): **Redis** (BSD→RSAL/SSPL 2024→+AGPL 2025; Valkey fork), **MediatR** (Apache→commercial v13), **Zitadel** (Apache→AGPL v3, 2025), **Grafana/Camunda/etc.** carried [C]. The pattern holds: *verify per release, never brand-trust* — and foundation governance (DSF, Linux Foundation, CNCF) is the structural mitigation.

### B.3 The six system layer-stacks (where the corpus lacked them)

**Frappe** [V — third-party technical sources, first-party docs]
- *Persistence:* per-site **MariaDB** (default) or **PostgreSQL**; DocType metadata hydrated from JSON; the dictionary lives in the tenant's own DB (corpus: "a DocType is itself DB data," axis-3 §1).
- *Users:* Frappe-native users + role permissions per DocType/field [C]; no external IdP required.
- *State:* `frappe.local` thread-local request context; Redis for cache, session store, and pub/sub; DocType meta cached in Redis [V].
- *Runtime:* **WSGI (Gunicorn)**, one thread per request — sync I/O; background workers via `frappe.enqueue` → **Redis Queue (RQ)**, workers boot the full Frappe runtime per job [V]; Node.js for the frontend build + the socketio server; real-time via Redis-backed pub/sub.
- *Deployment:* the **bench** — multi-tenant CLI orchestrator; Nginx reverse proxy + multi-site routing; Supervisor process management; one bench hosts many sites, each its own DB ("full data isolation," and MariaDB/Postgres sites side by side).
- *The honest autopsy (hedge-grade, third-party):* "Lose Redis and Frappe doesn't degrade gracefully — it falls over. There is no pluggable queue backend... Redis is hardcoded" — an in-memory queue means "a Redis crash or eviction loses jobs that were enqueued" [V, profiler-grade source]; ~46% framework overhead per request on a `/ping` microbenchmark [V — single-source, hedge-marked]. The design-relevant datum: the purest metadata-dictionary platform runs on a conventional LAMP-adjacent shape (web server + RDBMS + Redis + workers) — no exotic infrastructure.

**Drupal** [V]
- *Persistence:* RDBMS via its own database layer — "Drupal doesn't use an ORM because its entities are dynamic and not rigidly mapped to classes/tables... its own mini-ORM using EntityAPI" [V]; configuration as **YAML files in a sync directory** (CMI) with config-schema validation on import [C]; some entities live as YAML, not DB rows.
- *Users:* the user/roles/permissions subsystem [C]; Symfony Security component under the access system [V].
- *State:* render arrays with **cache-metadata bubbling** — the state/structure fusion that makes Drupal composition cacheable [V]; the config system as a distinct second state plane.
- *Runtime:* PHP shared-nothing web tier; **Symfony components** (routing, DI container, EventDispatcher, Validator, Twig — no bundles; modules are the unit of extension) [V]; Drupal 11.4+ converts routing to Symfony `#[Route]` attributes; 12.0 (alpha Sep 2026, stable the week of Dec 7 2026 [V, third-party — hedged]) removes deprecated code, PHP 8.5 minimum, Argon2id hashing [V].
- *Deployment:* conventional PHP web deploy; the mental model — "Entity/Bundle/Field, render arrays, cache-metadata bubbling, plugin discovery and config management are all specific to Drupal... a platform, not a framework" [V].
- *The design-lens datum:* the exemplar is a **platform over a framework** — Symfony as substrate, Drupal as the composition doctrine. The exact posture the collaborator's "Django, possibly" suggestion mirrors.

**Home Assistant** [V — first-party docs + DeepWiki source-map]
- *Persistence:* the **Recorder** — a dedicated background thread consuming events/states from an in-memory queue, persisting via **SQLAlchemy ORM** to **SQLite (default, WAL + synchronous=NORMAL)**, MariaDB ≥10.3, MySQL ≥8.0, or PostgreSQL ≥12 [V first-party].
- *Users:* built-in auth system (users, tokens, trusted networks; long-lived access tokens) [H — docs-structure, not fully re-verified].
- *State:* the architecture spine — **asyncio core + a state machine (entity states) + an event bus (every change is an event) + a services layer (service calls as the command surface)** [V]. Config lives as YAML files; the TTW UI editor writes the YAML (corpus: "the duality in production at consumer scale," axis-x §4).
- *Runtime:* single Python process, asyncio; integrations as Python components with **config flows** (TTW wizards) generating config; automations/scripts as YAML-interpreted DAGs [C + V].
- *Deployment:* Home Assistant OS/appliance model, Docker, or Python venv; consumer-grade — millions of households [C].
- *The design-lens datum:* event bus + state machine + service calls + async projection to a database is an **in-process CQRS shape** — commands (service calls) → events → derived state → projection (Recorder) — running at consumer scale, unnamed as such by its own docs. The strongest precedent that the pattern the collaborator suggested is already load-bearing in the corpus's strongest consumer system.

**n8n** [V — self-hosting guides, version-pinned]
- *Persistence:* **SQLite default; PostgreSQL for production** — and **queue mode requires Postgres** ("SQLite is not supported in queue mode... multiple processes hammering one SQLite file") [V]; workflows, credentials (encrypted via `N8N_ENCRYPTION_KEY`), and executions in the DB; binary payloads default in the DB or shared FS / S3/Azure in EE.
- *Users:* n8n-native users + RBAC tiers [C]; SSO in EE.
- *State:* workflow JSON as the source of composition state (canvas round-trip first-class [C]); execution state in the DB; the queue in Redis.
- *Runtime:* the **queue-mode shape** — one main instance (editor/API/webhooks, no production executions) + **Redis (Bull) as execution broker** + N8N workers (default concurrency 10) + **external task runners: in n8n 2.x, Code nodes run in a separate runner process** [V].
- *Deployment:* Docker Compose is the canonical self-host; every image pinned.
- *The load-bearing datum:* **the Code-node escape hatch is now process-isolated by default** (2.x task runners) — the corpus's class-7 trust-boundary critique (axis-5 §1; mech §5.2) is being answered at the platform level, the security learning curve (mech §3.2) advancing in production. Version-dependent — the census pins it to 2.x.

**Grist** [V]
- *Persistence:* each document is **one self-contained SQLite file** via a custom `@gristlabs/sqlite3` binding [V] — the document IS the artifact (corpus: "passes at document level," axis-4 §7); the **home server's metadata** in SQLite (minimal) or **PostgreSQL** (production); document versioning/attachments on S3-compatible storage [V].
- *Users:* home-server user management + **declarative Access Rules** — row/column ACLs as data (corpus: "one of the corpus's best sandbox stories," axis-4 §7).
- *State:* the **action pipeline** — typed User Actions flow from browser via WebSocket to the Node layer, forwarded to the document worker, applied to in-memory doc state, persisted to SQLite [V]; a genuine command/action architecture, CQRS-shaped at the document tier.
- *Runtime:* **Node.js 22 + TypeScript home server** (Express + custom WebSocket RPC) split from **document workers** (active-doc state, sandbox orchestration, SQLite I/O) [V]; **sandbox flavors: gVisor (Linux), Docker, pyodide (Wasm)** [V].
- *Deployment:* single Docker container for minimal use ("no external database dependency... documents as SQLite files in /persist"); production adds Postgres + Redis for multi-worker document routing [V].
- *The hard new datum — a security advisory that nuances the prior corpus:* **pyodide on Node "does not have a useful sandbox barrier"** — "if a user sets `GRIST_SANDBOX_FLAVOR` to pyodide and opens a malicious document, that document could run arbitrary processes on the server" (GHSA-7xvx-8pf2-pv5g; EUVD-2026-4212; patched 1.7.9; the pyodide flavor "was not designed for security-critical environments") [V]. The prior corpus's "pyodide WASM sandbox — one of the corpus's best sandbox stories" is **flavor-conditional**: browser-side pyodide is a boundary; **Node-side pyodide is not**; gVisor is the hardened backend. The general lesson, license-honesty's twin: **sandbox claims are deployment-flavor claims — verify per flavor, never brand-trust.**

**Kestra** [V — first-party docs/blog]
- *Persistence:* **PostgreSQL or MySQL (JDBC) as the single repository, queue, AND log store in the open-source edition** — Kestra 2.0's backend-choice doctrine: the executor needs read-your-own-write; "Postgres gives you that for free, so an Elasticsearch repository costs the executor latency" [V first-party]. H2 for dev/standalone only.
- *Users:* internal auth + namespace RBAC [C].
- *State:* YAML flows as the source of truth (the UI edits YAML [C]); execution state event-sourced in the DB with revisions; internal storage for task outputs/FILE inputs (local FS or S3/GCS/Azure when distributed) [V].
- *Runtime:* Java microservices — webserver, executor (Kafka Streams in HA mode), stateless workers (internal thread pools, horizontal scale; executor resubmits on worker failure), scheduler, indexer [V].
- *Deployment:* standalone (single JDBC DB) → medium → **HA mode = Kafka + Elasticsearch, Enterprise Edition only** [V] — the license split lands exactly at the infrastructure-scaling line; the external log store and split backends are also EE.
- *The design-lens datum:* the open-source edition runs its **entire event plane on one boring Postgres** — queue, repository, and logs — proving the CQRS/event-sourced execution model needs no exotic infrastructure below enterprise scale. The validate-before-accept loop (axis-9 §6) rides this stack.

**The B.3 cross-stack reading (three recurring architectures):** (1) **the single-database event plane** — Kestra OSS, Home Assistant's recorder, Grist's home store, n8n's Postgres: one RDBMS carrying queue/state/logs below enterprise scale; (2) **the Redis-brokered multi-process split** — Frappe (RQ workers), n8n queue mode (Bull), Grist's multi-worker routing: web tier + workers + Redis the moment execution leaves the request cycle; (3) **the async event-bus state machine** — Home Assistant's asyncio core as the purest in-process CQRS shape. None of the six requires infrastructure beyond Postgres/MariaDB + Redis + a process manager at the scales a non-programmer-facing product starts at; the license walls (Kestra EE, n8n EE) begin at enterprise HA — above, not below, the target population's needs.

---

## PART C — THE NAMED GAPS (10 — data, not failures; none padded)

1. **The conversational-first fusion gap (the head gap).** No corpus system makes conversation the *primary* composition surface: every shipped prompt→config feature is an assist inside a builder (the adjudication's C5 bound — "the market's revealed preference, so far, is assist inside a builder"; Appsmith's arc, axis-9 §3), and C6b (business users driving LLM→config creation) is unproven. The design's center — non-programmers conceiving, researching, building, and using applications *through a conversational UX* — has **components and precedents, but no model to copy**: the four-part loop, the metadata dictionary, and the exchange economy have never been fused under one conversation-first surface. The design synthesis inherits evidence for every layer *except* the fusion itself.
2. **The Django-metadata gap.** No captured system implements a Frappe-class metadata-dictionary layer (schema-as-data, TTW authoring, fixtures export) on the Django substrate. Wagtail is the nearest (StreamField JSON blocks composed by editors over code-defined models — the block lineage on Django), but it is content-block composition, not schema-as-data. The collaborator's "Django, possibly" plus the corpus's best D6 mechanism = a combination with no captured precedent; named, not padded.
3. **The export-discipline adoption gap (carried).** The prior corpus's own finding (synth §3.4): the open world has the artifacts but not always the discipline — round-trip-as-supported-workflow, delta-level granularity, and workflow economics are adoption properties. The census can list them as design requirements; whether a new system adopts them is unproven until built.
4. **The ERP-class prompt→config zero (carried).** INDEX gap 3: no first-party AI verified on the metadata-dictionary family — the theory's best-fit surface remains loop-unobserved. The design would be the family's first observed instance; there is no captured evidence on how DocType-class surfaces behave under LLM authorship in production.
5. **The sandbox-claim verification gap (new, load-bearing).** Grist's pyodide advisory [V] proves sandbox claims are **deployment-flavor-dependent**; no corpus entry documents which flavor its "sandbox story" asserts, and no independent evaluation of any claimed boundary (gVisor, nsjail, NodeSandbox "best-effort," RestrictedPython) was captured. n8n's 2.x task-runner isolation is version-pinned. Sandbox rows in this census are claim-grade, not audit-grade.
6. **The dependency-chain audit gap (new).** License verification here covers **direct candidates**; transitive supply-chain audit (every dependency's own dependency tree) is out of capture scope and unmeasured. The hard constraint ("any dependency MUST be open source") has no captured enforcement instrument at the transitive depth — a tooling gap for the build seats to price.
7. **The inference-hardware floor gap (new).** The model lane is license-clean and capability-rich [V], but no captured data establishes the minimum hardware on which a schema-conformant conversational model runs at acceptable latency/quality *for the non-programmer interaction pattern* (multi-turn, correction, diff narration). The captured capability/hardware pairs (24GB single-GPU Apache models; multi-GPU MIT frontier) are survey-grade, not UX-grade.
8. **The connector-contract gap (new).** Closed connector vocabularies are the corpus's safety-and-LLM-serving mechanism (n8n's ~525 served node schemas, Activepieces' pieces), but no captured source dissects the **contract layer itself** — how node/piece schemas are defined, versioned, validated, and served. The design's own schema format has exemplar *deployments* but no captured exemplar *spec*.
9. **The review-UX gap (carried, extended).** Mech gap 11 (review-loop effectiveness unmeasured) extends here: nothing captures what the **review surface itself looks like for the target population** — a diff view is a developer artifact; the conversational target sees only the chat. What affordance shows a non-programmer "what the AI is about to change, and whether it's safe" has no captured precedent beyond Kestra's "Valid when you see the proposal" badge (axis-9 §6). Both effectiveness and *form* are open.
10. **The vernacular-ecosystem and instrument gap (carried, narrowed).** INDEX gap 5 stands — the target population is "regular humans," not English-speaking ones, and the reach evidence is English-biased; a conversation-first platform inherits the i18n question at its surface layer, unmeasured. Plus this seat's own instrument datum: the `question` tool named in the ask is absent from this session's pack surface (noted at session start) — the census ran without it; named for the record, no workaround was needed.

## CLOSING — THE CENSUS'S HEADLINE FINDINGS (one paragraph, for the effort record)

The design-space census enumerates twelve implementation layers and finds the prior corpus's ground maps onto them with two load-bearing inheritances — the artifact/state-placement doctrine (L5/L6: the six export classes; "the D6 test is really a test of where state lives") and the closed-vocabulary component model with its exchange economies (L7: the five lineages converging on "named record, typed fields, rendering/behavior rules") — while the fresh capture establishes that the collaborator's suggested stack is license-clean end-to-end under the hard constraint: Django (BSD-3, v6.x era with built-in background tasks and native CSP, foundation-governed for 20+ years, with Wagtail proving the block lineage runs on its substrate), htmx (0BSD, 4.0, "there is no monetizing this" on the record), Web Components (platform-native, Declarative Shadow DOM Baseline since Feb 2024, Lit BSD-3 as the vehicle), Web Awesome Core (MIT, "never negotiable") with the Pro commercial split named as a boundary, Bootstrap (MIT), and CQRS implementable entirely from permissive parts (the pattern itself open; Marten MIT, Axon core Apache-2.0) with the cautionary datums in the periphery (MediatR 13+'s mid-life relicensing, KurrentDB's not-OSI server license, Zitadel's AGPL pivot) reinforcing the license-honesty law the prior corpus established; the model lane is fully open-source-satisfiable (llama.cpp/Ollama/vLLM under MIT/Apache serving Apache/MIT weights — Qwen, DeepSeek, GPT-OSS class — with the Home Assistant local-model precedent already in the corpus); the six flagship stacks show three recurring architectures (the single-Postgres event plane, the Redis-brokered web/worker split, the asyncio event-bus state machine — none requiring infrastructure beyond an RDBMS + Redis at the target population's scale, with license walls starting only at enterprise HA); and two new hard datums nuance the prior corpus — Grist's pyodide-on-Node advisory (sandbox claims are deployment-flavor-dependent: the browser-side boundary is real, the Node-side one is not, gVisor is the hardened backend) and n8n 2.x's external task runners (the Code-node escape hatch now process-isolated by default). Ten gaps are named, headlined by the conversational-first fusion gap: every layer has evidence, but the fusion — a conversation-first, profit-free, open-source composable platform for non-programmers — has components and precedents, not a model; the design synthesis proceeds from ground that is mapped everywhere except at its own center.

---

*End of artifact. `discover/design-space-census.md` complete. Method: full corpus read (15 files) + 14 web-verified search batteries, every claim source-marked [V]/[H]/[C]; hedge-marked where not verified; dead projects retained; no verdicts, no build recommendations — the census layer only; the design synthesis belongs to the downstream seats. Seat: tansa (探査), packet `discover/design-space-census`, capture date 2026-12-06.*
