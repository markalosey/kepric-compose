# understanding-mechanisms.md — a mechanism analysis of the composable-frameworks corpus

Packet: `understand/mechanism-analysis` · Seat: rikai (理解) · Capture date: 2026-12-05 ·
Input: the 147-entry census corpus (INDEX.md + axes 1–9 + axis X). Analysis only — no synthesis, no verdict.
Citations are capture-grade: framework name + axis file. Where the corpus does not support a claim, it is named as a gap.

## Findings index (the headlines)

1. The D6 test is really a test of *where state lives*: file-first-by-construction systems pass by never needing export; TTW systems pass only when a serialization discipline was designed in (D8 CMI, DocType fixtures, schema.json); DB-bound systems fail by default.
2. The closed world's best (Salesforce Metadata API, ServiceNow update sets, Craft Project Config) beats the open median not by better storage but by making org→text→org round-trip the *supported workflow* — the open median has the artifact but not always the discipline.
3. Composition models converge on five durable lineages (metadata dictionary, flow graph, block tree, table/4GL, declarative-UI markup) — the durable unit is always "named record + typed fields + rendering rules," reinvented independently across decades.
4. Security classes trace a real learning curve (macro viruses → Notes ECL → QML/RestrictedPython → admission-time validation → pyodide/nsjail), and split cleanly into untrusted-authorship-safe and trusted-self-host classes.
5. Every shipped prompt→config feature rides the same mechanism: closed vocabulary + schema validation + human review of a diffable artifact; the corpus contains no shipped prompt→config that generates free-form code as its product.
6. The escape hatch reintroduces codegen security problems inside config worlds exactly where arbitrary code is one node away (n8n Code node, Frappe server scripts, Formly expressions, VBA-in-Access).
7. The strongest D6-passing, prompt→config-shipping systems in the corpus live entirely outside the application-builder market (Kubernetes, Grafana, Godot, Home Assistant) — the axes bound a market, not the phenomenon (axis X).

## 1. D6-test mechanics — what makes TTW → versioned-config work or fail

The corpus's export stories cluster into six mechanism classes, distinguished mechanically by (a) where composition state lives at edit time, (b) the serialization shape of the export artifact, and (c) whether round-trip import is first-class or lossy.

### 1.1 The six mechanism classes

**A. File-first-by-construction** — the composition state *is* the file; there is nothing to export because editing and versioning are the same act.
- October CMS (axis 1: "passes by never needing it — the app *is* files"), Winter CMS (axis 1), Statamic (axis 1: CP schema edits land as YAML diffs), TYPO3/TypoScript (axis 1), Payload/Keystone/Sanity (axis 1, code-first TS config), OFBiz (axis 3: "XML-metadata archetype... passes by construction"), Tryton (axis 3), OpenXava (axis 3, code-first), Skyve (axis 4: XML validated on every build), Yao (axis 4: JSON-first), Lowdefy (axis 6: "the app is one YAML artifact"), rjsf/JSON Forms/Orbeon XForms (axis 6), Delphi DFM and QML/XAML files (axis 7: text-serializable markup), Node-RED (axis 5: flows.json in ~/.node-red), Kestra (axis 5: YAML is the source of truth, the UI edits YAML), Windmill (axis 5: "workflows-as-code, file-first, git-native"), Godot (axis X: ".tscn scene files are TEXT"), Home Assistant (axis X: "the TTW UI editor writes the YAML").
- Mechanism: no serialization boundary exists; diff fidelity is total by construction.

**B. TTW-with-export-artifact** — composition state is edited TTW (often DB-resident), and a designed export path serializes it to a versioned text artifact with a first-class import.
- Drupal D8+ CMI (axis 1: YAML in a sync directory, config schema validation on import; D6/D7 via Features), Frappe `bench export-fixtures` → DocType JSON (axis 3: "the purest modern pass"), ERP5 Business Templates (axis 3), iDempiere 2Pack (axis 3: "TTW→versioned-artifact story for schema/config"), Strapi schema.json (axis 1: "TTW content-type builder lands as schema.json in the repo"), Saltcorn packs (axis 4), SuiteCRM custom/ Vardefs + Module Builder ZIPs (axis 3, half-pass), Plone GenericSetup XML profiles (axis 1), SurveyJS builder-emits-JSON (axis 6), GrapesJS project JSON (axis 6), Grafana provisioning (axis X), Home Assistant config-flow/YAML twins (axis X), WordPress block.json/theme.json + Create Block Theme (axis 1, partial).
- Mechanism: the export is a *designed serialization discipline*, not an afterthought; the round-trip is a supported workflow, and where it validates on import (Drupal config schema, iDempiere 2Pack) the artifact is trustworthy.

