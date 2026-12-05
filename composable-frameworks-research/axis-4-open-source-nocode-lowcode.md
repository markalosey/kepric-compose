# Axis 4 — Open-source no-code/low-code builders (15 entries)

**1. Appsmith** — 2019→ | Apache-2.0 + EE | active
- compose: canvas widgets bound to datasource queries + JS objects.
- config: app definitions server-side (Mongo) — **appsmith CLI export/import** yields per-app JSON (versioned artifact).
- export (D6): passes — TTW canvas → JSON → git.
- reach: developer-adjacent internal-tool builders.
- security: RBAC/granular access; apps run client+server against your DBs (trust boundary at self-host).
- llm: app JSON declarative; AI arc captured in axis 9 (assistant-era, datasource retired 2026).
- src: appsmith.com; github.com/appsmithorg/appsmith.

**2. Budibase** — 2019→ | GPL-3.0 core + paid cloud/EE | active
- compose: screens (auto-generated CRUD from datasources), automations, internal DB or SQL/API.
- config: app defs in CouchDB; export/backup features + git-sync era tooling.
- export (D6): half-to-pass (export exists; product is DB-resident).
- reach: strong for internal CRUD apps (IT + ops).
- security: RBAC, SSO tiers; automation JS server-side.
- llm: JS code-gen assist + auto-CRUD (deterministic), explicitly NOT prompt-to-app (axis 9).
- src: budibase.com; github.com/Budibase/budibase.

**3. ToolJet** — 2021→ | AGPL-3.0 (moved from GPL-3.0 2021) | active (3.x-lts through 2026)
- compose: widgets + queries + JS (Appsmith-class).
- config: app JSON server-side; export via CLI/API.
- export (D6): passes.
- reach: internal-tool builders.
- security: app-level RBAC; proxy-only data flow noted by reviewers.
- llm: in-builder AI assistant (NL→query/JS class; not prompt→app).
- src: tooljet.com; github.com/ToolJet/ToolJet.

**4. Lowcoder** — 2022→ (continues abandoned OpenBlocks, final release Mar 2023) | AGPL-3.0 | active (2.7.x "Renaissance", Oct 2026)
- compose: apps + **composables** (reusable component blocks); 120+ components, 60+ datasources.
- config: DB-resident + JSON export.
- export (D6): passes.
- reach: internal + customer-facing portals.
- security: RBAC; self-host perimeter.
- llm: JSON app defs.
- src: lowcoder.dev; github.com/lowcoder-org/lowcoder.

**5. NocoDB** — 2019→ | AGPL-3.0 | very active
- compose: spreadsheet-over-SQL; views (grid/gallery/form/kanban) + API/webhooks; data stays in your DB.
- config: metadata in its own tables; project export partial.
- export (D6): half.
- reach: business users (Airtable-refugee UX).
- security: RBAC + API tokens; good data posture.
- llm: view/field JSON declarative.
- src: nocodb.com; github.com/nocodb/nocodb.

**6. Baserow** — 2020→ | MIT core + premium SaaS | active
- compose: database + views + **application builder** (2024+: pages/components over Baserow data — a CMS→app-builder move).
- config: DB-resident; snapshot/export mechanisms.
- export (D6): half.
- reach: business users.
- security: RBAC; self-host.
- llm: JSON configs.
- src: baserow.io; gitlab.com/baserow/baserow.

**7. Grist** — 2019→ (open-sourced ~2021) | Apache-2.0 core + SaaS | active
- compose: documents (SQLite-backed) — pages of linked views; columns with **Python formulas executed in a WASM sandbox (pyodide)**; **Access Rules** — declarative row/column ACLs.
- config: the document is the artifact (SQLite + JSON); full-doc download.
- export (D6): passes at document level (binary SQLite; diffable via tooling).
- reach: spreadsheet-fluent users.
- security: real formula sandbox + declarative ACLs — one of the corpus's best sandbox stories.
- llm: declarative rules; formulas are constrained Python.
- src: getgrist.com; github.com/gristlabs/grist-core.

**8. Saltcorn** — 2020→ | MIT (Saltcorn Collective Ltd) | active-small (1.6.x 2026)
- compose: tables/fields/views built TTW in admin (views generate pages); plugins; multi-tenant.
- config: Postgres metadata rows; **packs** (export/import bundles of an entire app).
- export (D6): passes — pack export is the artifact.
- reach: solo/small no-code (honest self-positioning: "don't expect Bubble").
- security: roles; server-rendered; **1.6.1 added a visual workflow editor + loop-based AI copilot** (axis 9).
- llm: pack JSON.
- src: saltcorn.com; github.com/saltcorn/saltcorn.

**9. AppFlowy** — 2021→ | AGPL-3.0 + paid cloud | very active
- compose: Notion-alternative: document blocks + databases/boards (Rust/Flutter).
- config: block trees (protobuf-based); AI features native (closed-model, self-hostable).
- export (D6): partial (local-first data files).
- reach: end users.
- security: local-first posture; self-host.
- llm: block model; **AppFlowy AI** shipped (RAG/editing class).
- src: appflowy.io; github.com/AppFlowy-IO/AppFlowy.

