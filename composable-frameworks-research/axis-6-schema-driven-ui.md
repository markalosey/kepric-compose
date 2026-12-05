# Axis 6 — Schema-driven + server-driven UI, form/page builders (21 entries)

**1. react-jsonschema-form (rjsf)** — 2015→ (Mozilla-origin; community `rjsf-team`) | MIT | active (5.x)
- compose: forms generated from **JSON Schema** + uiSchema (widget/layout hints); themes as renderers.
- config: JSON files — the schema IS the form.
- export (D6): passes by construction (file-first).
- reach: developers embedding forms; business users never touch the JSON.
- security: schema validation of input; rendering in app context (no isolation — forms are data, not code).
- llm: JSON Schema is the canonical LLM target class; trivially paired with structured outputs (axis 9).
- src: github.com/rjsf-team/react-jsonschema-form.

**2. JSON Forms** — 2017→ (REWE digital) | MIT | active
- compose: JSON Schema + UI Schema → React/Angular/Vue/Svelte forms; renderer-registry composition.
- config: two declarative JSON documents.
- export (D6): passes (file-first).
- reach: developers.
- security: validation via schema; declarative layout (no code paths in config).
- llm: declarative pair — clean constrained target.
- src: jsonforms.io; github.com/eclipsesource/jsonforms.

**3. FormKit** — 2021→ (Vue 3) | MIT core + paid Pro (inputs/themes) | active
- compose: schema-driven form generation (JSON schemas → forms with validation rules baked into the schema); custom inputs composables.
- config: JSON schema files; auto-generation APIs.
- export (D6): passes.
- reach: Vue developers; schema authoring is dev-adjacent.
- security: declarative rules; message-driven validation (no eval in the rules engine for standard rules — custom rules are code).
- llm: FormKit ships **experimental AI schema generation** (`@formkit/ai`) — JSON-schema-in, form-schema-out (axis 9 cross-ref).
- src: formkit.com; github.com/formkit/formkit.

**4. Formly** — 2015→ (Angular-first, then multi-framework) | MIT | active (v7)
- compose: forms declared as configuration objects (field configs: type, props, validation, expressions).
- config: typed JSON/TS config in code.
- export (D6): passes (config-as-code).
- reach: developers.
- security: expression class options (the async expressions are JS-in-config — an escape hatch worth naming).
- llm: config-object shape is schema-friendly.
- src: formly.dev; github.com/ngx-formly/ngx-formly.

**5. SurveyJS** — 2015→ (Devsoft Baltic) | OSS core libraries (MIT) + commercial builder/dev-suite tiers | active
- compose: surveys as **JSON definitions**; builder UI generates the JSON; runners render; analytics server optional.
- config: JSON survey schema (file-first; builder TTW).
- export (D6): passes — TTW builder emits versionable JSON.
- reach: business users in the builder; the strongest form-axis TTW export pairing.
- security: declarative logic (visibleIf etc.) — validated JSON, not code.
- llm: survey JSON is a natural prompt→config target.
- src: surveyjs.io.

**6. form.io** — 2014→ | MIT renderer (formio.js) + closed SaaS/enterprise platform | active
- compose: forms + submissions as JSON resources via API; the "forms as a service" original (drag-drop builder → JSON → embed/renderer).
- config: JSON form schemas on the platform or self-hosted server (open-source core server exists).
- export (D6): passes at schema level.
- reach: developers + power users in builder.
- security: declarative action system (the action engine executes configured actions — actions are platform-defined, not arbitrary code).
- llm: JSON-native; prompt→form-schema is trivially available (community AI-generation posts).
- src: form.io; github.com/formio/formio.js.

**7. Tripetto** — 2014→ (Tripetto B.V., Amsterdam) | Form runners MIT; FormBuilder SDK source-available — free for evaluation, paid license for select production uses (from €325/mo); Studio SaaS + WordPress plugin freemium | active
- compose: **storyboard (flowchart) form building** — branches as graph nodes; blocks (question types) pluggable.
- config: form definitions as JSON artifacts; runners render autoscroll/chat/classic from the same definition.
- export (D6): passes — the definition is an exportable JSON document.
- reach: form designers (the flowchart model is genuinely non-technical).
- security: definition JSON validated by runners; no code execution in definitions.
- llm: flowchart JSON — structure as data; no first-party AI at capture.
- src: tripetto.com.

**8. LimeSurvey** — 2003→ (as PHPSurveyor) | GPL-2+ | active (6.x)
- compose: surveys via TTW admin (questions, groups, conditions, quotas); expression engine (EM — a small evaluated DSL for logic).
- config: DB rows; import/export of survey structures (archive formats).
- export (D6): half — export exists but archive-shaped, not clean text-diff.
- reach: survey admins (genuinely non-technical).
- security: PHP app; EM sandboxed expression scope; permission model on surveys.
- llm: structure exportable, logic DSL is niche.
- src: limesurvey.org; github.com/LimeSurvey/LimeSurvey.