**C. DB-bound-with-snapshot** — composition state lives in DB rows; export exists as a snapshot artifact but is not the working surface.
- Directus (axis 1: schema snapshot/apply "gives a diffable JSON; daily config is DB-resident"), Liferay LAR (axis 2: "site-level export artifact, not a clean text diff"), Budibase/Lowcoder/Corteza (axis 4: DB-resident app defs + JSON export), Odoo Studio customizations (axis 3: "DB-bound with no clean export — the known pain"), NocoDB/Baserow (axis 4, half), Appsmith/ToolJet (axis 4: server-side Mongo + CLI export — the artifact exists, so these grade higher than pure DB-bound).
- Mechanism: the snapshot may be text, but daily authoring bypasses it; drift between live DB and snapshot is the recurring failure.

**D. DB-bound-no-export** — no meaningful versioned artifact at all.
- MODX (axis 1: "site elements DB-bound... weak"), ProcessWire (axis 1, half), Concrete CMS page composition (axis 1), Joomla page/content config (axis 1), CiviCRM profiles (axis 3, partial), LimeSurvey (axis 6: "archive-shaped, not clean text-diff"), Automatisch/Huginn scenario JSON (axis 5, half).

**E. Code-output (generator)** — TTW or prompt authoring that *emits source code* as the artifact.
- Amplication (axis 4: "the composition unit is code output"), FlutterFlow (axis 8: "clean Dart/Flutter code export"), Webflow/Framer (axis 8, generated code), OutSystems generated .NET/Java (axis 8), JMix Studio-generated Java/XML (axis 4), Dolibarr Module Builder (axis 3: "a codegen path, not config"), Mendix (axis 8: model + generated code download).
- Mechanism: version control works perfectly, but the config→code boundary dissolves — the artifact is code and inherits code's audit surface (Skyve's README makes exactly this contrast, axis 4/9).

**F. Binary-container** — the desktop-era failure class.
- Access .mdb/.accdb (axis 7: "the D6-test's canonical failure case"), FileMaker .fmp12 (axis 3-adjacent, axis 7: DDR XML as review-only), Notes NSF + lossy DXL (axis 7: "DXL exists but lossy/awkward"), HyperCard stacks (axis 7), dBase FMT/SCX (axis 7), PowerBuilder PBL (axis 7: "the era's classic pain"), LiveCode stacks (axis 7), LabVIEW VI (axis 7), spreadsheets' workbook formats (axis 7: "artifact-class pain known to every data team").
- Mechanism: composition state trapped in a binary container; text serialization exists only via after-the-fact tooling, and the round-trip is awkward or review-only.

### 1.2 Open vs closed distribution

- The OPEN entries cluster overwhelmingly in classes A and B (October, Frappe, OFBiz, Lowdefy, Node-RED, Kestra, Skyve...) and in class C's DB-bound-with-snapshot half (Directus, NocoDB). Class F is entirely historical/closed. Class E spans both (Amplication open; FlutterFlow/Webflow closed).
- The CLOSED world spans the whole range: the worst D6 failures in the corpus are closed cloud products — Retool ("revision history and limited export"), Zapier ("no user-owned artifact"), AppSheet, Glide, Quickbase, Zoho Creator's proprietary DAT, kintone template-only, Airtable ("API-readable, not a versioned text artifact") — all class C-without-discipline or worse (axis 8).
- But the corpus's strongest export stories are ALSO closed: Salesforce Metadata API + sfdx source tracking ("every TTW build is exportable XML... org→repo→org round-trip is the supported workflow", axis 8, INDEX breaker #1), ServiceNow update sets (XML config deltas for dev→prod promotion), Craft Project Config YAML (axis 8: "a closed-license product running an open-world config discipline"), Power Platform CLI YAML unpack/pack (axis 8: "the closed world doing CMI"), Appian packages, Make blueprints (axis 8: "the blueprint is the artifact").

### 1.3 What the closed best does mechanically that the open median doesn't

