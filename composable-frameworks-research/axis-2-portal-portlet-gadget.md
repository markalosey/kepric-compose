# Axis 2 — Portal/portlet/gadget era (10 entries)

**1. JSR-168 / JSR-286 (Portlet Specifications)** — final 2003 / 2008 | open JCP specs | settled/dead-quiet
- compose: portlets — server-side UI components rendering markup fragments composed into portal pages.
- config: portlet.xml deployment descriptors (file-first) + per-user portlet preferences (DB, TTW-editable).
- export (D6): half — portlet.xml is versioned; portal page layouts are portal-proprietary (see Liferay LAR).
- reach: admins composed pages TTW; portlets were Java developers'.
- security: container isolates namespace/lifecycle, NOT code (full Java EE); WSRP (OASIS 2003, dead) allowed remote portlets. Reference impl: Apache Pluto (Apache-2.0, dormant).
- llm: XML descriptors declarative.
- src: jcp.org (JSR-168, JSR-286).

**2. Liferay Portal** — 2004→ | LGPL-2.1 CE / proprietary DXP | active
- compose: portlets → "fragments"; pages composed via drag-drop admin; themes/layout templates as files.
- config: DB rows for page/portlet config; file artifacts for themes; **LAR** (Liferay Archive) exports site structure/config.
- export (D6): half-pass — LAR is a site-level export artifact, not a clean text diff; staging tooling.
- reach: portal admins TTW.
- security: portal ACL; portlets unsandboxed (runs on OSGi — see OSGi entry).
- llm: layout config DB-bound.
- src: liferay.com; github.com/liferay/liferay-portal.

**3. Apache Jetspeed** — J1 ~2002; J2 2005 | Apache-2.0 | dormant (no release since ~2016) — dead-but-influential
- compose: portlet engine; **PSML** (Portal Site Markup) — XML page/portlet-placement definitions: a file-first page-config exemplar.
- export (D6): passes on pages (PSML); dead project.
- src: portals.apache.org/jetspeed-2.

**4. eXo Platform** — 2003→ | CE: AGPL (7.0; LGPL historically) + paid platform | active (7.1 Nov 2025; AI-ausmentiert 2026)
- compose: portlets/gadgets; spaces; TTW page composer.
- config: DB-bound portal config.
- export (D6): weak at page level; packaging for extensions.
- reach: intranet admins.
- security: JAAS-based; gadget server heritage from Shindig.
- llm: platform shipped multi-LLM AI features (2026, closed-model).
- src: exoplatform.com.

**5. uPortal (Apereo/JA-SIG)** — ~2001→ | Apache-2.0 | active (v5.17; v6 in development)
- compose: JSR-168/286 portlets; **DLM** (distributed layout management) — fragment owners publish layout fragments composed into user pages (a genuinely config-driven composition model).
- config: layout fragments in DB + XML; portlets file-first.
- export (D6): partial.
- reach: higher-ed IT.
- security: portal ACL.
- llm: n/a (no AI features).
- src: apereo.org; github.com/uPortal-Project/uPortal.

**6. Apache Rave** — 2011–2016 (TLP Mar 2012; retired to Attic Jan 2016) | Apache-2.0 | DEAD
- compose: the "next-gen" portal merging OpenSocial gadgets + W3C widgets — the convergence endpoint of the gadget era.
- influence: proved the gadget-widget merger; its death closed the era's mainline.
- src: attic.apache.org/projects/rave.html.

**7. Apache Shindig + OpenSocial** — Shindig 2007–2015 (TLP 2010; retired Oct 2015) | Apache-2.0 | both DEAD
- compose: **gadget XML** — a declarative component format (<ModulePrefs>, UserPrefs, views, HTML/JS content); Shindig the reference container; OpenSocial (2007→, spec + social APIs; W3C handover ~2015, dormant).
- export (D6): the gadget XML IS a versioned component artifact (the era's best answer).
- influence: the direct ancestor of embeddable-widget thinking (and of n8n-class "node" packaging rhetoric).
- src: attic.apache.org (Shindig); opensocial.org (dead).

**8. W3C Widgets + Apache Wookie** — spec era ~2008–2013 | open W3C spec; Wookie Apache-2.0 | Wookie retired Mar 2016 — DEAD
- compose: packaged web apps (config.xml + content zip) — an early "component = declared package" standard; shelved.
- src: w3.org (Widget Packaging); attic.apache.org (Wookie).

**9. OSGi** — 1999 (Alliance; R1 2000)→; now Eclipse OSGi Working Group | specs EPL/Apache-dual; impls Apache-2.0 (Felix), EPL (Equinox) | active (embedded/IoT niche)
- compose: bundles (JAR + manifest headers) wired by a services registry; **Declarative Services** — components declared via XML/annotations.
- config: manifest headers + DS component XML (file-first, statically analyzable).
- export (D6): passes — manifests/DS files are the versioned wiring artifact.
- reach: Java framework developers only.
- security: THE sandboxing story: module-layer encapsulation (private classpaces, service isolation) — a *class-level* sandbox, not an untrusted-code sandbox; the Java SecurityManager layer is effectively dead (deprecated/removed).
- llm: manifests/DS XML are clean constrained targets.
- src: osgi.org → eclipse.org; felix.apache.org.

**10. Enterprise mashup builders (IBM QEDWiki/Damia, JackBe Presto, Serena Mashups)** — ~2005–2012 | **CLOSED** | all DEAD
- compose: business users composed pages from IT-sanctioned feeds/widgets ("enterprise mashups") — the portal idea retold for feeds; swept away by the consumer web and SaaS.
- influence: the cautionary arc of "constrained composition for business users" inside the firewall.
- src: historical IBM/Software AG (JackBe acquired 2013) materials.
