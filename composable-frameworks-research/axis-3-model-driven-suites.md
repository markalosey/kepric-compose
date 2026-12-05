# Axis 3 — Model/metadata-driven business suites (11 entries)

**1. Frappe Framework** — 2014→ (extracted from ERPNext) | MIT | active (v15/16; Frappe Cloud paid)
- compose: **DocType** — a schema+workflow+permissions+UI unit: the app *is* a set of DocTypes.
- config: DocType builder TTW in Desk (a DocType is itself DB data); `bench export-fixtures` → JSON.
- export (D6): **passes natively** — TTW-built DocTypes export as versioned JSON fixtures; the purest modern pass in the corpus.
- reach: admins/consultants build TTW.
- security: role permissions per DocType/field; optional RestrictedPython sandbox for server scripts.
- llm: DocType JSON is a natural constrained target; no first-party prompt→DocType at capture (gap).
- src: frappeframework.com; github.com/frappe/frappe.

**2. ERPNext** — 2008→ | GPL-3.0 | active
- compose/config/export: the flagship app *on* Frappe — every feature module is DocTypes (see Frappe entry).
- reach: business implementers customize TTW.
- security: as Frappe.
- llm: as Frappe.
- src: erpnext.com; github.com/frappe/erpnext.

**3. Odoo** — 2005→ (TinyERP→OpenERP→Odoo) | LGPL-3 Community + proprietary Enterprise | active (v19 Sept 2025)
- compose: models (fields) + views (XML: tree/form/kanban) + actions + menus + security (CSV/XML) — a fully declarative app surface with view/model inheritance.
- config: modules are file-first XML/Python; developer mode + **Odoo Studio** (paid) enable TTW field/layout creation, stored in DB.
- export (D6): passes for modules (XML in git); **Studio customizations are DB-bound with no clean export** — the known pain.
- reach: strong TTW via Studio (paid); developers for modules.
- security: declarative record rules (ir.rule) for row-level security; no module sandbox.
- llm: view/model XML highly declarative; LLM-written Odoo modules are common; no first-party prompt→module at capture.
- src: odoo.com; github.com/odoo/odoo.

**4. Tryton** — 2008→ (TinyERP fork) | GPL-3.0 | active (7.x era)
- compose: ModelSQL/ModelView fields in Python + XML views; modules.
- config: code-first, file-first.
- export (D6): passes by construction.
- reach: developers + admins for data.
- security: model/field-level ACLs.
- llm: XML views declarative.
- src: tryton.org; github.com/tryton.

**5. ERP5** — 2002→ (Nexedi) | GPL-2+ | active (niche)
- compose: extreme MDD — portal_types configured via Property Sheets; workflows configured TTW; everything is a document.
- config: ZODB + **Business Templates (BT5)** — export/import of site pieces as XML.
- export (D6): passes — BT5 is the versionable artifact of TTW configuration.
- reach: integrators.
- security: local roles/workflow states; Zope security heritage.
- llm: BT5 XML declarative.
- src: erp5.com; lab.nexedi.com.

**6. Dolibarr** — 2003→ | GPL-3.0 | active (19–20.x era)
- compose: PHP modules + hooks/triggers; **Module Builder** — an admin form generating a starter module skeleton (config→code inside the app).
- config: code-first modules; TTW activation; ODT-based PDF templates.
- export (D6): half — Module Builder emits code files (a codegen path, not config).
- reach: admins activate/configure; developers build modules.
- security: per-module permissions; unsandboxed PHP.
- llm: codegen-adjacent.
- src: dolibarr.org; github.com/Dolibarr/dolibarr.

**7. SuiteCRM / SugarCRM** — Sugar 2004→ (CE under "SugarCRM Public License", MPL-1.1-derivative; went closed ~2018); SuiteCRM fork 2013 | AGPL-3.0 | active (8.x; slower cadence)
- compose: modules driven by **Vardefs** (field metadata arrays) + layout metadata; **Studio** (TTW field/layout customization) + **Module Builder** (TTW module generation → installable ZIP with manifest.php).
- config: Vardefs/layouts in custom/ (files+DB); packages as ZIPs.
- export (D6): half-pass — Studio changes land in custom/ (exportable); module packages are clean artifacts.
- reach: admins genuinely build modules TTW.
- security: roles/teams; unsandboxed PHP.
- llm: Vardefs arrays declarative-ish.
- src: suitecrm.com; github.com/salesagility/SuiteCRM.

**8. Apache OFBiz** — 2001→ (Apache 2006) | Apache-2.0 | active (24.09 series through 2026; 18.12 EOL'd Apr 2025)
- compose: THE XML-metadata archetype — entitymodel.xml (entity engine: data model → DDL), form/screen/menu widgets (XML UI definitions), service engine (services declared in XML/minilang).
- config: file-first XML everywhere.
- export (D6): passes by construction.
- reach: developers.
- security: security groups/permissions; no sandbox; CVE history actively patched (multiple 2025 CVEs disclosed per release notes).
- llm: XML surfaces + minilang DSL — historic constrained-language attempt.
- src: ofbiz.apache.org; github.com/apache/ofbiz.

**9. CiviCRM** — 2005→ | AGPL-3.0 | active (5.x series)
- compose: components (CiviContribute/Event/Mail/Member); custom fields + **Profiles** (TTW-built public forms); extensions (ZIP + info.xml).
- config: XML schema definitions (xml/schema → generated SQL); hooks in PHP; TTW profile/field builders.
- export (D6): half — extensions file-first; profiles DB-bound (managed-entity export partial).
- reach: nonprofit admins configure TTW.
- security: ACLs; unsandboxed PHP.
- llm: XML schema declarative.
- src: civicrm.org; github.com/civicrm/civicrm-core.

**10. Compiere → ADempiere → iDempiere** — 1999→ (open-sourced 2001) | GPL lineage (Compiere GPL-2; forks GPL-family) | Compiere DEAD; ADempiere core frozen Dec 2023; **iDempiere active** (v12 LTS Dec 2024; v13 "Orion" Mar 2026)
- compose: the **Application Dictionary** — tables/columns/windows/tabs/fields defined as *data* (AD_* tables); the UI is generated from the dictionary; the archetype of database-resident metadata-driven ERP (born of Janke's Oracle experience).
- config: dictionary TTW-editable in the client; **2Pack** exports AD customizations as XML packages.
- export (D6): passes — 2Pack is exactly the TTW→versioned-artifact story for schema/config.
- reach: implementers.
- security: role/column-level security in the AD.
- llm: AD data + 2Pack XML declarative.
- src: idempiere.org; adempiere.io.

**11. OpenXava** — 2004→ | LGPL | active (7.4.x, Jan 2025)
- compose: Java classes (JPA entities) → complete CRUD web app (MDD/RAD hybrid); portlet-capable (JSR-168 heritage — an axis-2/3 crossover).
- config: Java + XML; hot-reload.
- export (D6): passes (code-first).
- reach: Java developers ("Java knowledge not required" per its marketing — generous self-grading).
- security: standard JEE.
- llm: entity classes are code, not constrained config.
- src: openxava.org.

*Adjacencies: vtiger (hybrid license), coreBOS (active vtiger fork), xTuple PostBooks (open ERP), Openbravo (open→proprietary pivot 2015), metasfresh (ADempiere fork, slowed).*
