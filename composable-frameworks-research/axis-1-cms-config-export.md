# Axis 1 — CMS + config-export lineage (20 entries)

**1. Drupal** — 2001→ | GPL-2+ (core+contrib, fully OSS) | active (11.x core; Drupal CMS line since Jan 2025)
- compose: entities/bundles + fields + Views (declarative query/display configs) + modules; the exemplar itself.
- config: D5–6: DB rows (CCK fields, Views in DB) + admin UIs (TTW-first); D7: Features/CTools exportables (PHP); D8+: CMI — config entities as YAML in a sync directory, import/export UI, config schema validation on import.
- export (D6 test): THE origin of the test — passes fully: D6/D7 via Features (versioned, diffable code files), D8+ natively (YAML, round-trip via config sync).
- reach: business users via admin UIs (Views UI, Field UI); developers for module code.
- security: modules are arbitrary PHP (no sandbox); Form API/token/permission/node-access subsystems constrain inputs, not authorship.
- llm: YAML config is a canonical LLM target; prompt→config now shipped natively (Drupal CMS AI agents — see axis 9).
- src: drupal.org; drupal.org/project/features; drupal.org/docs/configuration-management.

**2. WordPress** — 2003→ | GPL-2+ | active (~43% of the web)
- compose: blocks (Gutenberg 2018→), block patterns, themes; plugins.
- config: DB rows (block markup as HTML comments in post_content, options tables) + files: block.json per block, theme.json global styles, pattern registration.
- export (D6): partial pass — Create Block Theme exports FSE templates/patterns to a theme; block.json/theme.json are file-first; content exportable via WXR XML (not diffable-clean).
- reach: strongest TTW reach in the corpus (block editor + Full Site Editing).
- security: roles/caps/nonces; plugins arbitrary PHP — no sandbox; schema-validated block registration.
- llm: block.json/theme.json declarative JSON; LLM block-markup/pattern generation common.
- src: wordpress.org; developer.wordpress.org/block-editor.

**3. Joomla** — 2005→ (Mambo fork) | GPL-2+ | active (5.x; 6.x rolling out)
- compose: components (MVC apps), modules (page boxes), plugins; JForm — declarative XML form definitions.
- config: XML extension manifests; module params via admin forms (TTW); content DB-bound.
- export (D6): half-pass — extensions ship as manifest-driven ZIPs (versioned artifacts); page/content config DB-bound.
- reach: admins place modules/configure TTW; extension dev is developer work.
- security: ACL; no component sandbox.
- llm: JForm XML is declarative; no first-party prompt→config at capture.
- src: joomla.org; docs.joomla.org.

**4. TYPO3** — 1998→ | GPL-2+/3 | active (v13 LTS era)
- compose: content elements/pages; TypoScript (config tree language); TCA — declarative Table Configuration Arrays generating DB schema + backend forms; Fluid templates.
- config: PHP arrays (TCA) + TypoScript/YAML files; site config YAML since v9.
- export (D6): passes — file-first config lineage since TypoScript; TTW content editing over file-defined structure.
- reach: integrators/developers; editors for content.
- security: record-level permissions; no extension sandbox.
- llm: TCA/YAML declarative; TypoScript is a mini-DSL — plausible constrained target.
- src: typo3.org; docs.typo3.org.

**5. Plone / Zope** — Zope 1998→, Plone 2001→ | ZPL/MIT-class (Zope), GPL-2+ (Plone) | active (Plone 6 + Volto; smaller community)
- compose: content types (Dexterity schemas); the Zope 2 era was THE original through-the-web story (TTW Python scripts, DTML, ZClasses — business users built apps in the browser, 1998–2003).
- config: ZODB object DB; GenericSetup — XML profiles serializing site configuration.
- export (D6): passes via GenericSetup export→XML profiles (the historical answer to the TTW problem); Dexterity types also file-first.
- reach: admins; historically genuine business-user TTW.
- security: historically notable — Zope security model (per-object roles + Python security proxies) was a real TTW-code sandbox.
- llm: GS XML declarative.
- src: plone.org; zope.org.

