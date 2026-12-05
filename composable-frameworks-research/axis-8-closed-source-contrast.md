# Axis 8 — Closed-source contrast (23 entries — ALL CLOSED; the appendix the open inventory is read against)

**1. Retool** — 2017→ | **CLOSED** (proprietary; free tier) | very active
- compose: drag-drop widgets on a canvas + JS IDE escape hatch; the internal-tool archetype the whole axis-4 open family answers.
- config: app definitions server-side; query editor (SQL/API) + transformer JS.
- export (D6): weak — revision history and limited export; no first-class git artifact.
- reach: developers + ops (the "SQL person builds the admin panel" class).
- security: granular permissions, self-hosted enterprise deploy option, audit logs — the closed benchmark for the open builders.
- llm: **Retool AI shipped** (AI-assisted query/component generation; the agents-era features) — prompt→config-class inside the platform.
- src: retool.com.

**2. Mendix** — 2005→ | **CLOSED** (Siemens-owned since 2018) | very active
- compose: visual modeler (domain model, pages, logic) — the academic-MDD dream with corporate reach; App Store components.
- config: model in proprietary storage; **Model SDK + Platform APIs** expose the model as manipulable structures.
- export (D6): half-pass — model export/tooling exists (package + SDK), not a clean text diff.
- reach: the enterprise "citizen developer" program class (Mendix Academy, co-creation programs).
- security: built-in RBAC; cloud or virtual-private-cloud deploys.
- llm: Mendix AI (logic assistance, best-practice checks) shipped.
- src: mendix.com.

**3. OutSystems** — 2001→ | **CLOSED** | very active
- compose: Service Studio visual development (data model, UI flows, logic) → generated .NET/Java apps.
- config: OML model packages; generated-code download exists.
- export (D6): half — the model is the artifact (proprietary); generated source export is the escape.
- reach: enterprise developers + business analysts paired.
- security: platform-managed runtime (the vendor owns the security surface).
- llm: OutSystems AI Mentor system (code-quality, architecture guidance) — assist-class.
- src: outsystems.com.

**4. PowerApps + SharePoint (Microsoft)** — PowerApps 2015→, SharePoint 2001→ | **CLOSED** (M365 ecosystem) | very active
- compose: canvas apps (pixel builder) + model-driven apps (Dataverse metadata-driven UI); SharePoint pages/web parts TTW; Power Automate flows; **Power Fx** (the Excel-like formula language — its compiler open-sourced **MIT**, the one open fragment; cross-ref axis-9).
- config: app definitions cloud-side; **Power Platform CLI source-format export (YAML!)** unpacks canvas apps into diffable files — the tooling-mediated pass.
- export (D6): passes via CLI round-trip (unpack/pack; solution layering) — the closed world doing CMI.
- reach: the world's largest citizen-developer population by license count.
- security: Dataverse row-level security, DLP policies — enterprise-grade by default.
- llm: **Copilot in PowerApps shipped 2023** (NL→app scaffolding); NL→Power Fx generation — Microsoft is the closed world's most-committed prompt→config player.
- src: microsoft.com/power-platform.

