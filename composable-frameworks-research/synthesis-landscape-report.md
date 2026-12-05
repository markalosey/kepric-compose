# The Composable, Configuration-Driven Application-Building Landscape — Synthesis Report

**Effort:** `composable-frameworks-research` · **Packet:** `synthesize/landscape-report` · **Seat:** togo (統合) · **Date:** 2026-12-05
**Inputs:** the 147-entry census corpus (INDEX.md, axes 1–9, axis X) and understanding-mechanisms.md — both capture-grade, 2026-12-05. Every claim traces to those two layers; thin evidence (vendor-marketing claims, secondary aggregates) is hedged inline, briefly.
**Reader:** the collaborator — a technical founder weighing where the field stands and what it teaches.
**Standing discipline:** this is a synthesis, not an adjudication. The LLM-on-config theory's evidence is presented in both directions and the report stops there; no verdict, no build recommendations. Dead projects keep their lineage roles — this is a history, not a catalog of the living.

---

## 1. Executive summary

**What exists.** The field is four decades deep and crowded: the census captured 147 systems across nine axes plus a cross-cutting addendum, from dBase (1980) to LLM-native automation platforms shipping this year. Beneath the market categories, composition models converge on **five durable lineages** — the metadata dictionary, the flow graph, the block tree, the table/4GL, and declarative-UI markup — each independently rediscovering the same irreducible unit: *a named record with typed fields, plus rules for rendering and behavior over it* (the DocType, the AD_* dictionary row, the block type, the node schema, the CRD are the same shape reached from five starting disciplines). The convergence is resemblance, rarely documented transmission — which is itself a finding.