**6. ProcessWire** — 2010→ (internal from 2003) | MPL-2.0 (some MIT components) | active (3.0.2xx; solo-led)
- compose: pages + fields (fieldtypes attach to templates); templates are PHP files; modules; optional paid Pro modules.
- config: fields/templates defined TTW in admin (DB rows) + PHP template files.
- export (D6): half-pass — site profiles exportable (full-site installable artifact); granular config not cleanly exportable.
- reach: developer-leaning; admin builds structure without code.
- security: granular roles/permissions; no module sandbox.
- llm: config partly DB-bound.
- src: processwire.com; github.com/processwire/processwire.

**7. October CMS** — 2014→ | MIT (v1) → commercial paid (v2/v3, 2021; $9/project class) | active-commercial
- compose: plugins (components); pages/themes as flat files (INI+Twig+PHP sections); backend form definitions in YAML (fields.yaml).
- config: file-first by design.
- export (D6): passes by never needing it — the app *is* files.
- reach: developers + content admins.
- security: PHP plugins unsandboxed; backend ACL.
- llm: YAML form configs + flat files = good target.
- src: octobercms.com. **Cross-ref: Backdrop CMS** (Drupal 7 fork, GPL, active) rides axis 1's Drupal lineage.

**8. Winter CMS** — 2021→ (fork of October 1.1.2 at the license pivot) | MIT | active
- compose/config/export: as October v1 (drop-in migration target); community-run; tracks Laravel.
- the "license-pivot fork" exemplar — the open-source answer to October going paid.
- src: wintercms.com; github.com/wintercms/winter.

**9. Statamic** — 2012→ | **CLOSED (commercial license; source public, not OSI)**; Core free (1 admin, 1 form), Pro ~$349/site | active (v6 Jan 2026)
- compose: collections/entries; blueprints (YAML field definitions); Antlers/Blade templates.
- config: flat-file (Markdown + YAML) — git-native.
- export (D6): passes strongly — Control-Panel schema edits land as YAML diffs in the repo.
- reach: small teams; developer-adjacent.
- security: PHP addons unsandboxed; ACL in Pro.
- llm: blueprints/collections YAML — excellent target.
- src: statamic.com.

**10. Concrete CMS (ex Concrete5)** — 2008→ | MIT | active (v9)
- compose: blocks dropped into page areas (TTW in-context page composer); stacks; packages.
- config: blocks/templates file-first; page composition + content DB-bound.
- export (D6): half-pass — packages are installable versioned bundles; site composition not exported.
- reach: genuinely strong TTW for business users (in-context editing).
- security: groups/advanced permissions; blocks are PHP, unsandboxed.
- llm: block types declarative-ish; no first-party AI at capture.
- src: concretecms.com.

**11. MODX** — 2005→ (Revolution 2010) | GPL-2+ | active-ish (3.x; small team)
- compose: elements (snippets/chunks/templates/plugins/TVs) managed TTW in the manager, stored in DB.
- config: DB-stored elements (manager-first).
- export (D6): weak — transport packages for extras; site elements DB-bound.
- reach: developers; admins for content.
- security: manager ACL; snippets unsandboxed PHP.
- llm: DB-bound config limits artifact extraction.
- src: modx.com.

**12. SilverStripe (Silverstripe CMS)** — 2006→ | BSD-3-Clause | active (5.x; rebrand 2024)
- compose: data objects (PHP ORM) → auto-scaffolded admin (ModelAdmin/GridField); blocks module for page composition.
- config: code-first model + framework YAML config layer.
- export (D6): passes on the code-first side (model is the artifact); content DB-bound.
- reach: developers; editors for content.
- security: data-object permissions; no module sandbox.
- llm: PHP model + YAML — code-shaped, not schema-validated.
- src: silverstripe.org.

**13. Strapi** — 2015→ | MIT (CE) + separate Enterprise license for `ee/` + paid cloud | active (v5)
- compose: content-types (collections) with fields; components (composable field groups); auto REST/GraphQL.
- config: TTW content-type builder → `schema.json` files per collection (versioned JSON).
- export (D6): passes — TTW build lands as schema.json in the repo.
- reach: developers + content admins.
- security: roles/permissions plugin; policies; no plugin sandbox (Node).
- llm: JSON schemas — good target; Strapi AI is a paid content-assist tier, not config-gen (axis 9).
- src: strapi.io; github.com/strapi/strapi.