**5. AppSheet** — 2014→ (Google-acquired 2020) | **CLOSED** | very active
- compose: apps inferred from a sheet/schema; behavior columns + expressions (a mini declarative DSL).
- config: app definitions cloud-side; expression language in column configs.
- export (D6): weak — partial schema export via tooling; no clean artifact.
- reach: spreadsheet-fluent business users (Google's no-code bet).
- security: AppSheet policy controls (data-loss rules, domain restriction).
- llm: Gemini-era NL app creation (prompt→app scaffold) shipped.
- src: appsheet.com.

**6. Airtable** — 2012→ | **CLOSED** | very active
- compose: relational base + views + **Interface Designer** (TTW app UIs over bases); Automations; extensions.
- config: base schema cloud-side; scripting extension (JS).
- export (D6): weak — API-readable, not a versioned text artifact.
- reach: the business-user standard (the product the axis-4 database family (NocoDB/Baserow/Grist) is explicitly "the open alternative to").
- security: granular field/record permissions in enterprise tiers.
- llm: **Cobuilder shipped 2024** (prompt→base scaffolding); AI fields (content-class).
- src: airtable.com.

**7. Notion** — 2016→ | **CLOSED** | very active
- compose: blocks all the way down (page = block tree); synced databases; API (2021).
- config: cloud-resident block trees; templates (the composition-exchange economy — installable page structures).
- export (D6): half — markdown/CSV content export; structure export via API only.
- reach: universal knowledge-worker adoption.
- security: workspace/enterprise controls; no block-level sandbox (blocks are content).
- llm: **Notion AI** (content generation/Q&A — the canonical content-class, not config-gen).
- src: notion.so.

**8. Webflow** — 2012→ | **CLOSED** | very active
- compose: visual canvas → **clean HTML/CSS/JS export**; CMS collections (schema + editor-configurable templates); the "visual code generation" flagship.
- config: site definitions cloud-side; the generated artifact IS inspectable code.
- export (D6): **passes** — static-site export (a paid-tier capability historically); the composition surfaces as real code.
- reach: designers/marketers (the business-user reach claim Webflow built its brand on).
- security: hosting-side (export breaks the tether).
- llm: **Webflow AI / AI Labs** (prompt→site generation) shipped 2025-era.
- src: webflow.com.

**9. Bubble** — 2012→ | **CLOSED** | very active
- compose: full-stack no-code: visual page editor + workflow editor + built-in DB; plugins (the component economy).
- config: app definition cloud-side; workflow logic as configured step trees.
- export (D6): half — app export exists (JSON archive) as a large opaque artifact; not diff-clean.
- reach: founders/non-coders shipping real products (the no-code startup economy's home).
- security: app-level privacy rules (row-level data constraints — notable for a closed product).
- llm: Bubble AI (workflow/copy assistance) shipped.
- src: bubble.io.

**10. Salesforce Lightning / App Builder** — platform 1999→, Lightning 2015→ | **CLOSED** (the closed appendix's heavyweight) | very active
- compose: metadata all the way down — objects/fields/layouts/Lightning pages (drag-drop in App Builder)/Flows (declarative automation); Apex escape hatch.
- config: **Metadata API: every TTW build is exportable XML**; sfdx source tracking (diffs between org and repo) — the strongest D6 pass in the closed world.
- export (D6): **passes fully** — org→repo→org round-trip is the supported workflow ("source of truth in git").
- reach: admins as a profession (the only ecosystem where "business analyst" is a config-authoring career).
- security: profiles/permission sets/field-level + declarative sharing rules (the enterprise gold standard for config-layer security).
- llm: **Agentforce/Einstein** (NL→flow/agent configuration; agents acting on org metadata) — the closed world's flagship prompt→config push.
- src: developer.salesforce.com. **INDEX breaker #1: the corpus's best export story lives here.**

**11. ServiceNow** — 2004→ | **CLOSED** | very active
- compose: everything-as-metadata: forms, lists, workflows (Flow Designer), ACLs; App Engine TTW; the store.
- config: platform metadata; **Update Sets** — XML export of config deltas between instances (dev→prod promotion as versioned artifact).
- export (D6): passes at delta level (the closed enterprise answer to CMI).
- reach: IT admins/consultants (the enterprise service-desk composition class).
- security: ACL model down to field level; the platform IS the security product.
- llm: Now Assist (generative flows/text) shipped; agentic features announced.
- src: servicenow.com.

**12. Zapier** — 2011→ | **CLOSED** | very active
- compose: Zaps (trigger + steps); the SaaS-connector archetype axis-5's open family is defined against.
- config: step configs cloud-side; formulas-lite.
- export (D6): weak — shareable templates; no user-owned artifact.
- reach: the business-user automation default (the reach benchmark n8n/Activepieces name in their pitches).
- security: app-credential vaulting; enterprise DLP tiers.
- llm: **Zapier AI** (NL→zap; agents; **Zapier MCP shipped 2025** — every zap an MCP tool: the closed world racing to the same agent-config place as n8n).
- src: zapier.com.

**13. Make (ex Integromat)** — 2012→, rebranded 2021 | **CLOSED** | very active
- compose: visual scenario canvas (flow-by-wire UI) + functions.
- config: scenarios cloud-side; **Blueprint export — scenario JSON** (import/export between accounts).
- export (D6): passes at artifact level (the blueprint is the artifact).
- reach: ops/automation consultants.
- security: connection-scoped credentials; team tiers.
- llm: Make AI (scenario assistance) shipped.
- src: make.com.

**14. Framer** — 2014→ (design tool; Sites product 2022→) | **CLOSED** | very active
- compose: canvas→React sites; CMS; components/overrides (React escape hatch).
- config: cloud-side site trees; **code export** for sites tiers.
- export (D6): passes at site level (React code output).
- reach: designers (the marketing-site business-user class).
- security: hosting-tier.
- llm: **Framer AI** (prompt→page/site generation) shipped.
- src: framer.com.

**15. Glide** — 2018→ | **CLOSED** | very active
- compose: apps generated over sheets/Big Tables; data editor + layout editor; actions.
- config: cloud-side app defs; computed columns (expression-based).
- export (D6): weak.
- reach: small-business owners (the "app from your spreadsheet in an afternoon" class).
- security: row-level security rules; privacy filters.
- llm: Glide AI (AI columns; NL action authoring) shipped.
- src: glideapps.com.

**16. Pegasystems (Pega)** — 1983→ | **CLOSED** | very active
- compose: **rules — the original business-rules-driven platform**: every artifact (flows, decision rules, UI sections) is a rule instance with versioning; case management; Pega Express low-code.
- config: rules DB; application packages exportable (XML archives).
- export (D6): half-pass at package level; per-rule export via tooling.
- reach: enterprise business architects (the "directly capture the objective" doctrine — the oldest continuous composable-platform lineage in the corpus).
- security: role-based access on rules; audit-everything heritage.
- llm: Pega GenAI (prompt→case/flow scaffolding) shipped.
- src: pega.com.

**17. Appian** — 1999→ | **CLOSED** | very active
- compose: process models (BPMN-class) + **SAIL — a genuine declarative interface language** (interface XML → rendered UI) + records.
- config: application packages (XML/zip export) — artifact-level versioning supported.
- export (D6): passes at package level.
- reach: enterprise process teams.
- security: the process engine enforces permissions by design (declarative ACLs in interfaces).
- llm: Appian AI (NL→interface/flow drafts) shipped.
- src: appian.com.

**18. Quickbase** — 1999→ (Intuit spinout) | **CLOSED** | active
- compose: DB-first no-code: tables/fields/forms/roles + pipelines (automation).
- config: cloud-side schema; formula fields.
- export (D6): weak (API-only artifact).
- reach: operations teams in construction/manufacturing (the unglamorous durable install base).
- security: **fine-grained field-level/record-level permissions — historically ahead of the open family**.
- llm: Quickbase AI (2024-25 era, NL→app assistance) shipped.
- src: quickbase.com.

**19. Zoho Creator** — 2005→ | **CLOSED** | very active
- compose: forms + Deluge (their JS-like scripting DSL — a constrained language worth naming for the lens) + workflows.
- config: app definitions; application backup export (proprietary DAT format).
- export (D6): weak (proprietary artifact).
- reach: SMB ops (the world's largest low-code install base by seats per-dollar).
- security: per-form/field permissions.
- llm: Zia AI assistance in the builder shipped.
- src: zoho.com/creator.

**20. Builder.io** — 2019→ | **CLOSED platform + OSS fragments** (Mitosis, Qwik, and more are MIT — the hybrid posture) | very active
- compose: visual editor over existing codebases; content-as-JSON; generation to code (Mitosis inside).
- config: content JSON + component registry.
- export (D6): passes (JSON + codegen outputs).
- reach: developers + marketers (the "give editors a canvas over your components" class).
- security: your-runtime model.
- llm: **Visual Copilot** (Figma/code generation, AI-driven) — generation-to-code is the product thesis.
- src: builder.io.

**21. Craft CMS** — 2013→ (Pixel & Tonic) | **CLOSED (source-available, paid license; free developer tier)** | very active (5.x)
- compose: content modeling (entries/fields/Matrix — the field-composition craft-culture); GraphQL headless.
- config: **Project Config — YAML export of schema/settings** (shipped 3.5+) — the D6 pass.
- export (D6): passes (project.yaml round-trip is the documented workflow — a closed-license product running an open-world config discipline).
- reach: developers + content teams (agency staple).
- security: user/permission modeling; no plugin sandbox (PHP).
- llm: none first-party at capture.
- src: craftcms.com.

**22. kintone** — 2011→ (Cybozu) | **CLOSED** | very active
- compose: TTW app building from DB + forms + process management; JavaScript/API customization escape hatch; the Japanese no-code anchor (the corpus's one vernacular-ecosystem entry — the INDEX gap honored by inclusion).
- config: app definitions cloud-side; app templates export/import (proprietary).
- export (D6): weak (template-level only).
- reach: the Japanese business default (millions of seats; civil-service deployments).
- security: department/record access control built into the composition model.
- llm: kintone AI features (2025-era, NL app assistance) shipping.
- src: kintone.com.

**23. FlutterFlow** — 2020→ | **CLOSED** (free tier; paid plans) | very active
- compose: visual builder over Flutter — widget trees, logic builder, Firebase bindings.
- config: project cloud-side; **clean Dart/Flutter code export** (the escape hatch that defines the product).
- export (D6): passes via code export (the composition artifact is generated source — the code-output class, the lens's contrast pole).
- reach: non-coders shipping real mobile apps.
- security: app-level (generated runtime).
- llm: **FlutterFlow AI shipped 2023+** (prompt→app scaffolding; AI-assist) — prompt→**code**, captured not adjudicated.
- src: flutterflow.io.

*Adjacencies (named, not entries): **Oracle APEX** (closed, free-with-DB, active — the 4GL lineage's living descendant, with a real D6 pass via app export as SQL; cross-ref axis-7 adjacencies); Stacker/Softr (Airtable-surface app builders, closed); Typeform/Jotform (closed form-SaaS — the Tripetto/SurveyJS commercial class); Microsoft Power Automate (closed workflow sibling of PowerApps; the RPA-adjacent pole with UiPath); AWS Honeycode (closed, DEAD 2024) and Google App Maker (closed, DEAD 2020) — the closed no-code failures; **Lovable / Bolt.new / v0** — the closed prompt-to-code platforms themselves (the vibe-coding frontier; cross-ref axis-9 security findings — where the lens's contrast is live); Builder.ai's 2024 collapse (the "AI builds your app" SaaS failure datum — hedged, capture-grade).*
