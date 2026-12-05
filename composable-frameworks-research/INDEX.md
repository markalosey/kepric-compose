# Composable, configuration-driven application-building frameworks — the world inventory

Capture date: **2026-12-05** · Packet: `discover/frameworks-inventory` · Seat: tansa (探査) · Method: web-verified census (search-grade fact checks on licenses/statuses/AI features; historical facts from stable knowledge; hedges marked). The Drupal 6 exemplar — TTW building by business users, later exportable to versioned, diffable configuration — is the reference test ("D6 test"). The LLM-on-config theory is the interpretive lens (captured, not adjudicated). Open source always preferred in weighting. Dead projects retained — the lineage matters.

## Per-axis entry counts (147 total)

| Axis | File | Entries |
|---|---|---|
| 1. CMS + config-export lineage | axis-1-cms-config-export.md | 20 |
| 2. Portal/portlet/gadget era | axis-2-portal-portlet-gadget.md | 10 |
| 3. Model/metadata-driven business suites | axis-3-model-driven-suites.md | 11 |
| 4. Open-source no-code/low-code builders | axis-4-open-source-nocode-lowcode.md | 15 |
| 5. Workflow/automation composers | axis-5-workflow-automation.md | 8 |
| 6. Schema-driven + server-driven UI, form/page builders | axis-6-schema-driven-ui.md | 21 |
| 7. Historical lineage | axis-7-historical-lineage.md | 21 |
| 8. Closed-source contrast (all CLOSED-flagged) | axis-8-closed-source-contrast.md | 23 |
| 9. The prompt→config frontier | axis-9-prompt-to-config-frontier.md | 14 |
| X. Cross-cutting scheme-breakers (addendum) | axis-x-cross-cutting-addendum.md | 4 |

## Framework list by axis

**Axis 1 (20):** Drupal · WordPress · Joomla · TYPO3 · Plone/Zope · ProcessWire · October CMS · Winter CMS · Statamic · Concrete CMS · MODX · SilverStripe · Strapi · Directus · Payload · Keystone · Apostrophe · Cockpit CMS · Sanity · git-based CMSes (Decap, TinaCMS)
**Axis 2 (10):** JSR-168/JSR-286 portlet specs · Liferay · Apache Jetspeed · eXo Platform · uPortal · Apache Rave · Apache Shindig + OpenSocial · W3C Widgets + Apache Wookie · OSGi · enterprise mashup builders (QEDWiki/Damia/JackBe)
**Axis 3 (11):** Frappe Framework · ERPNext · Odoo · Tryton · ERP5 · Dolibarr · SuiteCRM/SugarCRM · Apache OFBiz · CiviCRM · Compiere→ADempiere→iDempiere · OpenXava
**Axis 4 (15):** Appsmith · Budibase · ToolJet · Lowcoder · NocoDB · Baserow · Grist · Saltcorn · AppFlowy · AFFiNE · Corteza · Skyve · JMix · Yao · Amplication
**Axis 5 (8):** n8n · Node-RED · Windmill · Activepieces · Huginn · Kestra · Camunda & the BPMN engine family · Automatisch
**Axis 6 (21):** react-jsonschema-form · JSON Forms · FormKit · Formly · SurveyJS · form.io · Tripetto · LimeSurvey · Orbeon Forms/XForms · Siren+HAL · htmx · GrapesJS · Puck · Plasmic · Mitosis · react-admin · Refine · Lowdefy · Hyperview · Beagle · server-driven UI pattern (Airbnb/Shopify class)
**Axis 7 (21):** dBase/xBase family · PowerBuilder · Delphi · Visual Basic/VBA · Microsoft Access · FileMaker · Lotus Notes/Domino · HyperCard · LiveCode · LabVIEW · ColdFusion/Lucee · spreadsheets-as-config · MDA/MDD + Eclipse modeling · JetBrains MPS/language workbenches · SPL/feature models + FeatureIDE · EUD research · flow-based programming · OpenLaszlo · Apache Flex · XAML lineage · Qt/QML
**Axis 8 (23, all CLOSED):** Retool · Mendix · OutSystems · PowerApps/SharePoint · AppSheet · Airtable · Notion · Webflow · Bubble · Salesforce Lightning · ServiceNow · Zapier · Make · Framer · Glide · Pega · Appian · Quickbase · Zoho Creator · Builder.io · Craft CMS · kintone · FlutterFlow
**Axis 9 (14):** n8n AI+MCP · Drupal AI · Appsmith AI arc · Budibase AI · Saltcorn AI copilot · Kestra AI · AI-on-automation cluster (Windmill/Activepieces/ToolJet/Strapi) · Skyve's AI-agent metadata positioning · visual LLM-app builders (Flowise/Langflow/Dify) · Rasa · Bot Framework Composer · structured outputs & constrained decoding · LLM codegen security findings · LLM codegen reliability + vibe-coding discourse
**Axis X (4):** Kubernetes/CRD-class config systems · Godot · Home Assistant · Grafana

