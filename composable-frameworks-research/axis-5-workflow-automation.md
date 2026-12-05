# Axis 5 — Workflow/automation composers (8 entries)

**1. n8n** — 2019→ | **Sustainable Use License ("fair-code" — source-available, NOT OSI open source)** + paid cloud/EE | very active (SAP among investors; the category's OSS-brand leader)
- compose: nodes on a canvas (triggers, app nodes, logic, Code/JS escape hatch); sub-workflows composable.
- config: workflow JSON — declarative, TTW-built in the editor; import/export native.
- export (D6): **passes** — the canvas state IS a JSON artifact; round-trip import is first-class.
- reach: the Zapier-refugee class — ops/integration/mid-technical builders.
- security: self-host; encrypted credential store; the Code node is an unsandboxed escape hatch (trust = self-host perimeter).
- llm: **first-class prompt→config** — AI Workflow Builder shipped; **official n8n MCP server** connects Claude/ChatGPT/IDEs to live instances to build/edit/audit workflows; community n8n-mcp packages all ~525 node schemas (axis 9 carries the detail).
- src: n8n.io; n8n.io/mcp; github.com/n8n-io/n8n.

**2. Node-RED** — 2013→ (IBM Emerging Technology, born for IoT) | Apache-2.0 (OpenJS/Eclipse-era governance) | very active (4.x)
- compose: flows of wired nodes (function blocks, dashboards); 5000+ community palette nodes.
- config: `flows.json` file-first in ~/.node-red; admin editor TTW.
- export (D6): **passes** — flows are diffable JSON files; the classic of the axis.
- reach: IoT/tinkerers; maker-to-enterprise spread (Raspberry Pi → industrial gateways).
- security: **NodeSandbox optional VM isolation (nodejs-vm based — best-effort, not a hardened boundary; the docs say so plainly)**; admin API token auth.
- llm: flow JSON declarative — community flow-generation experiments; no first-party feature at capture.
- src: nodered.org; github.com/node-red/node-red.

**3. Windmill** — 2022→ | AGPL-3.0 core + paid SSO/EE | very active
- compose: flows/steps in Python/TS/Go/Bash — scripts auto-UI-ed from inferred schemas (the "turn scripts into internal tools" pitch); apps builder; schedules/webhooks.
- config: **workflows-as-code, file-first** (git-native) + Postgres state.
- export (D6): **passes strongly** — the artifact is code files in your repo.
- reach: developers-first.
- security: per-worker isolation options (nsjail-class), secret management, namespace RBAC — infrastructure-grade hardening.
- llm: AI generation of scripts/flows from the editor (prompt→step); AGPL posture.
- src: windmill.dev; github.com/windmill-labs/windmill.

**4. Activepieces** — 2022→ | MIT CE (all pieces) + paid EE (SSO) | very active (770+ pieces; MCP-native)
- compose: steps/pieces on canvas; branching logic; AI-step pieces.
- config: flow JSON DB-resident; UI import/export.
- export (D6): passes (JSON artifact).
- reach: Zapier-class business users (the explicit positioning).
- security: self-host perimeter; piece-level credential scoping.
- llm: **MCP server exposes every piece as a tool** — AI-agent-driven automation is a shipped feature, not a roadmap item (axis 9 cross-ref).
- src: activepieces.com; github.com/activepieces/activepieces.

**5. Huginn** — 2013→ | MIT | **dormant** (last major release ~2021; community maintenance)
- compose: **agents** (Ruby classes: WebsiteAgent, EmailAgent...) wired into scenario graphs — the ancestor whose vocabulary ("agents") the LLM era borrowed wholesale.
- config: scenario JSON in DB; UI TTW.
- export (D6): half — scenario export exists (JSON), credentials separate.
- reach: tinkerers/self-hosters.
- security: self-host Rails; agents run arbitrary Ruby where configured.
- llm: none (pre-LLM project; the naming collision with the LLM-agent "Huginn" lineage is itself a corpus datum).
- src: github.com/huginn/huginn.

**6. Kestra** — 2022→ | Apache-2.0 core + paid EE/cloud | very active
- compose: **declarative flows — YAML is the source of truth, the UI edits YAML**; event-driven orchestration (triggers, subflows, NVL namespace-scoped).
- config: YAML file-first; Git sync native; revisions tracked.
- export (D6): **passes strongly** — built as code-artifact-first.
- reach: data/platform engineers (the Airflow-alternative class).
- security: namespace RBAC, secret managers, per-tenant isolation.
- llm: **AI Copilot ships in-editor**: searches plugins, generates the flow YAML, **validates it before proposing** ("the flow is marked Valid when you see the proposal"); plus MCP server + Agent Skills for Claude Code/Cursor; "Fix with AI" on failures — the most explicit validate-before-accept loop captured in the corpus (axis 9).
- src: kestra.io/docs/ai-tools; github.com/kestra-io/kestra.

**7. Camunda & the BPMN engine family** — Camunda 7: 2013→ (Activiti fork), core Apache-2.0, EOL'd 2025-era; **Camunda 8**: 2021→, Zeebe engine **source-available** (Zeebe Community License: MIT + no-commercial-workflow-service clause), web apps **proprietary — free for dev/non-prod only, production needs Enterprise** (verified against Camunda's 2024 licensing blog + docs) | C8 active. Family: **Activiti** (Apache-2.0, dormant), **Flowable** (Apache-2.0 core + paid, active), **Bonita** (GPL CE, slowed), **jBPM** (Apache-2.0, Red Hat/Drools lineage, active-ish), **bpmn.io** (the open BPMN.js modeler, BSD/MIT-class, very active).
- compose: **BPMN 2.0 XML** — the OMG-standard declarative process language (+DMN decision tables); engines execute; the modeler is TTW for process analysts.
- config: `.bpmn` XML files (+DMN XML); deployment to engines.
- export (D6): **passes by standard** — the interchange artifact IS versioned XML (the standard's whole point).
- reach: process analysts — BPMN's founding audience is the business user, via constrained declarative diagrams.
- security: **process steps are engine-constrained by construction** (declarative task graph; no arbitrary code in the declarative core — code escapes via Java delegates/connectors); one of the corpus's oldest sandbox-by-constraint stories.
- llm: BPMN/DMN XML is a clean constrained-generation target; community experiments captured in axis 9; no first-party prompt→BPMN verified.
- src: camunda.com; camunda.com/blog/2024/04/licensing-update-camunda-8-self-managed; bpmn.io; github.com/camunda.

**8. Automatisch** — 2021→ | AGPL-3.0 core + paid cloud | active-ish (open-source Zapier; solo-founder origins, steady cadence)
- compose: flows of triggers/actions (Zapier-shaped).
- config: flow defs DB-resident; UI TTW.
- export (D6): half — export exists at flow level.
- reach: business users (the "open-source Zapier" pitch).
- security: self-host; encrypted credentials.
- llm: none first-party at capture.
- src: automatisch.cloud; github.com/automatisch/automatisch.

*Adjacencies (named, not entries — the code-first durable-orchestration pole, kept out as the axis's declared boundary): Apache Airflow (DAGs-as-Python), Prefect, Dagster, Temporal (code-first durable execution — the explicit anti-config counter-pole the corpus needs for contrast); Pipedream and Trigger.dev (code-first SaaS/JS lanes); Sema4ai/Robocorp-class agent runners — adjacency only. The Zapier/Make closed leaders live in axis 8.*