**The D6 discipline.** The Drupal-6 test — through-the-web (TTW) building by business users, later exportable to versioned, diffable configuration — turns out to be a test of *where state lives*. Six mechanism classes cover the landscape: file-first systems pass by never needing export; TTW systems pass only when serialization was a designed discipline (D8 CMI, Frappe fixtures, Strapi's schema.json); DB-bound systems fail by default; code-generators dissolve the config→code boundary; binary containers are the canonical failure. The open median clusters in the two passing classes — but the corpus's *strongest* export stories are closed (Salesforce Metadata API, ServiceNow update sets, Craft Project Config), and so are its *worst* (Retool, Zapier, Airtable). The closed best wins on discipline, not storage: round-trip-as-supported-workflow, delta-level granularity, and an economic stake in config authorship. The open world already has mechanically equivalent artifacts (Frappe fixtures, Strapi schema.json, Drupal CMI, Saltcorn packs, the git-based CMSes' perfect round-trip); what varies is adoption of the discipline.

**Where open source stands.** Every use-case cluster has strong open candidates — Appsmith/Budibase/ToolJet/Lowcoder (app building), NocoDB/Baserow/Grist plus BSL-licensed Directus (data-first), Node-RED/Kestra/Activepieces/Windmill plus fair-code n8n (automation), Frappe/Odoo/Tryton/Saltcorn/Lowdefy (schema/TTW platforms) — but "open" is a spectrum under real governance pressure: fair-code, BSL, AGPL-vs-EE splits, and license-pivot forks (October→Winter, Sugar→SuiteCRM, LiveCode's reversion) recur as a risk class across every axis.

**The LLM frontier, in three sentences.** Every prompt→config feature shipped in the corpus rides the same loop — an already-declarative artifact in a closed vocabulary, mechanically validated before acceptance, reviewed by a human as a diff — and constrained decoding made schema conformance an infrastructure guarantee in 2024 (100%-vs-<40% on OpenAI's own eval), provider-standard by 2025–26. The free-form-code contrast literature runs consistently in one direction (~40% vulnerable Copilot output; the 61%-pass/10.5%-secure datum; the vibe-coding doctrine's own author recanting it), but no captured study tests config-emission against code-emission directly — the theory's central comparison is an open empirical hole. And the strongest D6-passing, prompt→config-shipping systems in the entire corpus — Kubernetes, Grafana, Godot, Home Assistant — live outside the application-builder market entirely; the axes bounded a market, not the phenomenon.

---

## 2. The five durable lineages

The census axes describe a market; the mechanism analysis shows the landscape's real spine is five composition families, each spanning decades, each with open champions and closed poles. For each: its eras, its open-source champions (license in parentheses), its dead ends, its 2026 state, and its strongest D6-passing exemplar.

### 2.1 The metadata-dictionary family
*OFBiz entitymodel.xml (2001) → Compiere/ADempiere/iDempiere Application Dictionary → Frappe DocType (2014) → Salesforce metadata (the closed reference pole)*

**Eras.** The family's idea — *schema-as-data, UI generated from the schema, customization recorded as more data* — enters the corpus with Compiere (1999, open-sourced 2001), whose Application Dictionary defines tables/columns/windows/tabs/fields as rows in AD_* tables, born of Jorg Janke's Oracle experience. Apache OFBiz (2001) carries the same doctrine as XML (entitymodel.xml, form/screen/menu widgets, a service engine with the minilang DSL — a historic constrained-language attempt). The lineage forks and survives: ADempiere → iDempiere keeps the dictionary-with-2Pack-export form; Frappe (2014, extracted from ERPNext) re-carries the dictionary idea as the DocType — schema + workflow + permissions + UI in one DB-resident unit; Odoo runs models+views as declarative XML; ERP5 pushes property-sheet MDD with Business Templates; SuiteCRM drives modules from Vardefs metadata arrays; Skyve (2013) declares whole applications in statically-validated XML. The closed apotheosis is Salesforce: metadata all the way down. The corpus records no documented influence between these — the convergence is structural.

**Open-source champions.** OFBiz (Apache-2.0), iDempiere (GPL-family), Frappe (MIT), ERPNext (GPL-3.0), Odoo (LGPL-3 Community + proprietary Enterprise), Tryton (GPL-3.0), ERP5 (GPL-2+), SuiteCRM (AGPL-3.0), CiviCRM (AGPL-3.0), Skyve (LGPL-2.1), OpenXava (LGPL).

**Dead ends.** Compiere is dead (forked twice); ADempiere's core froze in Dec 2023; Openbravo pivoted open→proprietary in 2015; metasfresh slowed; SugarCRM's community edition closed (~2018), with SuiteCRM as the AGPL fork carrying it. What killed them was succession and licensing churn — the dictionary *mechanism* survived every corporate death, which is the family's signature.

**2026.** iDempiere active (v12 LTS Dec 2024; v13 "Orion" Mar 2026); Frappe v15/16 and ERPNext active; Odoo v19 (Sept 2025); OFBiz active on the 24.09 series (18.12 EOL'd Apr 2025, with 2025 CVEs actively patched). One standing absence: **no first-party AI feature verified on any of the metadata-driven suites** (Odoo, Frappe, Tryton, ERP5) — the one lineage the prompt→config wave has not reached (INDEX gap 3).

**Strongest D6 pass.** Open: **Frappe** — TTW-built DocTypes export via `bench export-fixtures` as versioned JSON, "the purest modern pass in the corpus"; iDempiere's 2Pack is the same story for AD customizations as XML. Closed: **Salesforce's Metadata API** is the corpus's strongest export story, period (§3.3).

**Family tension.** The dictionary's chronic D6 problem: TTW edits are DB rows until a 2Pack/fixtures/Metadata-API discipline exports them. Odoo Studio is the family's named failure — paid TTW customization, DB-bound, "no clean export — the known pain."

### 2.2 The flow family
*Morrison FBP (1970s) → Yahoo! Pipes (2007–2012, dead) → Node-RED (2013) → n8n / Kestra / Windmill / Activepieces*

**Eras.** J. Paul Morrison's flow-based programming (1970s, IBM) defined networks of bounded-buffer packets between black-box processes — Node-RED's creators cite the lineage directly (one of the corpus's few *documented* transmissions). LabVIEW (1986) is the parallel engineering-era dataflow. The web era's first attempt, Yahoo! Pipes, aimed dataflow composition at business users and died in 2012. Node-RED (2013, IBM, born for IoT) re-aimed the same shape at tinkerers and became the classic; NoFlo (2013) is the OSS bridge back to FBP; Huginn (2013) wired Ruby "agents" into scenario graphs — "the ancestor whose vocabulary the LLM era borrowed wholesale." The current generation — n8n (2019), Automatisch (2021), Windmill and Activepieces and Kestra (2022) — plus the BPMN engine family (Camunda, Flowable, jBPM; BPMN 2.0 XML as an OMG standard since ~2011) gives the family both a consumer and an enterprise wing.

**Open-source champions.** Node-RED (Apache-2.0), Kestra (Apache-2.0 core + paid EE), Activepieces (MIT CE + paid EE), Windmill (AGPL-3.0 core + paid EE), Automatisch (AGPL-3.0), Huginn (MIT, dormant), Flowable (Apache-2.0 core), bpmn.io (BSD/MIT-class) — and n8n under the **Sustainable Use License ("fair-code" — source-available, not OSI)**, the category's brand leader.

**Dead ends.** Yahoo! Pipes is the family's defining negative datum: composition aimed at business users died; Node-RED aimed at tinkerers thrived — the corpus's only direct reach-failure for business-user targeting in this family. Huginn is dormant (~2021). Camunda 7 (Apache-2.0) EOL'd in the 2025 era; Camunda 8's open core *contracted* — Zeebe went source-available (community license with a no-commercial-workflow-service clause) and the web apps proprietary (free dev/non-prod only); Activiti dormant, Bonita slowed.

**2026.** The healthiest family in the corpus: n8n very active (SAP among investors), Node-RED 4.x with 5000+ palette nodes, Kestra very active, Windmill very active, Activepieces very active with 770+ pieces. All serialize the canvas as JSON/YAML — which is precisely what made this family the first to serve its schemas to LLM agents (n8n's ~525 node schemas).

**Strongest D6 pass.** **Kestra** — YAML is the source of truth, the UI edits the YAML, Git sync and revisions native; Node-RED's `flows.json` is the file-first classic; n8n's workflow JSON round-trips first-class. BPMN passes by standard (versioned XML interchange is the standard's whole point).

### 2.3 The block family
*HyperCard cards (1987) → Lotus Notes forms (1989) → Gutenberg blocks/patterns (2018) → Notion / AppFlowy / AFFiNE / Craft Matrix / Concrete areas*

**Eras.** HyperCard's card/stack/background composition — with near-English HyperTalk — put real tool-building in the hands of schoolteachers and librarians, the pre-web proof of mass end-user development; its card anticipated block-based UIs. Lotus Notes (1989) made TTW form design an enterprise practice at the world's largest companies, under a real signed-code sandbox (ECL) — the 90s' closest approach to Drupal-class TTW app-building. The modern era re-derives the unit: WordPress's Gutenberg (2018) made the block the composition unit of ~43% of the web; Notion (2016) went "blocks all the way down"; Craft's Matrix fields, Concrete's in-context areas, and the open Notion-alternatives AppFlowy (2021) and AFFiNE (2022) carry the same tree.

**Open-source champions.** WordPress/Gutenberg (GPL-2+), Concrete CMS (MIT), AppFlowy (AGPL-3.0 + paid cloud), AFFiNE (MIT client + MPL-2.0 CE server + source-available EE), Puck (MIT + paid cloud — the validated-content/composed-code split as a product).

**Dead ends.** HyperCard — Apple killed it, partly for platform-control reasons (the corpus's datum, not a verdict); the composition unit survived its platform by three decades. OpenBlocks was abandoned (final release Mar 2023); Lowcoder continues it (AGPL-3.0, "Renaissance" release Oct 2026).

**2026.** The family's center of gravity is closed — Notion is the universal knowledge-worker surface, with templates as its composition-exchange economy. The open wing is genuinely active: AppFlowy and AFFiNE very active, Gutenberg mature, Concrete at v9.

**Strongest D6 pass — and the family's honest weakness.** The block family has the *weakest* export story of the five: composition thrived, ownership lagged. WordPress passes partially (block.json/theme.json are file-first; Create Block Theme exports FSE templates; content leaves only as WXR XML, not diff-clean); Notion exports markdown/CSV with structure via API only; AFFiNE is half (local-first data on disk; server state not a clean text artifact). The cleanest open passes at the edges: Puck's content-JSON, and — closed — Craft's Project Config YAML.

### 2.4 The table/4GL family
*dBase (1980) → FileMaker (1985) / Access (1992) → Airtable (2012) → NocoDB / Baserow / Grist*

**Eras.** dBase II was "the install base that proved business users build apps" — accountants built accounting systems; the xBase 4GL's binary screen/report formats are the era's export limitation the modern lineage answers (Harbour, GPL-family, still active-small, is the OSS continuation; Visual FoxPro support ended 2008). FileMaker (1985, Claris/Apple) and Access (1992) made TTW tables+forms+reports the desktop standard — Access is "the Drupal-class TTW exemplar of the desktop era," with three decades of departmental systems built by non-programmers. PowerBuilder's DataWindow (1991) is the canonical declarative data-UI unit, recurring in every modern builder. Spreadsheets — VisiCalc 1979 → Excel 1985 — are the family's reactive ancestor and "the most-deployed end-user reactive programming system ever." Airtable (2012) became the business-user standard the open generation explicitly answers; AppSheet and Glide build apps over sheets; the open generation (NocoDB 2019, Grist 2019, Baserow 2020) plus Directus (2010, data-first) form today's wing.

**Open-source champions.** NocoDB (AGPL-3.0), Baserow (MIT core + premium SaaS), Grist (Apache-2.0 core + SaaS), Directus (**BSL 1.1 since v9 — source-available, not OSI, free under a revenue cap**), Harbour (GPL-family).

**Dead ends.** The binary-container era: Access's .mdb/.accdb is the D6 test's *canonical failure case* — the corpus's own framing is that the constraint was never expressiveness, the *artifact* was imprisoned. FileMaker persists (annual releases) but its .fmp12 container keeps DDR XML review-only. The 4GL vendors' power (PowerBuilder, Delphi-era) faded with the client-server world, though PowerBuilder is still actively developed (2025 R2, verified).

**2026.** Airtable very active and closed; NocoDB very active; Baserow active and expanding into an application builder (2024+); Grist active with the family's best security story (§5); Access still shipping inside M365. Oracle APEX (closed, free-with-DB) is the family's enterprise descendant and — a flagged adjacency — passes the D6 test via app export as SQL install scripts.

**Strongest D6 pass.** **Grist**, at document level: the document (SQLite + JSON) is the artifact, full-doc download, diffable via tooling — the open family's best. The closed standard it answers, Airtable, is "API-readable, not a versioned text artifact" — the family's walled-garden pole.

### 2.5 The declarative-UI-markup family
*XForms (2003) → OpenLaszlo LZX / Flex MXML (2002–2004) → QML / XAML (2009 / 2003–06) → SDUI JSON trees (2016→)*

**Eras.** XForms (W3C, 2003/2009) is "the pre-JSON-Schema schema-driven form standard, genuinely the intellectual ancestor of rjsf-class tools" — and alive today in ODK-class tooling. The RIA era bet on "declare the app in XML, compile everywhere": OpenLaszlo's LZX and Adobe Flex's MXML. Flash's compiled sandbox is the corpus's caution that even a successful sandbox becomes a security liability over decades. The compiled-markup era follows: XAML normalized declarative XML UI with MVVM (2003–2006, Microsoft); QML (2009) made property bindings "a reactive dependency graph, spreadsheet-style." Today's form is JSON trees: server-driven UI (SDUI) at Airbnb/Shopify/Lyft (pattern open, exemplars closed), Hyperview's HXML, Beagle's JSON — plus the schema-forms workhorses (rjsf 2015, JSON Forms 2017), Lowdefy's YAML-only apps, and htmx's attributes-as-composition-algebra.

**Open-source champions.** Qt/QML (tri-license: LGPL-3/GPL-3/commercial), Avalonia (MIT), Uno Platform (Apache-2.0-class), Apache Flex (Apache-2.0, dormant; Royale continues), rjsf and JSON Forms (MIT), Orbeon (AGPL community + commercial), Lowdefy (Apache-2.0), htmx (0BSD), GrapesJS (BSD-3), Plasmic (AGPL Studio + MIT SDKs).

**Dead ends.** OpenLaszlo — dead but prophetically shaped: "LZX's declarative-XML + constrained-script shape is exactly the modern generation-target shape." The Flash ecosystem's death took Flex's mainstream with it. Hyperview dormant; Beagle archived (zup-archive). The RIA platforms died; the *markup pattern* recurred.

**2026.** QML is very active — the embedded/automotive UI standard, KDE's desktop — with its restricted-JS sandbox "in production for 15+ years." Avalonia and Uno keep XAML open and current; MAUI keeps it closed and current; XAML is "heavily LLM-generated in practice" (the MAUI/WinUI community norm — a corpus datum, not a verdict). SDUI runs inside the closed giants: Shopify's Shop app ships UI via template layer + orchestrator + GraphQL, and — the INDEX's breaker datum — Shopify's themes system (JSON section composition + a language-level Liquid sandbox) does block-composition-at-scale across millions of stores. rjsf/JSON Forms are the embedding workhorses.

**Strongest D6 pass.** **Lowdefy** passes maximally — "the app is one YAML artifact"; QML/XAML pass file-first; the SDUI pattern "passes inside the vendor" (composition as remote config, the client a fixed interpreter).

### 2.6 What the convergences say

Across all five families the same unit re-emerges — named record, typed fields, rendering/behavior rules — from five different starting disciplines (database, process graph, document, table, UI markup). The corpus records resemblance, rarely transmission (the named exceptions: Node-RED citing FBP; Frappe extracted from ERPNext). What varies by era is not the unit but **where its state lives and how it serializes** — which is the export story.

---

## 3. The export story

### 3.1 The D6 test's true meaning

The test is named for Drupal 6, and the naming is honest in a way that matters: D5–D6 kept composition state in DB rows, and the versioned, diffable export existed only as a *community-built discipline* (the Features module; D7 exportables) — Drupal 8 made it native (CMI: config entities as YAML in a sync directory, import/export UI, config-schema validation on import). So the test was never "does an export button exist." Mechanically it asks: **where does composition state live at edit time?** File-first systems pass by never needing export. TTW systems pass only when a serialization discipline was designed in. DB-bound systems fail by default. That is the whole map.

### 3.2 The six mechanism classes — the landscape's real map

| Class | Mechanism | Exemplars | Verdict |
|---|---|---|---|
| **A. File-first-by-construction** | Editing *is* versioning; no serialization boundary exists; diff fidelity total | October/Winter, Statamic, TYPO3, Payload/Keystone/Sanity, OFBiz, Tryton, OpenXava, Skyve, Yao, Lowdefy, rjsf/JSON Forms/XForms, Delphi DFM, QML/XAML, Node-RED, Kestra, Windmill, Godot, Home Assistant | Pass by construction |
| **B. TTW-with-export-artifact** | A *designed* serialization discipline with first-class round-trip; trustworthy where import validates | Drupal CMI (D6/D7 via Features), Frappe fixtures→DocType JSON, ERP5 BT5, iDempiere 2Pack, Strapi schema.json, Saltcorn packs, Plone GenericSetup, SurveyJS JSON, GrapesJS project JSON, Grafana provisioning, Home Assistant YAML twins, WordPress (partial) | Pass when designed in |
| **C. DB-bound-with-snapshot** | Snapshot text exists, but daily authoring bypasses it; drift is the recurring failure | Directus, Liferay LAR, Budibase/Lowcoder/Corteza, Odoo Studio, NocoDB/Baserow (half), Appsmith/ToolJet (CLI export exists — grades higher) | Half-pass at best |
| **D. DB-bound-no-export** | No meaningful versioned artifact at all | MODX, ProcessWire (half), Concrete page composition, Joomla, CiviCRM profiles (partial), LimeSurvey, Automatisch/Huginn (half) | Fail by default |
| **E. Code-output (generator)** | TTW or prompt authoring *emits source code*; versioning perfect, config→code boundary dissolves | Amplication, FlutterFlow, Webflow/Framer, OutSystems, JMix Studio, Dolibarr Module Builder, Mendix | Pass as code — inherits code's audit surface |
| **F. Binary-container** | State trapped in a binary; round-trip awkward or review-only | Access .mdb/.accdb, FileMaker .fmp12 (DDR review-only), Notes NSF + lossy DXL, HyperCard, dBase FMT/SCX, PowerBuilder PBL, LiveCode, LabVIEW VI, spreadsheets | The canonical failure class |

The open entries cluster overwhelmingly in A and B, plus C's snapshot half; class F is entirely historical; E spans both worlds. Class E deserves its own sentence: generators solve versioning perfectly and *lose the config boundary* — the artifact is code and inherits code's audit surface (Skyve's README makes exactly this contrast).

### 3.3 The closed-world irony

Both tails of the export distribution are closed. The corpus's worst D6 failures are closed cloud products: Retool ("revision history and limited export"), Zapier ("no user-owned artifact"), AppSheet, Glide, Quickbase, Zoho Creator's proprietary DAT, kintone's template-only export, Airtable ("API-readable, not a versioned text artifact"). And the strongest export stories are *also* closed:

- **Salesforce Metadata API + sfdx source tracking** — "every TTW build is exportable XML; org→repo→org round-trip is the supported workflow," the corpus's best export story (INDEX breaker #1);
- **ServiceNow update sets** — XML config deltas as the dev→prod promotion mechanism;
- **Craft Project Config** (YAML, shipped 3.5+) — "a closed-license product running an open-world config discipline";
- **Power Platform CLI** — YAML unpack/pack for canvas apps: "the closed world doing CMI";
- **Appian packages; Make blueprints** ("the blueprint is the artifact").

### 3.4 The three mechanical edges the open median lacks

The corpus is explicit that this is not a storage-technology gap — Frappe's fixtures and Strapi's schema.json are mechanically equivalent to update-set XML. The closed best has:

1. **Round-trip as the supported workflow, not an optional tool.** sfdx source-tracking diffs org against repo as the *primary discipline*; ServiceNow's update sets are how dev→prod promotion works at all. In the open median the artifact exists but the discipline is opt-in.
2. **Delta-level, not site-level, granularity.** Update sets are per-change deltas; Liferay's LAR and ProcessWire's site profiles export whole sites — and site-level exports make review infeasible.
3. **An economic stake in the discipline.** Salesforce's ecosystem makes config authorship a career — "the only ecosystem where 'business analyst' is a config-authoring career." The open world's own class-C failures are named in the corpus: Odoo Studio's DB-bound customizations, Directus's "daily config is DB-resident."

### 3.5 The open exemplars that already have the discipline

The open world does not need to invent the artifact — it needs the workflow. Already passing: **Frappe** (fixtures — the purest modern pass), **Strapi** (TTW content-type builder lands as schema.json in the repo), **Drupal CMI** (config-schema validation on import), **Saltcorn** (packs — whole-app export/import), **ERP5** (Business Templates), **iDempiere** (2Pack), and the **git-based CMSes** (Decap/TinaCMS), which "pass *perfectly*" — the entire product is the TTW→versioned-file round-trip. Grafana's provisioning-as-files shows the same discipline for visual artifacts. The gap to the closed best is adoption and workflow economics, not mechanism.

---

## 4. The open-source weighting

### 4.1 The strongest open candidates, by use-case

**Internal app-building (the Retool-answer class).** Appsmith (Apache-2.0 + EE; per-app JSON export via CLI — the class's cleanest D6 pass), ToolJet (AGPL-3.0), Budibase (GPL-3.0 core + paid cloud/EE), Lowcoder (AGPL-3.0; the OpenBlocks continuation, 120+ components, 60+ datasources). Honest note: all four are class-C-with-artifact — DB-resident definitions with export — not file-first; and the closed archetype (Retool) is the export laggard they answer.

**Data-first (the Airtable-answer class).** NocoDB (AGPL-3.0, very active, "Airtable-refugee UX"; export half), Baserow (MIT core + premium SaaS; expanding into an application builder), Grist (Apache-2.0 core + SaaS — the family's best security posture: pyodide-sandboxed Python formulas + declarative Access Rules), Directus (BSL 1.1 — the license-honesty case study below).

**Automation.** n8n (**fair-code** Sustainable Use License — source-available, *not* OSI — the category's brand leader, SAP among investors), Node-RED (Apache-2.0, the classic, 5000+ palette nodes), Activepieces (MIT CE + paid EE; 770+ pieces, MCP-native), Kestra (Apache-2.0 core + paid EE; the YAML-first discipline leader), Windmill (AGPL-3.0 core; workflows-as-code, git-native, nsjail-class isolation), Automatisch (AGPL-3.0, the open-Zapier pitch). The honest reading: the category leader is not OSI-open; the OSI-open alternatives are the rest of the list.

**Schema/TTW platforms (the D6-native class).** Frappe (MIT — DocType + fixtures), Odoo (LGPL-3 Community + proprietary Enterprise; Studio paid and DB-bound), Tryton (GPL-3.0, code-first), Saltcorn (MIT, packs), Lowdefy (Apache-2.0 — entire apps as YAML), plus the git-based CMSes and October/Winter (MIT) for file-first CMS work.

**Forms/UI layer (embeddables).** rjsf / JSON Forms / FormKit (MIT cores), SurveyJS (MIT core libraries + commercial tiers), htmx (0BSD), GrapesJS (BSD-3), Puck (MIT), Plasmic (AGPL Studio + MIT SDKs), react-admin/Refine (MIT + paid modules).

### 4.2 The license-honesty table — what "open" means per candidate

| Candidate | License surface | The honest reading |
|---|---|---|
| n8n | Sustainable Use License ("fair-code") | Source-available, explicitly **not OSI**; the automation leader's "open" is brand-grade — self-host free, resale-as-service barred |
| Node-RED | Apache-2.0 (OpenJS) | Fully OSI — the cleanest license in the automation cluster |
| Activepieces | MIT CE + paid EE (SSO) | OSI core; enterprise tier fenced |
| Kestra / Windmill | Apache-2.0 core / AGPL-3.0 core (+ EE each) | OSI both; Windmill's copyleft carries network-use disclosure duties |
| Appsmith | Apache-2.0 + EE | OSI core with an enterprise split |
| Budibase / ToolJet | GPL-3.0 core / AGPL-3.0 (tightened from GPL in 2021) | Copyleft cores; ToolJet's mid-life tightening is itself a datum |
| Lowcoder | AGPL-3.0 | The fork that carried a community off an abandoned product |
| NocoDB / Baserow | AGPL-3.0 / MIT core + premium SaaS | Copyleft vs permissive — the data-first class splits down this line |
| Grist | Apache-2.0 core + SaaS | Permissive core |
| Directus | **BSL 1.1** (since v9) | Source-available, **not OSI**, free under a revenue cap — the clearest "open-brand, not-open-license" case in the corpus |
| Frappe | MIT | Fully open |
| Odoo | LGPL-3 Community + proprietary Enterprise | Open core with a large proprietary wing; the TTW surface (Studio) is *paid* — and its customizations are the family's export pain |
| Saltcorn / Lowdefy | MIT / Apache-2.0 | Fully open, small-scale |
| Statamic / Sanity / AFFiNE / Craft | closed-source-public / MIT-Studio+closed-lake / MIT+MPL+EE / closed-source-available | The mixed-surface class — check which half you're depending on |

**License-pivot forks — a recurring governance risk, not a one-off.** The corpus records the pattern across every axis: October CMS (MIT v1 → commercial v2/v3, 2021; **Winter CMS** forked at the pivot); SugarCRM (CE closed ~2018; **SuiteCRM** AGPL fork); OpenBlocks (abandoned Mar 2023; **Lowcoder** continues it); **LiveCode** (Kickstarter-opened 2013 GPL → returned closed Aug 2021 — the CEO's on-record reason: free consumption outgrew funding); Grafana (Apache → AGPL, 2021); Camunda 7→8 (Apache-2.0 → source-available engine + proprietary web apps); Openbravo (open → proprietary, 2015); eXo (LGPL → AGPL); Cockpit (MIT v1; v2 core addons proprietary); Directus (MIT → BSL); Yao and Amplication (modified-Apache / ee-split, license fields NOASSERTION — the corpus hedges them accordingly); Dify (modified Apache: multi-tenant SaaS restricted, logo clause). The mirror event in the closed world is Unity's 2023 runtime-fee change, whose beneficiary was MIT-licensed Godot. The lesson the corpus supports: *the fork is the ecosystem's immune response*, and the fork's health varies (Winter active; SuiteCRM slower-cadence; Lowcoder in "Renaissance").

---

## 5. The security story

### 5.1 The eight mechanism classes

| # | Class | Mechanism | Corpus exemplars |
|---|---|---|---|
| 1 | No-sandbox escape hatch | Arbitrary code by design; trust = perimeter | CMS module/plugin PHP throughout (Drupal, WordPress, Joomla, TYPO3, ProcessWire, MODX), Odoo/Dolibarr/SuiteCRM/CiviCRM, Concrete blocks; historical pole: VBA's macro-virus era, spreadsheet macro malware, ColdFusion's permissive-defaults decade |
| 2 | Sandboxed DSL / restricted runtime | Language-level constraint inside the product | **Notes ECL** ("signed-code sandbox, years ahead of its time"), Zope security proxies ("a real TTW-code sandbox"), Frappe's *optional* RestrictedPython, **QML's restricted JS** (no arbitrary file/socket access; 15+ years in production), LimeSurvey's EM, Zoho's Deluge, Power Fx |
| 3 | Interpreter-only client | Server sends data, not code | SDUI pattern ("arbitrary-code risk is low when the protocol is closed"), Hyperview HXML, Beagle |
| 4 | Admission-time schema validation | Structure validated before acceptance | **Kubernetes CRDs** (OpenAPI at admission, "industrial scale"), Drupal config-schema on import, FeatureIDE's SAT-validated configurations |
| 5 | Engine-constrained declarative graphs | The expression ceiling is the element set | **BPMN engines** ("no arbitrary code in the declarative core — code escapes via Java delegates/connectors"), Lowdefy operators, form.io's platform-defined actions, FBP process isolation, Scratch/App Inventor blocks ("invalid programs can't snap together"), MPS projectional editing ("syntactically-invalid states unreachable by construction") |
| 6 | Process/VM isolation | Compute quarantined at runtime | **Grist pyodide** (Python formulas in WASM — "one of the corpus's best sandbox stories"), Node-RED's NodeSandbox ("best-effort, not hardened — the docs say so plainly"), Windmill's nsjail-class workers |
| 7 | Self-host perimeter trust | Safety deferred to deployment | n8n's Code node, Budibase automations, Activepieces/Automatisch, Huginn's arbitrary Ruby, Appsmith ("trust boundary at self-host"), Home Assistant's exposed-instance reality, Godot's GDScript ("in-process trust, the Lua class") |
| 8 | Class-level encapsulation | Module isolation ≠ untrusted-code sandbox | OSGi (private classpaces, service isolation; the Java SecurityManager layer "effectively dead") — the corpus is explicit this class failed its security ambition |

### 5.2 The learning curve: sandboxing code → eliminating code from the artifact

The corpus records a four-decade direction: macro viruses (VBA, spreadsheets) → Notes ECL's signed-code model → Zope's proxies → OSGi's limits (with the SecurityManager's death as the negative result) → QML/RestrictedPython language-level restriction → admission-time validation at scale (Kubernetes) → pyodide/nsjail process isolation. The direction of learning is **away from sandboxing code toward not having code in the artifact at all** — validate the structure before accepting it. Kestra's validate-before-accept loop is the same doctrine moved to the *generation* boundary. The standing caution: Flash's arc shows that even a successful sandbox is a liability on a decades horizon.

### 5.3 The authorship split

By mechanism, the corpus sorts cleanly: **safe for untrusted authorship** — engine-constrained graphs without code escapes (BPMN core, Lowdefy, blocks programming), interpreter-only clients (SDUI/HXML/Beagle), admission-time validation (CRDs), sandboxed DSLs where present (ECL, pyodide, RestrictedPython). **Trusted-self-host only** — every arbitrary-code escape hatch (n8n Code node, Drupal module PHP, Budibase automations, Huginn) and the no-sandbox CMS family. The sharpest datum is Home Assistant: a fully declarative YAML authorship surface that still carries a real-world security bill from *deployment* posture, not authorship — **mechanism-safe authorship does not make a system safe, and the corpus never claims it does.**

### 5.4 The historical evidence

Notes ECL is the proof that constrained authorship and enterprise deployment coexisted in the 90s (power users built production workflow apps in the world's largest enterprises under a signed-code sandbox) — the cost was DXL's lossy export, i.e., the security story and the export story failed together. Grist's pyodide is the modern best-of-class. Kestra's validate-before-accept stands against the VBA macro-virus era and ColdFusion's permissive-defaults decade — the corpus's own before/after on unsandboxed versus admission-gated end-user computation.

---

## 6. The LLM-frontier evidence

*(Evidence for hyoka's adjudication — presented in both directions, no verdict.)*

### 6.1 What has shipped — the open world

- **n8n** — AI Workflow Builder (native prompt→workflow JSON) plus the **official n8n MCP server** connecting Claude/ChatGPT/IDE agents to live instances to build, edit, test, and audit workflows; community packages feed agents all ~525 node schemas ("what took 45 minutes with errors now takes 3 minutes" — community quote, capture-grade); the named failure mode is hallucinated node schemas failing the JSON loader. The highest-traffic prompt→config pipeline in the open world.
- **Drupal AI** — the exemplar lineage's own answer: AI Agents doing "text-to-action" (create/modify fields, content types, taxonomies, Views) via the AI Assistant, shipped with Drupal CMS (launched Jan 15 2025); Canvas AI for structured pages in the 2.0 era. The governance doctrine is first-party: **"nothing gets pushed live automatically — every AI-generated change waits in a review queue,"** and agents are lockable ("can't be talked past their own instructions").
- **Kestra** — the cleanest loop captured: AI Copilot "generates the flow YAML and **validates it before proposing the change**, so the flow is marked Valid when you see the proposal"; incremental edits; revisions + Git sync on accept; "Fix with AI" on failures; MCP server + Agent Skills; kestractl as the no-AI deterministic lane.
- **Home Assistant** — natural language → automation YAML, shipped 2024 to millions of installs, with local-model options (Ollama): the strongest consumer prompt→config datum in the corpus.
- **Saltcorn** — loop-based AI copilot (1.6.x, 2026) on an MIT solo-scale platform: the datum that the feature is *cheap to ship when the config surface is already declarative*.
- Also shipping: FormKit's experimental `@formkit/ai` (schema-in, form-schema-out), Activepieces (every piece an MCP tool), Windmill (editor-side generation), ToolJet (NL→query/JS), Langflow (every flow auto-serves as an MCP server), Plasmic AI beta (prompt→page), plus **Skyve's unprompted README positioning** — a small Java platform marketing its statically-validated XML metadata as giving "both human developers and AI agents immediate, deterministic feedback on correctness," the theory surfacing organically outside any vendor keynote. Rasa's domain.yml/stories (Apache-2.0) is the pre-LLM proof that a hard AI domain could live on declarative config — "the lineage the LLM-agent builders inherited without citing."

### 6.2 What has shipped — the closed world

Copilot in PowerApps (2023) and NL→Power Fx — with the Power Fx compiler MIT-open-sourced, the closed world's most-committed prompt→config player keeping one open fragment; Salesforce Agentforce/Einstein (NL→flow/agent config); Airtable Cobuilder (2024); AppSheet Gemini; Pega GenAI; Appian AI; Zoho Zia; kintone AI; Glide and Quickbase NL assistance; Webflow/Framer prompt→site; Zapier AI and **Zapier MCP (2025)** — the closed automation leader racing n8n to the same agent-config place; Retool AI; Make AI; ServiceNow Now Assist. *Hedge: several of these are vendor-marketing-class claims, not hands-on-verified (INDEX gap 7).*

### 6.3 The four-part common denominator

Every shipped prompt→config feature in the corpus rides the same mechanism: **(1)** the target artifact is already declarative data in a closed vocabulary; **(2)** the platform can validate it mechanically (schema, node schemas, config schema, static validation); **(3)** the artifact is diffable text, so a human can review a delta; **(4)** acceptance is a separate, human-gated act (review queue, canvas review, "Valid when you see the proposal"). The supporting-tech datum: constrained decoding made schema conformance an infrastructure guarantee — OpenAI Structured Outputs (Aug 2024) reporting **100% schema conformance vs <40%** for prompted gpt-4-0613 on their complex-schema eval, with `strict: true` compiling the JSON Schema into decoding so malformed records are *unreachable*; the research line (Geng et al. 2023; Willard & Louf 2023; GBNF; DOMINO) preceded it, and Anthropic/Google/Bedrock schema-guaranteed modes followed by late 2025–early 2026. And a structural absence: **no shipped prompt→config feature in the corpus generates free-form code as its product** — the ones that do (Amplication, FlutterFlow, the Lovable/v0/Bolt.new class) are the corpus's own contrast pole, captured, not adjudicated. Two cost datums ride along: Appsmith's arc (free-token AI-as-datasource died, shut down July 2026; builder-side assist survived) and Budibase's explicit not-prompt-to-app posture — the market's revealed preference for *assist inside a builder*, so far, over prompt-to-app.

### 6.4 The escape-hatch boundary — where codegen risk re-enters the config world

The mechanically-safe surfaces (closed vocabulary + validation + no code path in the artifact: BPMN XML, Lowdefy YAML, DocType JSON, flow JSON, HXML/SDUI trees, feature models, K8s YAML, Godot scenes, Home Assistant YAML) are safe *as an artifact class* — an accepted, validated artifact cannot express arbitrary behavior. But every system with a code escape hatch carries the codegen problem one step inside its config world: **n8n's Code node** (an LLM generating a workflow containing a Code node generates code, whatever the wrapper's vocabulary says), **Frappe server scripts** (RestrictedPython *optional* — optional is the operative word), Drupal module PHP, Formly's async JS-in-config expressions, FormKit's custom rules ("custom rules are code"), Retool's JS IDE, Appsmith/ToolJet JS objects, VBA-in-Access (the container resists generation; VBA is a top LLM target), htmx's inline-script embrace, Budibase automation JS, Huginn Ruby, HyperTalk/xTalk. The mechanism: **the escape hatch converts the generation problem from "emit valid structure" to "emit valid structure AND code"** — and the codegen-security literature below applies to the code portion regardless of how well the surrounding config validates. The BPMN family shows the design response: code escapes *out of the artifact* via delegates/connectors, where the config's validator doesn't claim jurisdiction — the boundary is at least visible. Prevalence of escape-hatch use is unquantified in the corpus (analysis gap 10) — the risk assessment is mechanism-grade, not prevalence-grade.

### 6.5 The reach evidence — what business users actually got under constraint

The corpus's historical evidence on where the constraint line falls before composition dies: **spreadsheets** are the ceiling case — hundreds of millions of non-programmers running declarative reactive programs, with the constraint falling nowhere near composition; **Access** had exceptional reach but imprisoned the artifact (the expressiveness was never the constraint — the *artifact* was); **Notes/ECL** proved constrained authorship and enterprise deployment could coexist (the cost: lossy export); **Airtable** is the walled-garden pole — composition without ownership; **Yahoo! Pipes vs Node-RED** is the family's one direct negative datum on business-user targeting; **Scratch/App Inventor** are the purest "constraint enables composition" evidence (children shipped real apps under shape-constrained syntax); **HyperCard** showed composition surviving near-English scripting — the platform died for other reasons. The corpus's implicit answer: *composition survives arbitrary constraint on the behavior vocabulary; it dies on the artifact side and the ownership side, not the expressiveness side.* Every mass-reach success paired a closed behavior vocabulary with a legible artifact or a compensating exchange economy (blueprints, recipes, packs, templates); the reach failures paired an open code surface aimed at non-programmers or an illegible artifact.

### 6.6 The contrast literature and the structural facts

**The codegen-security evidence (one direction, consistently):** "Asleep at the Keyboard" (Pearce et al., 2022) — 1,689 Copilot programs across 89 scenarios, **~40% vulnerable** (C: 50.29%; Python: 38.35%; top-confidence suggestions: 44.44%); the context-steering datum is the sharpest: secure SQL patterns in context → 0 vulnerable suggestions; vulnerable patterns → 17 of 18 — the model mirrors its context. "Lost at C" (USENIX Security 2023): users with an AI assistant wrote significantly *more insecure* code while believing themselves *more secure* — the assisted-confidence inversion; the novices' follow-up measured the exact population the lens worries about. The 2025–26 aggregate wave (partly secondary-source, hedged): Escape.tech's >2,000 critical vulnerabilities across 1,400 vibe-coded apps; **CVE-2025-48757** — a platform-level flaw in Lovable affecting *all* its generated apps at once; the University of Virginia's Dec 2025 study — agents' output passed functional tests **61%** of the time, and of those passing, **only 10.5% were secure** ("six of ten work; one of ten is safe"); a CSA research note on the AI-code CVE surge. Reliability: SWE-bench rose from ~2% (2023) to ~49%-class on SWE-bench Verified (2024–25) — the ceiling rose and plateaued below deterministic. The discourse arc: Karpathy's Feb 2025 "give in to the vibes" (4.5M views; Collins word of the year 2025) → his Feb 2026 recantation — "orchestrate and supervise" replacing accept-without-reading, on the record. Market aggregates (45%-fail-security-tests, 2.74×-more-flaws, Gartner's 60%-of-new-code prediction) are secondary and hedged; the supervisory-tooling category appearing as a product class is the market pricing the risk.

**The structural facts (the other direction's evidence):** the config surfaces in this corpus are declarative, schema-validated, and diffable *by construction* — the loop's four parts are properties of the artifact class, not add-ons; constrained decoding is now infrastructure; the closed world's biggest players are building the same loop (Microsoft, Salesforce, Zapier MCP); and the ERP-class gap cuts the other way — the metadata-dictionary family, whose config-fit the mechanism analysis scores high *from mechanism alone*, has no shipped AI at all, so nothing yet tests the theory's favorite surface in production.

**What the evidence does not establish — the empirical hole:** no captured study directly tests "LLM emitting constrained, schema-validated configuration" against "LLM writing free-form code" on security or reliability outcomes. The nearest neighbors are structured-outputs compliance data (100%-vs-<40% — a *conformance* datum, not a security datum) and the codegen-security findings (about code). The theory's central comparison is unmeasured in the captured literature. Presented for hyoka; this report stops here.

---

## 7. Gaps and unproven claims — stated plainly

**The eight INDEX gaps:**
1. **Instrument gap** — the census seat lacked a write op; the corpus landed via read-back (FR-MEM-0001). Provenance note, not an evidence gap.
2. **Prompt→config empirical gap** — no direct test of config-emission vs code-emission on security/reliability; the theory's central comparison has no captured artifact.
3. **ERP-class prompt→config gap** — no first-party AI verified on Odoo, Frappe, Tryton, ERP5; the family's config-fit is mechanism-scored, not loop-observed.
4. **Academic full-text gap** — EUD/MDD/SPL claims rest on flagship citations and secondary sources; paywalled full texts not pulled.
5. **Vernacular-ecosystem gap** — non-English ecosystems under-captured (Chinese low-code platforms; Japan beyond kintone); reach conclusions are English-biased.
6. **Small-project cadence precision** — Huginn, Automatisch, Hyperview, Beagle statuses are class-level (dormant/archived), not commit-verified.
7. **Closed-vendor AI depth** — Mendix/OutSystems/PowerApps Copilot claims are vendor-marketing-class, not hands-on.
8. **Bot/agent platform under-capture** — Botpress-class LLM-bot platforms left as adjacency (license-uncertain at capture).

**The mechanism analysis's three:**
9. **Transmission gap** — the lineages are resemblance-grade; "learned from or ignored the prior" is answerable only for named cases (Node-RED↔FBP, Rasa's uncited inheritance, Frappe-of-ERPNext).
10. **Escape-hatch usage-frequency gap** — no data on how often code escapes are actually used inside config platforms; risk assessment is mechanism-grade, not prevalence-grade.
11. **Validation-loop effectiveness gap** — Kestra/Drupal's review loops are verified to *exist*; their error-catching performance is unmeasured.

**What this research does not know, in one paragraph.** It does not know whether LLM-authored configuration is safer or more reliable than LLM-authored code — that comparison has never been run. It does not know whether the human-review loops catch flawed generations in practice, how often code escape hatches are used, or whether the metadata-dictionary family — the best structural fit — behaves as the theory predicts when AI finally arrives there. It does not know the non-English world's composition stories, and its academic claims are citation-grade rather than full-text-grade. Everything else above is capture-grade and traceable; these eleven items are the boundary of what it can say.

---

## 8. How to read the corpus (appendix)

- **INDEX.md** — the census map: per-axis entry counts, the full 147-system list by axis, the eight named gaps, and the six axis-scheme breakers (Salesforce/ServiceNow as closed D6 champions; Skyve's unprompted AI-agent positioning; Shopify's themes datum; the Kubernetes/Grafana/Godot/Home Assistant family outside all axes; the declarative-UI languages' misfit with "historical"; license-pivot forks as a cross-axis pattern).
- **axis-1** (CMS + config-export, 20 entries) — the Drupal lineage and the CMS export spectrum, from CMI to MODX's DB-bound weakness. **axis-2** (portal/portlet/gadget, 10) — the JSR-168 era, its dead standards (Rave, Shindig, W3C Widgets), OSGi, and the enterprise-mashup cautionary arc. **axis-3** (model-driven suites, 11) — the metadata-dictionary family's heart: Frappe, Odoo, OFBiz, iDempiere, ERP5. **axis-4** (open no-code/low-code, 15) — the Appsmith/Budibase/ToolJet/NocoDB/Grist generation, plus Skyve and the Amplication contrast case. **axis-5** (workflow/automation, 8) — n8n, Node-RED, Kestra, Windmill, Activepieces, the BPMN family. **axis-6** (schema-driven UI, 21) — the form/SDUI layer from XForms to Lowdefy. **axis-7** (historical lineage, 21) — dBase through QML, including the EUD research line. **axis-8** (closed contrast, 23, all CLOSED) — the appendix the open inventory is read against; Retool through FlutterFlow. **axis-9** (prompt→config frontier, 14) — the theory's evidence file: shipped features, structured outputs, the codegen-security literature. **axis-x** (cross-cutting, 4) — Kubernetes, Grafana, Godot, Home Assistant: the phenomenon outside the axes.
- **understanding-mechanisms.md** — the analysis layer this report synthesizes: the D6-test mechanics (six export classes), the composition taxonomy (five lineages), the eight security classes, the LLM-config-fit scoring, and the escape-hatch boundary — with its own three gaps.
- **README.md** — the lane note: this directory is output-only (gitignored); the junro store at `.plans/ideation/2026-12-05-composable-frameworks-research/` is the effort's record of truth.

*End of report. All claims trace to the capture-grade corpus and mechanism analysis of 2026-12-05; hedged items are marked inline. Synthesis only — the theory's adjudication is hyoka's, downstream.*