**9. Orbeon Forms / XForms** — XForms W3C spec 2003/2009 (open standard); Orbeon 2004→ | Orbeon: AGPL community + commercial PE | active-ish (niche) | XForms lineage alive in ODK-class tooling
- compose: **declarative form language** (model + instance + bindings + UI controls) — the pre-JSON-Schema schema-driven form standard, genuinely the intellectual ancestor of rjsf-class tools.
- config: XML documents; server executes the model.
- export (D6): passes (XML file-first).
- reach: government/enterprise form specialists.
- security: declarative model — no code in the form; engine enforces validity/submission constraints (a constraint-by-construction story).
- llm: XForms XML declarative.
- src: w3.org (XForms); orbeon.com.

**10. Siren + HAL (hypermedia types)** — HAL (IETF draft, ~2012) & Siren (2012+) | open specs (no license class needed); Collection+JSON inline | settled (specs quiet, influence durable)
- compose: hypermedia = **controls (affordances) delivered as data** — links/forms/actions the client renders; the REST purist's server-driven UI.
- config: JSON media types; API responses ARE the composition surface.
- export (D6): n/a-as-artifact (server-rendered state); the *interface definition* is versionable.
- reach: API developers.
- security: affordances constrain what clients can do by construction (the "why hypermedia is safe" argument — captured, not adjudicated).
- llm: hypermedia affordances as structured action vocabularies.
- src: tools.ietf.org/html/draft-kelly-json-hal; github.com/kevinswiber/siren.