**10. AFFiNE** — 2022→ | MIT (client/editor, BlockSuite) + MPL-2.0 (CE server) + source-available EE license | very active (0.27.x checked Nov 2026)
- compose: docs+whiteboard hybrid — blocks on edgeless canvases and in pages; "everything is a block" (Notion+Miro alternative).
- config: local-first block trees (CRDT/y-octo); self-host Docker stack; sync server is the EE-licensed part.
- export (D6): half — local-first data on disk; server state (permissions/collab) not a clean text artifact.
- reach: end users (knowledge workers).
- security: local-first; no component-level sandbox (document platform, not app platform).
- llm: **AFFiNE AI** shipped (write/refine docs, mind maps, presentations; closed-model cloud tier — content-gen, not config-gen).
- src: affine.pro; github.com/toeverything/AFFiNE.

**11. Corteza** — 2019→ (Crust Technology) | AGPL-3.0 CE + paid | active
- compose: modules (TTW schema builder: fields, layouts) → auto record pages, charts, workflows; **apex** — Zapier-class automation builder; messaging.
- config: module defs server-side (Postgres); admin UI TTW.
- export (D6): half — backup/export tooling; no clean per-app text artifact.
- reach: admins/consultants (self-hosted Salesforce-alternative positioning).
- security: RBAC at namespace/module/record level; self-host perimeter.
- llm: module/flow JSON declarative; no first-party prompt→config at capture.
- src: cortezaproject.org; github.com/cortezaproject/corteza.

**12. Skyve** — 2013→ | LGPL-2.1 (forced by patched Hibernate; acknowledged in FAQ) | active-small
- compose: **XML metadata documents + views** — the platform interprets declarations at runtime: generates persistence, UI, security, schema evolution ("Instead of generating thousands of lines of code that must be audited, applications are declared in concise XML metadata" — its own README).
- config: XML files, statically validated on every build.
- export (D6): passes by construction (file-first declarations).
- reach: developers (claims "no coding experience required"; Java deploy reality).
- security: automatic by platform design (roles at document/customer/tenant level; multi-tenancy native — Docker-layer-style tenant override model).
- llm: **unsolicited axis-9 datum** — the README explicitly markets the metadata model as giving "both human developers and AI agents immediate, deterministic feedback on correctness"; named as a scheme-breaker in INDEX.
- src: skyve.org; github.com/skyvers/skyve.

**13. JMix (ex CUBA Platform)** — CUBA 2008→ (open-sourced Apache-2.0 2016) → Jmix 2021→ | Apache-2.0 framework + commercial Studio | active (Jmix 2.x)
- compose: data model (JPA entities) → Studio visual designers (screen designer, BPMN, data model diagram); full-stack Spring Boot apps with add-ons (reporting/BPM made OSS).
- config: code-first (Java + XML screen descriptors) generated by Studio.
- export (D6): passes by construction.
- reach: Java developers (enterprise).
- security: row-level roles resource roles; standard Spring security integration.
- llm: ships **AI-assisted migration templates designed for Claude Code** (jmix-migration-from-cuba-platform — "AI agents" named as the intended user) — an axis-9-adjacent datum: prompt-driven tooling targeting a codebase.
- src: jmix.io; github.com/jmix-framework/jmix.

**14. Yao** — 2022→ | **modified Apache-2.0** (trademark/branding retention + commercial-license conditions; NOASSERTION-grade) | active (2026 commits)
- compose: JSON "DSL" describes DB models, APIs, dashboards, flows — Go engine interprets; flow-based-programming heritage.
- config: JSON files first-class ("describe dashboards by JSON").
- export (D6): passes by construction.
- reach: developers (Go/JS).
- security: engine-process boundary; built-in admin/RBAC; no extension sandbox claims.
- llm: JSON-first design explicitly marketed for AI use cases ("Suitable for AI..."); Yao Agents positioning — prompt→JSON plausible, no shipped product verified.
- src: yaoapps.com; github.com/YaoApp/yao.

**15. Amplication** — ~2021→ | Apache-2.0 core (badge) + `ee/` under separate terms (license field NOASSERTION — the split is real; hedge noted) | active
- compose: data models defined TTW → **generates Node.js/.NET backend code** (REST/GraphQL APIs, auth, RBAC, Prisma); not a runtime-config engine — a generator.
- config: model-driven design → generated code artifacts in your git repo.
- export (D6): passes (the artifact is committed code) — but the composition unit is *code output*, the explicit contrast class for the lens.
- reach: developers.
- security: generated auth/RBAC (enterprise-grade claims); code becomes yours (audit responsibility follows).
- llm: markets itself as "AI platform turns ideas into production-ready code in minutes" — prompt→**code**, the corpus's cleanest contrast case for the prompt→config theory (captured, not adjudicated).
- src: amplication.com; github.com/amplication/amplication.

*Adjacencies (named, not entries): **NocoBase** (AGPL-3.0, very active, plugin-first no-code platform — recorded here as an adjacency despite first-tier candidacy; a capture-grain judgment call made explicit rather than silently dropped); Illa Cloud (open-source AI-agent dev platform, smaller); Rowy (Firebase-admin UI, semi-dormant); open-source siblings of closed builders live in axis 8 (Retool/PowerApps classes); Skyve-class metadata platforms cross-ref axis 9.*