## Named gaps (data, not omissions)

1. **Instrument gap (dominant):** no write op in the tansa pack — the corpus could not be persisted to the lane by this seat; content delivered via the read-back channel for manual landing. FR-MEM-0001.
2. **Prompt→config empirical gap:** no captured study directly tests "LLM emitting constrained, schema-validated configuration" against "LLM writing free-form code" on security/reliability outcomes — the collaborator theory's central comparison has no direct test artifact in the captured literature; nearest neighbors are structured-outputs compliance data (100%-vs-<40% schema conformance) and codegen-security studies (axis 9).
3. **ERP-class prompt→config gap:** no first-party AI features verified on the axis-3 metadata-driven suites (Odoo, Frappe, Tryton, ERP5) at capture — either absent or unreached; named as gap, not padded.
4. **Academic full-text gap:** EUD/MDD/SPL literature captured via flagship citations and secondary sources; paywalled full texts not pulled.
5. **Vernacular-ecosystem gap:** non-English ecosystems under-captured (Chinese low-code platforms, Japanese platforms beyond kintone); research was English-language.
6. **Small-project cadence precision:** Huginn, Automatisch, Hyperview, Beagle statuses captured at class level (dormant/archived), not commit-verified.
7. **Closed-vendor AI depth:** Mendix/OutSystems/PowerApps Copilot features captured from vendor-marketing class claims, not hands-on.
8. **Bot/agent platform under-capture:** Botpress-class LLM-bot platforms left as adjacency (license-uncertain at capture).

## Axis-scheme breakers (named for rikai/togo)

1. **Salesforce & ServiceNow** — "closed appendix" entries that pass the D6 test *better* than most open entries (Metadata API/sfdx source-tracking; update-set XML): the strongest export stories in the corpus live in the closed appendix.
2. **Skyve** — a micro platform whose own README argues for AI-agent-authored, statically-validated XML metadata over code generation — an unprompted axis-9 datum in an axis-4 body.
3. **Shopify** — seeded under axis 6 (SDUI) but its strongest datum is the themes system (JSON section composition + language-level Liquid sandbox, millions of stores) — closed axis-8 material carrying the axis-6 story.
4. **The Kubernetes/Grafana/Godot/Home Assistant family** — schema-validated declarative composition with TTW editors exists massively *outside* all nine axes (infra, dashboards, games, home automation) — captured as the Axis-X addendum.
5. **The declarative-UI-language family** (Qt/QML, XAML/Avalonia, LabVIEW) — seeded as "historical" but alive and current; axis 7's framing breaks for them.
6. **License-pivot forks as a corpus pattern:** October→Winter, OpenBlocks→Lowcoder, Sugar→SuiteCRM, LiveCode open→closed — governance events, not technology families; recurs across axes.