**11. htmx** — 2020→ (Carson Gross; intercooler.js 2013→) | Zero-Clause BSD (0BSD) | very active (2.x; hypertext class)
- compose: **HTML attributes as the composition algebra** (hx-get/post/swap...) — the server renders UI fragments; hypermedia-as-state.
- config: server templates (files) + attribute vocabulary; no client build step.
- export (D6): passes — the app is templates in git; what-you-see-is-what-exports.
- reach: developers; end users see only HTML.
- security: swaps constrained by declared attributes, but **inline scripts/events are an explicit escape hatch** (htmx embraces HTML's power — XSS care is on the author); no sandbox claims.
- llm: HTML+attributes is the lowest-barrier generative target of the corpus (community prompt→htmx common).
- src: htmx.org; github.com/bigskysoftware/htmx.

**12. GrapesJS** — 2014→ (Artur Arseniev) | BSD-3-Clause (verified) | active
- compose: open-source **web builder framework** — canvas, blocks (draggable component groups), style manager, layer panel; designed to be embedded inside CMSs.
- config: project as JSON (components tree + styles); export to clean HTML/CSS or MJML (newsletter presets).
- export (D6): passes — the design surface round-trips to JSON/HTML artifacts.
- reach: developers embed it; end users build pages in it (TTW by design).
- security: browser-side editor; generated output is static markup (the composition surface itself is not a runtime — safe-by-not-executing).
- llm: component JSON is generable; no first-party AI at capture.
- src: grapesjs.com; github.com/GrapesJS/grapesjs.

**13. Puck** — 2022→ (Measures) | MIT (open-source editor) + Puck Cloud paid | active
- compose: visual editor for **your own React components** — drag-drop composition producing structured content JSON consumed by your app.
- config: component fields declared in code; page content as JSON documents.
- export (D6): passes — the artifact is content JSON, git-versionable.
- reach: editors build pages; developers own the component contracts (a clean separation-of-powers story).
- security: components are trusted code; content is validated data (the validated-data/composed-code split is the platform's whole bet).
- llm: content JSON behind a component schema — a natural constrained target; no first-party AI at capture.
- src: puckeditor.com; github.com/measuredco/puck.

**14. Plasmic** — 2019→ | AGPL-3.0 Studio (self-hostable) + MIT SDKs + paid cloud | active
- compose: visual builder inside existing React codebases (register your components; non-developers compose pages); codebase-integration model + headless CMS.
- config: page/component trees as JSON; code export as an option (the both-directions bet).
- export (D6): passes — JSON artifacts and/or exported code.
- reach: non-developers in Studio; developers register components.
- security: server-side rendering of schemas; code export is authored code.
- llm: **Plasmic AI (beta) — prompt→page/site generation** shipped (axis 9 cross-ref), plus AI SDK integrations (Vercel AI SDK under the hood per repo docs).
- src: plasmic.app; github.com/plasmicapp/plasmic.

**15. Mitosis** — 2021→ (Builder.io) | MIT | active
- compose: write a component once (JSX-like syntax) → **compile to React/Vue/Svelte/Solid/Angular/Web Components** — the component-compiler.
- config: declarative component source in a constrained syntax; build-time codegen.
- export (D6): passes (source in git).
- reach: developers.
- security: compiled output; constrained input language (no runtime eval).
- llm: constrained single-syntax input is a favorable generation target (Builder.io's own thesis — captured, not adjudicated).
- src: mitosis.builder.io; github.com/BuilderIO/mitosis.

**16. react-admin** — 2016→ (marmelab; ng-admin lineage) | MIT + paid enterprise modules (ra-ai, ra-editable...) | active (v5 era)
- compose: **Resource declarations → full CRUD admin UI** (list/create/edit/show) — dataProvider abstraction over any API.
- config: JSX/TS resource + field definitions (code-first).
- export (D6): passes (code-as-config in git).
- reach: developers.
- security: declarative permissions component (canAccess RBAC package); the surface is bound to your API security.
- llm: resource-shape config is generable (community prompt→admin experiments); no first-party.
- src: marmelab.com/react-admin; github.com/marmelab/react-admin.

**17. Refine** — 2021→ (Refine Labs) | MIT | very active (v4)
- compose: resources + providers (data/auth/access-control) → CRUD apps; **headless by default** (composable UI layers per framework).
- config: TS/JSX definitions + provider wiring.
- export (D6): passes (code-first).
- reach: developers.
- security: access-control provider abstraction (Cerbos/Casbin-class integrations).
- llm: definition shape generable; no first-party.
- src: refine.dev; github.com/refinedev/refine.

**18. Lowdefy** — 2020→ (Lowdefy, South Africa) | Apache-2.0 | active-small
- compose: **entire apps in YAML** — blocks, connections, requests, operators (logic as a declarative operator tree — no code at all).
- config: YAML file-first; deployment compiles it.
- export (D6): **passes maximally** — the app is one YAML artifact; diffable, reviewable, versionable.
- reach: config-literate builders (the "internal tools as YAML" pitch).
- security: no code execution surface in the app language (operators are engine-defined); auth providers declarative.
- llm: **the axis's purest LLM-target claim**: YAML app + JSON-Schema-validated operators = emit-and-validate loop by construction; no shipped AI feature, community AI-generation posts exist.
- src: lowdefy.com; github.com/lowdefy/lowdefy.

**19. Hyperview** — 2017→ (Instawork) | MIT | **dormant** (class-level status per gap note)
- compose: **HXML** — XML server-driven UI for React Native mobile (client fetches screens as XML documents).
- config: server templates emit HXML; client renders declarative nodes.
- export (D6): passes (templates are files).
- reach: developers (backend), end users see native screens.
- security: declarative node vocabulary (no client script execution from server payloads).
- llm: XML screen vocabulary — clean generative target class.
- src: hyperview.org; github.com/HyperviewJS/hyperview.

**20. Beagle (Zup)** — 2019→ | Apache-2.0 (verified: iOS/Android/React SDKs) | **archived/dormant** (org renamed zup-archive)
- compose: **JSON server-driven UI** for native iOS/Android/Web — backend sends component trees ("change the app by changing the backend").
- config: JSON component trees from any server language.
- export (D6): passes (server templates are files).
- reach: developers.
- security: declarative component vocabulary rendered natively (no server-sent code execution).
- llm: JSON tree + typed component schema — an ideal constrained-generation shape; project shipped AI-flavored tooling plans late but is archived.
- src: github.com/zup-archive/beagle (zup.com.br/politica-beagle).

**21. Server-driven UI pattern (Airbnb/Shopify class)** — pattern-era ~2016→ (the "componentize the server response" move) | PATTERN entry; named exemplars are CLOSED (documented in open engineering posts): Airbnb Ghost Platform (internal), Shopify Shop app SDUI (template layer + orchestrator + GraphQL; experiments without app releases), Lyft's config-driven mobile UI — pattern open, exemplars closed
- compose: server emits a component tree (JSON protocol) + data; thin generic client renders.
- config: the UI definition IS remote config — A/B experiments, personalization, and out-of-band feature shipping without releases.
- export (D6): template/config versioned server-side (passes inside the vendor; the client is a fixed interpreter — the strongest "composition as remote config" story in the corpus).
- reach: feature teams ship UI changes; end users receive them silently.
- security: client validates component schemas; arbitrary-code risk is low when the protocol is closed (the interpreter-only-client is the pattern's safety claim).
- llm: the component-tree protocol is exactly a constrained generation target; Shopify-class prompt→UI experiments are the emerging frontier (axis 9).
- src: shopify.engineering/server-driven-ui-in-shop-app; airbnb.io/eng (Ghost Platform posts).

*Adjacencies (named, not entries): **JSON Schema** itself — the substrate standard under rjsf/JSON Forms/Lowdefy/structured outputs (json-schema.org; MIT-licensed tooling; active) — referenced corpus-wide; Webstudio (AGPL, active — the OSS Webflow-class); Silex (AGPL, active-ish, OSS website builder); Craft.js (MIT — a builder-building library, not a product); Uniforms (JSON-Schema forms, MIT-class); ODK (XForms mobile data collection, very active — the XForms lineage's living branch); SurveyJS-class closed SaaS (Typeform/Jotform) → axis 8 adjacencies; Storybook (MIT — component workbench, composition tooling for the code-first pole); Builder.io → axis 8 (closed) with its OSS fragments (Mitosis, Qwik) already in this axis.*
