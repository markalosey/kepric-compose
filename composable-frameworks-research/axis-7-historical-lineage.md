# Axis 7 — Historical lineage (21 entries)

**1. dBase/xBase family** — dBase II 1980 (Ashton-Tate)→; VFP support ended 2008 (mainstream; OSS continuations since) | CLOSED historically (dBASE LLC still sells it); continuations: **Harbour** (OSS, GPL-family, active-small), xHarbour (OSS, dormant), Alaska xBase++ (closed, active) | VFP DEAD; dBASE/dBase-class commercial quiet-active; Harbour alive
- compose: DBF tables + screen/report formats + the xBase 4GL (the original "data-first app building" mass phenomenon — the install base that proved business users build apps).
- config: forms/screens as proprietary binary artifacts (weak export) + PRG code.
- export (D6): weak (binary FMT/SCX; text code separately) — the era's limitation that the modern config-export lineage answers.
- reach: the original "power user" class — accountants built accounting systems.
- security: none worth the name (pre-network assumptions).
- llm: dead surface; lineage-datum only.
- src: dbase.com; harbor.sourceforge.io; en.wikipedia.org/wiki/Visual_FoxPro.

**2. PowerBuilder** — 1991→ (PowerSoft→Sybase→SAP→Appeon 2016) | CLOSED (commercial IDE) | **actively developed** (2025 R2, June 2026; published support lifecycle — verified)
- compose: **DataWindow** — the canonical declarative data-UI component (SQL + presentation + editing in one painter-defined object); painters (visual object designers); PFC framework era.
- config: PBL binary libraries (source-exportable via ORCA/tooling — awkward text round-trip); DataWindow syntax export as text exists.
- export (D6): half-pass — SRD/DataWindow text export vs binary PBLs (the era's classic pain).
- reach: enterprise developers (the "7% of enterprise apps" generation).
- security: app-level; none at composition layer.
- llm: none; the DataWindow concept (declarative data-UI unit) recurs in every modern builder — lineage-datum.
- src: powerbuilder-systems.com (lifecycle pages); appeon.com.

**3. Delphi** — 1995→ (Borland→Embarcadero/Idera) | CLOSED (commercial; Community editions free-tier) | active (12.x era)
- compose: VCL component composition (drop controls on forms, wire event handlers) + FireMonkey cross-platform; the RAD archetype alongside PowerBuilder.
- config: **DFM form files — text-serializable** (the D6 test passes at form level: forms as text artifacts in projects); Pascal source.
- export (D6): passes at artifact level (DFM text round-trip is clean).
- reach: developers; component marketplace era made composition third-party rich.
- security: compiled native code; none at composition layer.
- llm: none first-party; ObjectPascal+DFM is generable text.
- src: embarcadero.com; docwiki.embarcadero.com.

**4. Visual Basic / VBA** — VB1 1991→; VB6 support ended 2008 (community petitions ran to 2020s); VBA embedded in Office 1993→ and **still shipping**; VB.NET (2002→) a separate lineage | CLOSED (Microsoft) | VB6 DEAD; VBA alive-in-Office; VB.NET active
- compose: form designer + event handlers (FRM text-serializable); VBA = macro composition inside the world's dominant office data model.
- config: FRM/VBP text files (VB6 passes D6 at file level); VBA stored in binary Office containers (weak export — the pain behind the VBA-export tooling industry).
- export (D6): passes (VB6 forms) / half (VBA embedded).
- reach: **the largest business-developer population ever assembled** (the lineage-datum: business users built production systems in VB6/VBA at scale).
- security: none structural (the macro-virus era is the historical lesson in unsandboxed TTW code).
- llm: VBA remains a top LLM-generated-language (Office-scripting prompts — an unplanned continuation).
- src: microsoft.com (VBA docs); classicvb.org (petition-era record).

**5. Microsoft Access** — 1992→ | CLOSED (Microsoft; bundled with M365) | active
- compose: tables/queries/forms/reports/macros built TTW in the designer — **the Drupal-class TTW exemplar of the desktop era**.
- config: .mdb/.accdb binary containers; VBA escape hatch.
- export (D6): **weak — binary file format, no clean text diff** (the known pain; export tooling exists but the format fights versioning).
- reach: exceptional — non-programmers built departmental systems for three decades.
- security: Jet security model; none at composition (macros + VBA unsandboxed — the persistent threat-model datum).
- llm: none; the .accdb container resists generation; Access's modern relevance is as the D6-test's canonical failure case.
- src: microsoft.com/access.

**6. FileMaker** — 1985→ (Nashoba→Claris→FileMaker Inc./Apple; Claris International 2019→) | CLOSED (Apple subsidiary product) | active (annual releases)
- compose: tables + **layouts** (painter-designed UIs) + scripts (TTW script builder) + relationships graph — the end-user app platform that never died.
- config: .fmp12 container; **DDR (Database Design Report) XML export** + clipboard-based schema copy — the era's genuine export answer.
- export (D6): half-pass — DDR XML for review, container for state (diffing needs tooling; Claris shipped a CLI in recent versions).
- reach: exceptional and durable (small-org CRUD apps, education, healthcare).
- security: Accounts & Privilege Sets (built-in row/table-level authorization — stronger than most desktop-era peers).
- llm: container resists generation; FileMaker AI features (2024+: local model integration on-device) are content-class, not config-gen.
- src: claris.com.

**7. Lotus Notes/Domino** — 1989→ (Iris Associates→IBM→HCL 2019) | CLOSED (HCL) | active-commercial (Nomad web/mobile era)
- compose: **forms/views/pages/agents designed TTW in the client** by power users; document-database (NSF) with built-in replication and security — the closest the 90s came to Drupal-class TTW app-building, deployed in the world's largest enterprises.
- config: NSF binary containers; **DXL XML export** (partial text round-trip); formula language + LotusScript embedded.
- export (D6): half-pass — DXL exists but lossy/awkward (the community pain for decades).
- reach: power users built production workflow apps (the template-library culture — installable app templates).
- security: **ECL (Execution Control List) — signed-code sandbox model, years ahead of its time** (plus granular ACLs on every document) — a genuine historical TTW-security story.
- llm: none; legacy.
- src: hcltech.com/domino; notes.net historical materials.

**8. HyperCard** — 1987→1998 (Apple; Bill Atkinson) | CLOSED | DEAD (last free release 1996; discontinued 2004 all support)
- compose: **cards/stacks/backgrounds** + HyperTalk (near-natural-English scripting) — "programming for the rest of us," the direct ancestor of the wiki and of LiveCode.
- config: stack binary + scripts; the composition unit (card) anticipated block-based UIs.
- export (D6): weak (binary stacks).
- reach: schoolteachers, librarians, artists built real tools (the pre-web proof of mass end-user development).
- security: none (the era's freedom; also its lesson — Apple killed it partly for platform-control reasons).
- llm: lineage-datum: "natural-language-ish scripting for non-programmers" is the LLM era's inheritance from HyperTalk.
- src: archive materials; Atkinson interviews ( folklore.org ).

**9. LiveCode** — 1990 (MetaCard)→ Runtime Revolution→LiveCode Ltd | open-sourced via Kickstarter 2013 (GPL community edition) → **returned to closed-source Aug 2021** (v9.6.4+; community discontinued) | CLOSED, active-commercial (the open-code archives remain)
- compose: HyperCard-lineage stacks + English-like xTalk scripting; compile to desktop/mobile/web.
- config: stack files + scripts.
- export (D6): half (stacks binary; scripts text-extractable).
- reach: education and hobbyist end-users (the lineage continued).
- security: none structural.
- llm: **the cautionary license datum**: an open-source pivot that reverted when free consumption outgrew funding (CEO interview on the record) — captured for the weighting lens.
- src: livecode.com; theregister.com/2021/09/06/livecode_interview (the reversion interview).

**10. LabVIEW** — 1986→ (National Instruments) | CLOSED | active (2024+ releases)
- compose: **dataflow graphical programs (G)** — block diagrams (wired nodes) + front panels; the composition surface IS the diagram.
- config: VI binary files (+ diff/merge tooling exists); visual language.
- export (D6): half (text round-trip exists via tooling; binary-native).
- reach: scientists/engineers (non-software professionals building instruments — the deepest non-programmer composition story in engineering).
- security: none structural (lab context).
- llm: diagram-level generation not practical; the dataflow composition lineage feeds axis 5's node-wire UIs.
- src: ni.com/labview.

**11. ColdFusion / Lucee** — CF 1995→ (Allaire→Macromedia→Adobe) | Adobe CF CLOSED, active (2023 era); **Lucee** open-source server (2015 fork, permissive-class license), active
- compose: CFML — **HTML-like tags** (cfquery, cfoutput...) + script syntax; app = CFM templates + Application.cfc (the original web RAD — markup-shaped application composition).
- config: template files first (D6 passes at file level).
- reach: the first web-generation's fastest business-web lane (the "cfquery did the database" culture).
- security: historically the lesson: early versions shipped permissive defaults, generating a decade of vulnerable CF deployments (a canonical history datum for the security lens).
- llm: CFML is generable text; no first-party.
- src: adobe.com/coldfusion; lucee.org.

**12. Spreadsheets-as-config** — VisiCalc 1979→, Lotus 1-2-3 1983→, Excel 1985→ | CLOSED (Excel; LibreOffice OSS) | active; **the most-deployed end-user reactive programming system ever**
- compose: grid + formulas — **declarative reactive programming with automatic dependency resolution**, mastered by hundreds of millions of non-programmers (the strongest historical evidence for "business users author behavior via constrained declarative means").
- config: workbook files (binary formats; OSS tooling can text-serialize; the artifact-class pain known to every data team).
- export (D6): half (format friction dominates; the content is versionable in principle).
- reach: universal — the reach benchmark all later EUD tools are measured against.
- security: the class's canonical failures (formula injection, macro malware) — history's clearest datum on unsandboxed end-user computation; modern responses (Excel script runtime, sandboxed lambdas) named inline.
- llm: spreadsheet formulas are a top LLM use case; the lineage-datum (Simon Peyton Jones' forms/lambda research line, 2003→) named as the academic bridge.
- src: microsoft.com/excel; Simon Peyton Jones et al., "A User-Centered Approach to Functions in Excel" (papers).

**13. MDA/MDD + Eclipse modeling** — OMG MDA 2001 (open spec); EMF 2002→ (Eclipse Modeling Framework, EPL, active); Xtext/GMF era 2006→ | open (EPL; research) | niche-active (industrial embedded/MBSE: Capella EPL, active)
- compose: **platform-independent models** as the primary artifact → generators produce code (the "model is the app" doctrine — the academic-industrial maximalist push for config-over-code).
- config: structured model files (Ecore/XMI XML — file-first, diffable).
- export (D6): passes (models in repos; the method's whole premise).
- reach: specialists (the doctrine never crossed to business users — the recorded gap between MDD's ambition and its reach).
- security: none at composition (models are validated structures; generated code inherits nothing special).
- llm: model-driven + LLM-generation is an active research adjacency; models are natural constrained targets (lineage-datum).
- src: eclipse.org/emf; omg.org/mda; Capella: eclipse.org/capella.

**14. JetBrains MPS + language workbenches** — MPS 2009→ (JetBrains) | Apache-2.0 | active-ish (JetBrains investment cycles); research line: Fowler's language-workbench essays (2011), Spoofax (Eclipse/Rascal lineage, TU Delft), Intentional Software (DEAD, the cautionary arc)
- compose: **projectional editors** — no parser, all edits are structure-preserving tree operations: **syntactically-invalid states are unreachable by construction** (the corpus's strongest historic precedent for deterministic validation of authored structure).
- config: DSLs authored per domain (the meta-move: build the constrained language the business users then use).
- export (D6): passes (models in repos).
- reach: DSL designers; end users only when the DSL succeeds.
- security: none at composition (that is the point — constrained by language design).
- llm: the projectional-editing idea (structure-only mutations) is a live research adjacency for agent-authored artifacts; named, not adjudicated.
- src: jetbrains.com/mps; github.com/JetBrains/MPS; martinfowler.com (language workbench essays).

**15. Software product lines + feature models** — Kang FODA 1990; SEI/CMU product-line practice 1990s→; foundations text 2005 | research/open (Pohl/Böckle/van der Linden); **FeatureIDE** (2010→, Magdeburg/Marburg/Braunschweig) | LGPL (Eclipse plug-ins — verified via Marketplace, updated 2026) | active-academic
- compose: **feature models** (AND/OR/XOR trees of product capabilities) → valid configurations enumerated/proven by SAT solvers — **configuration-space-as-first-class-artifact, decades before "config-driven" was a product category**.
- config: XML feature models + configurations; reasoning via SAT.
- export (D6): passes (feature models + configs are versioned artifacts).
- reach: domain engineers (industrial variant management — automotive/medical).
- security: none at composition (constraint satisfaction is the security story's distant cousin: invalid combos unreachable).
- llm: feature models as constrained generation spaces — a direct theoretical underpinning for the axis-9 lens (captured as lineage, not adjudicated).
- src: featureide.github.io; cs.cmu.edu (FODA), SPLC proceedings.

**16. EUD research + blocks programming** — Nardi's "A Small Matter of Programming" 1993; Ko et al. learning-barriers 2005; Myers' Natural Programming (CMU); Sarkar's interactive-programming thesis 2015; **Scratch** (2007→, NP-class Scratch Foundation, OSS tooling, very active) and **MIT App Inventor** (Google 2010→MIT 2012→, OSS, active) | open research + OSS exemplars | active
- compose: **blocks visual programming** (jigsaw-shaped constrained syntax — invalid programs can't snap together) — the strongest-ever demonstration of composition constrained by shape.
- config: projects as JSON/SB3/XML artifacts (file-first).
- export (D6): passes (project files export/import; App Inventor's .aia zips).
- reach: children and non-programmers building real apps (App Inventor: production Android apps built by students).
- security: by-construction (no text injection surface; the constrained-syntax security claim in its purest form).
- llm: the EUD research program (what barriers block business users) is the direct scholarly frame for the effort's question; App Inventor blocks generation from prompts exists in research prototypes (captured).
- src: scratch.mit.edu; appinventor.mit.edu; Nardi 1993; Ko et al. 2005 (CHI).

**17. Flow-based programming** — Morrison FBP 1970s (IBM), book "Flow-Based Programming" (2010, free edition) | concept open; **NoFlo** (2013→, Henri Bergius, OSS MIT-class) + Flowhub editor, quiet-active-small; Yahoo! Pipes (2007–2012, DEAD — the browser-compose-dataflows experiment) | dormant-but-foundational
- compose: **networks of bounded-buffer information packets between black-box processes** — the direct intellectual ancestor of Node-RED/n8n/Windmill's canvas metaphor (Node-RED's creators cite FBP lineage).
- config: flow definitions as JSON graphs (NoFlo .fbp text DSL too — file-first).
- export (D6): passes (flows as files).
- reach: developers; Yahoo! Pipes aimed at business users and died (the reach datum).
- security: process isolation inherent to FBP's model (the original design's sandbox-by-architecture).
- llm: flow-graphs are the axis-9 prompt→config frontier's most-shipped shape; this is the concept's origin point.
- src: jpaulmorrison.com/fbp; flowbased.org; github.com/noflo/noflo.

**18. OpenLaszlo** — 2002→ (Laszlo Systems; open-sourced 2004, CPL-family) | open | **dormant/dead** (last releases 2010s era)
- compose: **LZX** — declarative XML UI + embedded JS compiled to Flash or DHTML: the RIA era's "declare the app in XML, compile everywhere" bet.
- config: XML application source (file-first; compiler-validated).
- export (D6): passes (source in files).
- reach: developers (consumer-facing rich apps pre-iPhone).
- security: compiler-validated declarations; Flash-era runtime issues dominated.
- llm: LZX's declarative-XML+constrained-script shape is exactly the modern generation-target shape; a dead-but-influential datum (the pattern recurred in Adobe Flex and resurfaced as today's JSON trees).
- src: openlaszlo.org (archive); github.com/openlaszlo.

**19. Apache Flex (ex Adobe Flex)** — Flex 2004→ (Macromedia/Adobe); open-sourced 2007–2011, Apache TLP 2012 | Apache-2.0 | **dormant** (foundation-era maintenance; Apache Royale continuation, active-small)
- compose: **MXML** — declarative XML markup for UI composition + ActionScript logic; compiled SWF (and later JS via Royale).
- config: MXML/AS files (file-first; compiler-validated markup).
- export (D6): passes (source in files).
- reach: enterprise developers (the 2005–2012 enterprise-RIA standard).
- security: compiled sandbox (Flash Player's model — both the isolation story and the eventual security-liability story).
- llm: none; lineage-datum (the declarative-UI-markup pattern that XAML/Qt-QML/in modern JSX all echo).
- src: flex.apache.org; royale.apache.org.

**20. XAML lineage** — XAML 2003–2006→ (Microsoft: WPF/Silverlight/UWP/WinUI/MAUI) | Microsoft XAML CLOSED (MAUI active, 2023+); **Avalonia** (2013→, MIT, active, 11.x) and **Uno Platform** (2014→, Apache-2.0-class, active) — the OSS cross-platform continuations | lineage ALIVE and current
- compose: **declarative XML UI with two-way data binding** + the MVVM pattern (the composition doctrine this lineage normalized; MVVM then spread to the web via Knockout et al.).
- config: XAML files (file-first; compiler-validated markup — binding expressions statically checked to a degree).
- export (D6): passes (source in files).
- reach: developers.
- security: markup-compiled; no runtime eval of markup (the declarative-surface claim).
- llm: XAML is heavily LLM-generated in practice (the MAUI/WinUI community norm); named, not adjudicated.
- src: microsoft.com (MAUI); avaloniaui.net; platform.uno.

**21. Qt/QML** — Qt 1995→ (Trolltech→Nokia→Qt Company); QML (Qt Quick) 2009→ | tri-license: LGPL-3/GPL-3/commercial | **very active** (6.x; the embedded/automotive UI standard; KDE desktop)
- compose: **QML — declarative JSON-like UI language** with property bindings (a reactive dependency graph, spreadsheet-style) + constrained JS inline; C++ behind.
- config: QML files (file-first; schema-of-the-language validated by tooling — qmllint).
- export (D6): passes (source in files).
- reach: developers.
- security: QML's restricted JS environment (no arbitrary file/socket access from pure QML — a real constrained-runtime boundary, the sandbox-by-language story in production for 15+ years).
- llm: QML is generable constrained markup; no first-party.
- src: qt.io; doc.qt.io (QML reference).

*Adjacencies (named, not entries): **Oracle APEX** (closed, free with Oracle DB, active — the 4GL lineage's most direct modern enterprise descendant, with a genuine export story (app export as SQL install scripts — passes the D6 test); named here as the axis-8 omission surfaced during capture, flagged rather than silently dropped); Progress OpenEdge ABL (closed 4GL, active); 4th Dimension/4D (closed, Mac-origin, active); Alpha Anywhere, Servoy (closed RAD-era survivors); the compiled-declarative-UI languages pole: SwiftUI (Apple, CLOSED), **Jetpack Compose** (Google, Apache-2.0, active) — declarative code-not-config, named to keep the pole honest; NS Basic/AppStudio (closed, VB-script mobile, quiet); DataEase/R:Base-era PC databases (dead); Taligent/IBM VisualAge class experiments (dead).*
