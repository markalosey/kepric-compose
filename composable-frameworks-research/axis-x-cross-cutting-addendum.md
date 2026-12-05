# Axis X — Cross-cutting scheme-breakers (4 entries; the phenomenon outside the axes)

**1. Kubernetes / CRD-class configuration systems** — 2014→ (Borg lineage 2003→; CNCF 2015) | Apache-2.0 | very active
- compose: **the world's largest config-driven composition system** — systems composed from declarative YAML manifests reconciled by controllers; CRDs define user-typed resources (**validated by OpenAPI schema at admission**); Helm charts/Kustomize overlays as the package/variant layer.
- config: YAML file-first + TTW dashboards over it — the **GitOps round-trip** (ArgoCD/Flux) is the corpus's most-scaled instance of "TTW edit, versioned artifact, automated reconcile."
- export (D6): passes maximally (the entire discipline is the D6 test at planetary scale).
- reach: platform engineers (the business users of the infra world).
- security: RBAC + admission webhooks — schema-validation at the admission boundary; the config-layer security model at industrial scale.
- llm: Kubernetes YAML is the most LLM-generated config artifact in practice (copilots, K8s-GPT-class diagnostics) — prompt→config at scale, years before the app-builder world named it.
- why a breaker: config-driven composition succeeded first and hardest **outside application-building entirely** — the axes describe an industry sector, not the phenomenon.
- src: kubernetes.io; cncf.io; argo-cd.readthedocs.io.

**2. Grafana** — 2014→ | **AGPL-3.0 (the 2021 license pivot from Apache — a license-pivot datum for the weighting)** + paid cloud/enterprise | very active
- compose: dashboards as JSON model documents; panels composited; data sources as pluggable config.
- config: TTW dashboard builder whose artifact is **exportable JSON**; provisioning-as-files (dashboards/datasources as YAML/JSON in git) — the IaC discipline for visual artifacts.
- export (D6): passes (export/import native; provisionable).
- reach: SREs/analysts — the observability world's business users.
- security: RBAC/OAuth tiers (enterprise).
- llm: Grafana LLM app (log-summarization, auto-dashboards) shipped in commercial tiers — prompt→dashboard-JSON adjacent.
- why a breaker: TTW builder + JSON artifact + git provisioning with mass adoption — every Drupal-6 property, none of it an app builder.
- src: grafana.com; github.com/grafana/grafana.

**3. Godot** — open-sourced 2014; 4.x 2023→ | MIT | very active (the **2023 Unity runtime-fee exodus's beneficiary** — the event a config-relevant market datum: developers fled a licensing change to the open engine)
- compose: **scenes — node trees composed in a visual editor; .tscn scene files are TEXT** (declarative composition artifacts for interactive apps: nodes, transforms, wired signals).
- config: built-in editor IS the TTW builder; every artifact (scenes, resources, project.godot) is text-file-first; GDScript (a Python-like scripting language) as the escape hatch.
- export (D6): passes maximally — the editor writes round-trippable text that lives in git; the whole workflow is TTW-visual → text → diff → merge.
- reach: game developers + hobbyists at scale (the largest TTW-visual-builder population outside office software).
- security: no OS sandbox for GDScript (in-process trust, the Lua class) — the honest limitation line.
- llm: GDScript generation is common practice; scene-file generation is practical (text format makes it so).
- why a breaker: a full TTW visual composition system passing the D6 test cleanly — in games, wholly outside every axis.
- src: godotengine.org; github.com/godotengine/godot.

**4. Home Assistant** — 2013→ | Apache-2.0 core + add-on ecosystem | very active (the largest non-enterprise config-driven system by install count)
- compose: **YAML configuration for everything** (integrations, automations, scripts, scenes, dashboards); **Blueprints — shareable automation templates** (a genuine config-component exchange economy, the Drupal-recipes pattern in a consumer product); config flows (TTW wizard) and YAML coexist as first-class twins.
- config: YAML file-first; the TTW UI editor writes the YAML (the duality in production at consumer scale — millions of households round-tripping between wizard and text).
- export (D6): passes — the file IS the artifact; community share-ability (Blueprints) built on it.
- reach: homeowners — the corpus's only mass consumer composition population.
- security: the consumer-config-security reality (large exposed-instance counts — the datum that config freedom has a security bill; the shipped "assisted"/"good to go" config review flags as the platform's own answer); reverse-proxy/TLS discipline as the community norm.
- llm: **the strongest consumer prompt→config datum in the corpus: Home Assistant shipped LLM-assisted automations (2024) — natural language → automation YAML**, to millions of installs; supported models including local (Ollama) — prompt→config with a privacy-respecting option, shipped, mass-adopted.
- why a breaker: the largest real-world D6-passing, prompt→config-shipping system is a home-automation project, not an application framework.
- src: home-assistant.io; developers.home-assistant.io (AI/assisted docs).

*Addendum note (the generalization, stated once for rikai/togo — not a synthesis of the axes): TTW visual builders with clean text artifacts, git round-trips, schema-validated composition, and shipped prompt→config exist at every scale (planet-infra, enterprise observability, hobby games, consumer homes) **outside the application-builder industry the nine axes describe**. The axes bound a market; the composition phenomenon does not respect the market's boundaries. Named adjacencies kept out by scope: Apache Superset (Apache-2.0, active — the BI sibling: dashboards-YAML, import/export), Minecraft/redstone-class pop-culture composition systems (out of scope, named for the boundary), Zigbee2MQTT/device-configuration ecosystems (config-only, no composition algebra). The corpus's capture date: 2026-12-05.*