**14. Directus** — 2010→ (Node rewrite 2019) | **BSL 1.1 since v9 (source-available, not OSI; free under revenue cap)** | active (v11)
- compose: introspects your SQL DB into collections/fields; modules (app/content/insights/flows); extensions.
- config: meta-tables in its own DB + CLI **schema snapshot** (JSON artifact); flows stored as JSON.
- export (D6): half-pass — schema snapshot/apply gives a diffable JSON; daily config is DB-resident.
- reach: developers + admins.
- security: strong app-level granular permission model (policy rules on fields/rows).
- llm: schema/flow JSON declarative; no first-party prompt→schema at capture.
- src: directus.io; github.com/directus/directus.

**15. Payload CMS** — 2021→ | MIT | active (v3, Next.js-native)
- compose: collections/globals defined as TypeScript field-schema config → admin UI + REST/GraphQL auto-generated.
- config: code-first TS config files ("your config is your app"); no TTW schema builder.
- export (D6): passes by construction — config-as-code.
- reach: developers.
- security: field-level access-control functions; no extension sandbox.
- llm: declarative field schema in TS — good constrained-generation target.
- src: payloadcms.com.

**16. Keystone** — 2011→ (v6 rewrite 2021–23) | MIT | active-ish (Thinkmill; slower cadence)
- compose: lists (TS schema) → generated admin UI; composable fields.
- config: code-first TS.
- export (D6): passes by construction.
- reach: developers.
- security: declarative access-control rules per list.
- llm: TS schema declarative.
- src: keystonejs.com.

**17. Apostrophe** — 2009→ (A3 2020+) | MIT | active
- compose: widgets (schema-defined in JS/TS) composed into page areas; pieces; Nunjucks templates.
- config: code-first widget schemas; content edited in-context TTW (schema-constrained forms per widget).
- export (D6): content DB-bound; structure is code.
- reach: content teams (in-context editing); developers for widget types.
- security: admin permissions; server-side rendering (no client eval).
- llm: widget schemas declarative.
- src: apostrophecms.com.

**18. Cockpit CMS** — 2013→ | MIT (v1; some v2 core addons went proprietary) | active-ish (v2; development moved to a dedicated org; solo-led)
- compose: collections/singletons/forms defined TTW; REST-first; SQLite storage.
- config: JSON models + JSON storage.
- export (D6): passes at artifact level — JSON-in/JSON-out; a former contributor publicly exited over v2's security regressions and closed addons (noted, capture-grade).
- reach: developers (API-first).
- security: minimal; token-based API.
- llm: JSON-native.
- src: getcockpit.com; github.com/agentejo/cockpit.

**19. Sanity** — ~2016→ | **mixed: Studio MIT (OSS); content lake is closed SaaS** | very active
- compose: documents; schemas defined as TS/JS config (GROQ queries); Studio generates editing UI from schema.
- config: schema-as-code; content hosted (closed backend).
- export (D6): schema passes (code); content exportable via API.
- reach: developers + editors in Studio.
- security: granular API permissions.
- llm: schema JS declarative.
- src: sanity.io; github.com/sanity-io/sanity.

**20. Git-based CMSes — Decap CMS (ex Netlify CMS) + TinaCMS** — 2015 / 2018→ | both MIT-class | Decap: community-maintained; TinaCMS: active (OSS core + paid cloud)
- compose: admin UI over git-tracked content files (markdown/JSON/YAML).
- config: TTW editors whose every edit commits to files.
- export (D6): passes *perfectly* — the whole product is the TTW→versioned-file round-trip.
- reach: content teams.
- security: git-backed; no server of its own.
- llm: content files + schema.
- src: decapcms.org; tinacms.org.

*Adjacencies (named, not entries): Backdrop CMS (Drupal 7 fork, GPL, active); Grav (MIT flat-file); Kirby (source-available paid); Ghost (MIT, publishing-only); Craft CMS → axis 8.*