The corpus's evidence: Salesforce/ServiceNow/Craft do not have better storage technology than the open median — Frappe's fixtures and Strapi's schema.json are mechanically equivalent to update-set XML. What they have is (1) **round-trip as the supported workflow, not an optional tool** (sfdx source-tracking diffs org against repo as the primary discipline; ServiceNow's update sets are how dev→prod promotion works at all); (2) **delta-level, not site-level, export granularity** (update sets are per-change deltas; Liferay LAR and ProcessWire profiles export whole sites — the delta granularity is what makes review feasible); (3) **an economic stake in the discipline** (the Salesforce ecosystem makes config authorship a career — "the only ecosystem where 'business analyst' is a config-authoring career", axis 8). The open median has the artifact but adoption of the discipline is uneven: the corpus names Odoo Studio's DB-bound customizations (axis 3) and Directus's "daily config is DB-resident" (axis 1) as the open world's own class-C failures.

## 2. Composition-model taxonomy — what a component IS, and the convergent lineages

### 2.1 The component inventory (one line each, from the corpus)

- entity+bundle+field+View (Drupal, axis 1) · DocType = schema+workflow+permissions+UI in one (Frappe, axis 3) · model+view XML+action+menu (Odoo, axis 3) · AD_* dictionary rows: table/column/window/tab/field as data (iDempiere, axis 3) · portlet / gadget XML (JSR-168, Shindig, axis 2) · fragment (Liferay, uPortal DLM, axis 2) · widget+query binding (Appsmith/ToolJet/Retool classes, axes 4/8) · node/flow on canvas (n8n, Node-RED, Windmill, axis 5; LabVIEW's G diagrams, axis 7) · block (Gutenberg, axis 1; Concrete, axis 1; Notion/AppFlowy/AFFiNE "everything is a block", axis 4; HyperCard cards as anticipation, axis 7) · schema+renderer (rjsf, JSON Forms, axis 6) · metadata dictionary XML (OFBiz entitymodel, axis 3) · rule instance (Pega, axis 8: "every artifact... is a rule instance with versioning") · scene node (Godot, axis X) · blueprint/recipe/pack/template (Home Assistant, Drupal recipes, Saltcorn packs, Notes template libraries — the exchange-class component, axes X/1/4/7).

### 2.2 The five convergent lineages

**The metadata-dictionary family.** OFBiz entitymodel.xml (axis 3, 2001) → Compiere/ADempiere/iDempiere Application Dictionary — "tables/columns/windows/tabs/fields defined as *data* (AD_* tables); the UI is generated from the dictionary" (axis 3, born of Janke's Oracle experience) → Frappe DocType (axis 3: "a DocType is itself DB data" — the dictionary idea re-carried in a modern framework) → Salesforce "metadata all the way down" (axis 8). The corpus does NOT record citation links between these — each appears independently derived; the convergence is structural, not documented influence (a gap: the corpus captures the resemblance, not the transmission). Mechanism converged on: *schema-as-data, UI generated from the schema, customization recorded as more data* — with the dictionary's chronic D6 tension (TTW edits are DB rows until a 2Pack/fixtures/Metadata-API discipline exports them).

**The flow family.** Morrison FBP 1970s (axis 7: "networks of bounded-buffer information packets between black-box processes — Node-RED's creators cite FBP lineage") → Yahoo! Pipes 2007–2012, DEAD (axis 7: "aimed at business users and died — the reach datum") → Node-RED 2013 (axis 5) → n8n/Windmill/Activepieces/Automatisch (axis 5), with LabVIEW (axis 7) as the parallel engineering-era dataflow and NoFlo as the OSS bridge (axis 7). The Huginn datum: its Ruby "agents" wired into scenario graphs (axis 5, 2013) is "the ancestor whose vocabulary the LLM era borrowed wholesale" — a naming inheritance, not a mechanism inheritance. What converged: *canvas graph + JSON serialization of the graph + interpreter* — and the graph-as-JSON is exactly what made this family the first to serve schemas to LLM agents (n8n's ~525 node schemas, axis 9).

**The block family.** HyperCard cards/stacks/backgrounds (axis 7, 1987: "the composition unit (card) anticipated block-based UIs") → Lotus Notes forms (axis 7, 1989: TTW form design at enterprise scale) → Gutenberg blocks/patterns (axis 1), Notion "blocks all the way down" (axis 8), AppFlowy/AFFiNE block trees (axis 4), Craft's Matrix field composition (axis 8), Concrete's in-context block areas (axis 1). Convergence: *typed, nestable content units with per-type edit forms* — the block is the composition unit where the *renderer* is shared and the *type* carries the schema.

**The 4GL/table family.** dBase (axis 7, 1980: "the install base that proved business users build apps") → Access/FileMaker (axis 7, 1992/1985: TTW tables+forms+reports; Access the "Drupal-class TTW exemplar of the desktop era") → Airtable (axis 8: "the business-user standard") → NocoDB/Baserow/Grist (axis 4, explicitly "the open alternative to" Airtable), AppSheet/Glide's apps-from-sheets (axis 8), spreadsheets as the reactive-programming ancestor (axis 7: "declarative reactive programming... mastered by hundreds of millions of non-programmers"). Convergence: *named table + typed column + view/form over it*; the durable unit is the column-with-type, and every era re-derives it. The family's constant tension is state: binary containers (Access, FileMaker) → cloud-locked (Airtable) → the open generation's half-solved export (NocoDB "half", Grist's document-level pass, axis 4).

**The declarative-UI-markup family.** XForms (axis 6, 2003: "the pre-JSON-Schema schema-driven form standard, genuinely the intellectual ancestor of rjsf-class tools") → OpenLaszlo LZX and Flex MXML (axis 7: "declare the app in XML, compile everywhere") → XAML/MVVM and QML (axis 7: QML's property bindings "a reactive dependency graph, spreadsheet-style") → today's SDUI JSON trees (Hyperview HXML, Beagle JSON, Airbnb/Shopify protocol — axis 6). The lineage's own echo is named in the corpus: LZX's "declarative-XML+constrained-script shape is exactly the modern generation-target shape... the pattern recurred in Adobe Flex and resurfaced as today's JSON trees" (axis 7).

### 2.3 What the convergences say about the durable composition unit

Across all five families the corpus shows the same irreducible unit re-emerging: **a named record with typed fields, plus rules for rendering and behavior over it** — whether called DocType, dictionary row, block type, node schema, or CRD. The convergences are independent rediscoveries (the corpus records resemblance, rarely transmission), which is itself the finding: when composition is made declarative, the same unit shape is reached from five different starting disciplines (database, process graph, document, table, UI markup). What varies by era is *where the unit's state lives and how it serializes* (lens 1), not the unit itself.

## 3. Security/sandbox mechanism classes

### 3.1 The eight classes, with corpus evidence

1. **No-sandbox-escape-hatch (arbitrary code by design).** Drupal/WordPress/Joomla/Typo3/ProcessWire/MODX modules-plugins (axis 1, "arbitrary PHP — no sandbox" throughout), Concrete blocks (axis 1), Odoo/Dolibarr/SuiteCRM/CiviCRM (axis 3, unsandboxed PHP), TYPO3 extensions, WordPress plugins. Historical pole: VBA (axis 7: "the macro-virus era is the historical lesson in unsandboxed TTW code") and spreadsheet macro malware (axis 7: "history's clearest datum on unsandboxed end-user computation"); ColdFusion's permissive-defaults decade (axis 7).
2. **Sandboxed DSL / restricted runtime inside the product.** Notes ECL — "signed-code sandbox model, years ahead of its time" plus per-document ACLs (axis 7); Zope security proxies — "a real TTW-code sandbox" (axis 1); Frappe's optional RestrictedPython for server scripts (axis 3); QML's restricted JS — "no arbitrary file/socket access from pure QML... in production for 15+ years" (axis 7); LimeSurvey's EM expression scope (axis 6); Zoho's Deluge as a "constrained language worth naming" (axis 8); Power Fx as Excel-like formulas (axis 8).
3. **Interpreter-only client (server sends data-not-code).** SDUI pattern — "client validates component schemas; arbitrary-code risk is low when the protocol is closed; the interpreter-only-client is the pattern's safety claim" (axis 6); Hyperview HXML — "no client script execution from server payloads" (axis 6); Beagle — "declarative component vocabulary rendered natively" (axis 6).
4. **Admission-time schema validation.** Kubernetes CRDs — "validated by OpenAPI schema at admission" (axis X, "schema-validation at the admission boundary... at industrial scale"); Drupal config schema validation on import (axis 1); FeatureIDE's SAT-validated configurations (axis 7: "invalid combos unreachable").
5. **Engine-constrained declarative graphs.** BPMN engines — "process steps are engine-constrained by construction... no arbitrary code in the declarative core — code escapes via Java delegates/connectors; one of the corpus's oldest sandbox-by-constraint stories" (axis 5); Lowdefy operators ("no code execution surface in the app language", axis 6); form.io's platform-defined action system (axis 6); FBP's process isolation by architecture (axis 7); Scratch/App Inventor blocks — "invalid programs can't snap together... the constrained-syntax security claim in its purest form" (axis 7); MPS projectional editing — "syntactically-invalid states are unreachable by construction" (axis 7).
6. **Process/VM isolation.** Grist pyodide — "Python formulas executed in a WASM sandbox... one of the corpus's best sandbox stories" (axis 4); Node-RED's NodeSandbox — "best-effort, not a hardened boundary; the docs say so plainly" (axis 5); Windmill's nsjail-class per-worker isolation (axis 5).
7. **Self-host perimeter trust.** n8n Code node — "unsandboxed escape hatch (trust = self-host perimeter)" (axis 5); Budibase automations (axis 4); Activepieces, Automatisch, Huginn's arbitrary Ruby (axis 5); Appsmith's "trust boundary at self-host" (axis 4); Home Assistant's exposed-instance reality (axis X: "config freedom has a security bill"); Godot's GDScript — "in-process trust, the Lua class" (axis X).
8. **Class-level encapsulation.** OSGi — "module-layer encapsulation (private classspaces, service isolation) — a *class-level* sandbox, not an untrusted-code sandbox; the Java SecurityManager layer is effectively dead" (axis 2). The corpus is explicit that this class failed at its security ambition.

### 3.2 The learning curve the corpus records

Macro viruses (VBA/spreadsheets, axis 7) → Notes ECL's signed-code model, "years ahead of its time" (axis 7) → Zope's proxies (axis 1) → OSGi's class-sandbox limits, with the SecurityManager's death as the negative result (axis 2) → QML/RestrictedPython language-level restriction (axes 7/3) → admission-time validation at scale (Kubernetes, axis X) → pyodide/nsjail process isolation (axes 4/5). The direction of learning in the corpus is away from *sandboxing code* toward *not having code in the artifact at all* — validate the structure before accepting it (Kestra's validate-before-accept, axis 9, is the same doctrine at the generation boundary). Flash's arc (axis 7: Flex's "compiled sandbox — both the isolation story and the eventual security-liability story") is the corpus's caution that even a successful sandbox is a liability over decades.

### 3.3 Untrusted-authorship-safe vs trusted-self-host

- **Safe for UNTRUSTED authorship (by mechanism, per corpus):** engine-constrained declarative graphs without code escapes (BPMN core, Lowdefy, blocks programming); interpreter-only clients (SDUI/HXML/Beagle); admission-time validation (K8s CRDs); sandboxed DSLs where present (ECL, pyodide, RestrictedPython).
- **Trusted-self-host only:** every arbitrary-code escape hatch (n8n Code node, Drupal module PHP, Budibase automations, Huginn), and the no-sandbox CMS family — the corpus marks these consistently as "trust = perimeter."
- The distinction is implicit in the corpus (named here as the corpus's own pattern, not a verdict): Home Assistant is the sharpest datum — a fully declarative YAML surface that still carries a real-world security bill from *deployment* posture, not authorship (axis X). Mechanism-safe authorship does not make a system safe; the corpus never claims it does.

## 4. LLM-config-fit mechanics — the structural properties, the family scoring, the shipped loops

### 4.1 The properties (from the corpus's own evidence)

- **Declarative shape** — the artifact is data, not statements ("the app is one YAML artifact", Lowdefy, axis 6).
- **Schema validation available on the artifact** — Lowdefy's JSON-Schema-validated operators (axis 6); n8n's ~525 node schemas served to agents (axis 9); Kestra's plugin schemas (axis 9); K8s OpenAPI admission (axis X); structured-outputs' 100%-vs-<40% conformance datum (axis 9).
- **Closed component vocabulary** — BPMN's standard element set (axis 5); SDUI's closed protocols (axis 6); n8n's finite node set (axis 9); Home Assistant's integration vocabulary (axis X).
- **Deterministic validation loop** — Kestra: "validates it before proposing... the flow is marked Valid when you see the proposal" (axis 9); Skyve's static validation on every build (axis 4); Drupal's config schema on import (axis 1); FeatureIDE's SAT enumeration (axis 7).
- **Diffable text** — the lens-1 artifact classes A and B (YAML/JSON/XML in git).
- **Code-escape-hatch presence** — negative fit: the escape hatch reintroduces codegen risk (lens 5).

### 4.2 Family scoring (corpus families, not entries; ●=strong ◐=partial ○=absent/weak; ratings are corpus-evidence-based, gaps named below)

| Family (axis) | Declarative | Schema-validated | Closed vocab | Deterministic validate | Diffable text | Code escape |
|---|---|---|---|---|---|---|
| Flow/automation JSON (5): n8n, Node-RED, Activepieces, Kestra, Automatisch | ● | ● (node schemas; n8n's 525, axis 9) | ● | ◐-● (Kestra ●) | ● | ◐-● (n8n Code node) |
| BPMN/DMN engines (5) | ● | ● | ● | ● | ● | ○ in core (delegates exist) |
| Lowdefy-class pure-DSL (6) | ● | ● | ● | ● | ● | ○ |
| SDUI/HXML/Beagle (6) | ● | ◐ (client-side) | ● | ◐ | ● | ○ |
| JSON-Schema forms (6): rjsf, JSON Forms, SurveyJS, FormKit | ● | ● | ◐ (custom inputs) | ● | ● | ◐ (Formly expressions, FormKit custom rules) |
| Metadata-dictionary ERP (3): Frappe, Odoo, iDempiere, OFBiz | ● | ◐ (2Pack/fixtures validated; schema-for-generation not shipped as a served surface — gap: no first-party AI, INDEX gap 3) | ● | ◐ | ● | ◐ (Frappe server scripts) |
| CMS config (1): Drupal CMI, Strapi, Craft-class | ● | ● (config schema on import) | ● | ● | ● | ● (module/plugin PHP) |
| Widget+query builders (4/8): Appsmith, Retool, Budibase | ● | ◐ | ◐ | ◐ | ◐ (CLI export exists) | ● (JS everywhere) |
| Table/4GL family (4/7/8): Airtable, NocoDB, Grist, Access | ◐ | ○-◐ | ◐ | ◐ | ○-◐ (Grist ◐-● at doc level) | ◐-● (Grist pyodide-sandboxed ●; VBA ● unsandboxed) |
| K8s/CRD class (X) | ● | ● (admission) | ● | ● | ● | ○ (admission webhooks aside) |
| Code-output generators (4/8): Amplication, FlutterFlow, Webflow | ○ | ○ | ○ | ○ | ● (as code) | ● (is code) |
| Binary-container desktop (7): Access, FileMaker, Notes | ○ | ○ | ◐ | ○ | ○ | ● (VBA/LotusScript) |

### 4.3 Where prompt→config shipped and the loop shapes

- **Generate→validate→human-review:** Kestra (validate-before-accept as the UX itself, revisions+Git on accept — "the most explicit validate-before-accept loop captured", axis 9); Drupal AI ("nothing gets pushed live automatically — every AI-generated change waits in a review queue"; agents lockable, axis 9); Home Assistant NL→automation-YAML, shipped to millions, local-model option (axis X); Saltcorn's copilot on an already-declarative surface (axis 9: "the feature is cheap to ship when the config surface is already declarative"); Skyve's unprompted README positioning (axis 4/9, INDEX breaker #2).
- **MCP-serve-the-schema:** n8n official MCP (agents build/edit/audit live workflows; hallucinated schemas failing the JSON loader is the named failure mode, axis 9); Activepieces ("every one of 770+ pieces exposed as MCP tools", axis 9); Langflow ("every flow auto-serves as an MCP server", axis 9); Kestra's MCP + Agent Skills (axis 9); Zapier MCP on the closed side (axis 8).
- **Artifact-exchange economies:** Home Assistant blueprints ("a genuine config-component exchange economy, the Drupal-recipes pattern in a consumer product", axis X); Saltcorn packs (axis 4); Drupal recipes/Canvas AI (axis 9); Notion templates (axis 8); the Notes template-library culture historically (axis 7).
- **Closed-world prompt→config:** Copilot in PowerApps + NL→Power Fx (axis 8: "Microsoft is the closed world's most-committed prompt→config player"); Salesforce Agentforce/Einstein NL→flow/agent config (axis 8); Airtable Cobuilder, AppSheet Gemini, Pega/Appian/Zoho/kintone/Glide/Quickbase NL assistance (axis 8); Webflow/Framer prompt→site (axis 8).
- **Contrast class:** Amplication and FlutterFlow ship prompt→**code** (axes 4/8: "the corpus's cleanest contrast case... captured, not adjudicated"); Appsmith's arc is the cost datum (free-token AI-as-datasource dies, builder-side assist survives, axis 9); Budibase explicitly NOT prompt-to-app (axis 9); Strapi's AI is content-class, not config-gen (axis 9).

### 4.4 The common mechanical denominator of the shipped ones

Every shipped prompt→config feature in the corpus rides the same four-part mechanism: (1) the target artifact is already declarative data in a closed vocabulary; (2) the platform can validate it mechanically (schema, node schemas, config schema, static validation); (3) the artifact is diffable text so a human can review a delta; (4) acceptance is a separate, human-gated act (review queue, canvas review, "Valid when you see the proposal"). The supporting-tech datum: constrained decoding made schema conformance an infrastructure guarantee (OpenAI structured outputs 100%-vs-<40%, 2024; provider-standard by 2025-26, axis 9). No shipped prompt→config feature in the corpus works by generating free-form code into the product; the ones that do (Amplication, FlutterFlow, Lovable-class) are classified by the corpus itself as the contrast pole (axis 8 adjacencies, axis 9 entry 12).

## 5. The escape-hatch boundary

### 5.1 Where LLM-authored configuration is safe by mechanism

The corpus's mechanically-safe surfaces (closed vocabulary + schema validation + no code path in the artifact): BPMN 2.0 XML (axis 5: engine-constrained by construction), Lowdefy YAML (axis 6: "no code execution surface in the app language"), DocType JSON (axis 3: declarative, exported, schema-shaped — though no shipped validator-facing AI is named, INDEX gap 3), flow JSON in n8n/Activepieces/Kestra (axes 5/9), HXML/SDUI trees (axis 6), feature models (axis 7: SAT-solvable spaces), K8s YAML under CRD admission (axis X), Godot scene text (axis X), Home Assistant automation YAML (axis X). The safety is *of the artifact class*: an accepted, validated artifact of these shapes cannot express arbitrary behavior — the expression ceiling is the operator/node/component set.

### 5.2 Where the escape hatch reintroduces codegen security inside the config world

Every system named in lens 3's class 1/7 carries the codegen problem one step inside its config world: n8n's Code node (axis 5 — an LLM generating a workflow that contains a Code node generates code, whatever the wrapper's vocabulary says); Frappe server scripts (axis 3, RestrictedPython optional — optional is the operative word); Drupal module PHP (axis 1); Formly's async JS-in-config expressions (axis 6: "an escape hatch worth naming"); FormKit custom rules ("custom rules are code", axis 6); Retool's JS IDE and transformer JS (axis 8); Appsmith/ToolJet JS objects (axis 4); VBA-in-Access (axis 7: the container resists generation but VBA itself is a top LLM target); htmx's inline-script embrace ("XSS care is on the author", axis 6); HyperTalk/LiveCode xTalk (axis 7); Budibase automation JS (axis 4); Huginn Ruby (axis 5). Mechanism: **the escape hatch converts the generation problem from "emit valid structure" to "emit valid structure AND code" — and the corpus's codegen-security literature (axis 9 entry 12: ~40% vulnerable Copilot output; the 61%-pass/10.5%-secure datum; CVE-2025-48757's platform-level flaw) applies to the code portion regardless of how well the surrounding config validates.** The BPMN family shows the design response: code escapes via *out-of-artifact* delegates/connectors (axis 5) — the code lives where the config's validator doesn't claim jurisdiction, and the boundary is at least visible.

### 5.3 The constrained-but-expressive-enough evidence — what business users actually got

- **Spreadsheets** (axis 7): the ceiling case — hundreds of millions of non-programmers running declarative reactive programs; the constraint line fell nowhere near composition: users composed freely within the formula language. The corpus names this "the strongest historical evidence for 'business users author behavior via constrained declarative means.'"
- **Access** (axis 7): exceptional reach ("non-programmers built departmental systems for three decades") but binary walls — the D6 canonical failure; the constraint wasn't expressive, it was the *artifact* that was imprisoned.
- **Notes/ECL** (axis 7): power users built production workflow apps in the world's largest enterprises, under a real signed-code sandbox — the corpus's proof that constrained authorship and enterprise deployment coexisted in the 90s; the cost was DXL's lossy export.
- **Airtable** (axis 8): the walled garden — the business-user standard with the weakest artifact story; users got composition but not ownership ("API-readable, not a versioned text artifact").
- **Yahoo! Pipes vs Node-RED** (axis 7): the reach datum — Pipes aimed at business users and died; Node-RED aimed at tinkerers and thrived. The corpus's only direct negative datum on aiming composition at business users in the flow family.
- **Blocks/Scratch/App Inventor** (axis 7): children and non-programmers shipped real apps under shape-constrained syntax — the purest "constraint enables composition" evidence.
- **HyperCard** (axis 7): schoolteachers and librarians built real tools with near-English scripting — composition did not die at the constraint line; the platform died for other reasons (platform control, per the corpus).

**The corpus's implicit answer on where the constraint line falls before composition dies:** composition survives arbitrary constraint on the *behavior vocabulary* (formulas, operators, node types, blocks) — it dies on the *artifact* side (binary containers, cloud-locked defs, no round-trip) and on the *ownership* side, not the expressiveness side. Every mass-reach success in the corpus (spreadsheets, blocks, Salesforce admins, Home Assistant households) paired a closed behavior vocabulary with a legible artifact or a compensating exchange economy; every reach failure paired either an open code surface aimed at non-programmers (Pipes) or an illegible artifact (Access).

## Named gaps (carried from INDEX, plus this analysis's own)

From the INDEX (where they bear on this analysis):
1. **Instrument gap** (FR-MEM-0001) — corpus landing friction; bears on provenance, not on this analysis.
2. **Prompt→config empirical gap** — no direct study tests "LLM emitting constrained, schema-validated configuration" vs "LLM writing free-form code" on security/reliability. This analysis's lenses 4–5 rest on nearest neighbors (structured-outputs compliance; codegen-security findings); the central comparison remains untested in the captured literature.
3. **ERP-class prompt→config gap** — no first-party AI on Odoo/Frappe/Tryton/ERP5; the metadata-dictionary family's config-fit is therefore scored from mechanism (section 4.2), not from any shipped loop. Named, not padded.
4. **Academic full-text gap** — EUD/MDD/SPL claims rest on flagship citations; the learning-barriers evidence for section 5.3 is secondary-source-grade.
5. **Vernacular-ecosystem gap** — the composition-reach conclusions (5.3) are English-ecosystem-biased; kintone is the single vernacular anchor (axis 8).
6. **Small-project cadence precision** — Huginn/Automatisch/Hyperview/Beagle statuses class-level; affects the flow-family vitality claims marginally.
7. **Closed-vendor AI depth** — vendor-marketing-class claims for Mendix/OutSystems/PowerApps Copilot; section 4.3's closed-world loop shapes are not hands-on-verified.
8. **Bot/agent platform under-capture** — Botpress-class omitted.

This analysis's own gaps (not the INDEX's):
9. **Transmission gap in the lineages** — the corpus captures convergence (section 2.2) but almost never documents influence between family members; "learned from or ignored the prior" is answerable only for named cases (Node-RED citing FBP, axis 7; Rasa's lineage "inherited without citing", axis 9; Frappe-of-ERPNext, axis 3). The rest is resemblance-grade.
10. **Escape-hatch usage-frequency gap** — the corpus never quantifies how often the code escape is actually used inside config platforms (what fraction of n8n workflows contain Code nodes, etc.); section 5.2's risk assessment is mechanism-grade, not prevalence-grade.
11. **Validation-loop effectiveness gap** — no captured evidence on whether Kestra/Drupal's human-review loops catch flawed generations in practice; the loops' existence is verified, their error-catching performance is not.

*(Findings carry [SOURCE]/[TIER] discipline per the artifact contract: sources are the corpus files themselves (capture-grade, tansa-verified, 2026-12-05); nothing here cites outside the corpus.)*
