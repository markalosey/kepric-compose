# assess/fused-vocabulary-grammar.md — THE ADVERSARIAL PASS ON THE L7 FUSED VOCABULARY GRAMMAR

**Effort:** `l7-fused-vocabulary` (Wave 1's second successor route) · **Packet:** `assess/fused-vocabulary-grammar` · **Seat:** hyoka (評価) · **Date:** 2026-12-06 · **Target:** synthesize/fused-vocabulary-grammar.md (§0–§13 whole), the composed FUSED VOCABULARY

**Instrument record (Clause 1, the session's first line):** session-start LIST enumerated `calculate`, `content-query`, `friction`, `junro`, `list_mcp_resource_templates`, `list_mcp_resources`, `path-info`, `read`, `read_mcp_resource`, `test` — the pack's six all present, the unearned set (`edit`/`langfuse`/`reflect`/`script`/`write`) all absent, consistent with the pin; `hikari-prod` connected (proven_surface + deliverable resources — deploy-corollary only, quiescent for this pass); no `hikari-local` server this session. FR-MEM-0565's class did not touch this session (no absent-tool assertion in the dispatch); no friction to file (find-before-create honored by the absence).

**The read seam, stated:** the grammar (573 lines) and all four sibling inputs read whole in eight read calls; the disclosed long-line tails (spec §2.1/§2.2/§4.1/§6.1/§7.1, arch §a/§d.0/§d.2, the census's headline, the mechanisms' summary) independently verified — not via the synthesis's own citations but via the **packet ledger's report projections and the L5 store's ruling record** (packets.jsonl + junro.json line 61), the authoritative surfaces: the census headline's tail, the L5 checkpoint's adopted set and six clauses, and the grammar's own piece-wise reports all cross-checked. The three zero-return exact probes (`inexpressible-as-set`, `never by reopening structure`, `literal-resolvable at`) are truncation-region fragments of the untracked docs-out tree — outside the index; their content is covered by the ledger's complete restatements of the same sections. No finding below rides unseen tail text.

**The verdict: ADVANCE** — zero-refuting, with findings below. The grammar is spec-compliant at every load-bearing clause, internally coherent across its fifteen ruling points, and its composition choices are honestly hedged where derived. The findings are refinements the checkpoint can adopt as riders or amendments; none blocks the ruling.

---

## THE CONSTITUTION CHECK — the no-deviations claim attacked (surface (a))

I attempted to refute §0's "Deviations are impossible for this seat… none surfaced." Verification method: each ruled-ground citation traced to its mechanics in the mechanisms leg and to its ruling form in the spec's §e (independently confirmed against the L5 store's ruling record). Results:

- **HY-2 registry as pair-check authority:** §1 and §3.1 carry it correctly (spec §e clause "further refinements"; ruling record confirms). SOUND.
- **HY-3 blueprints/ staging exclusion:** §9.0 carries all three exclusions (record graph, existence check, ID space). SOUND.
- **HY-1 strip condition:** §4.2 rides it exactly (layout edits = rules-touching scopes, the block carried). SOUND.
- **AS-1b + HY-4/5 (transitive closure, rename/migration extension):** §3.3 all six roles, the closure "iterated to a fixed point." SOUND.
- **HY-9 narration export store-resident:** not contradicted anywhere in the grammar; §9.3's fill-record placement (finding 4 below) is adjacent but does not touch it. SOUND.
- **HY-10 array key:** §4.1 applies the REFINED key (vocabulary-semantics of order) and honestly names the seam against the spec's pre-refinement example. SOUND — and the honesty is load-bearing (finding 6).
- **Q2/Q3/Q7/Q10/ORP-4/H12/H13/amendment 9, the two datums:** each verified at its mechanics. Q3 at the arg grain (§2.7's boundary test), H12 at the six roles, ORP-4's consent surface at §7.2, H13 candidate-carried-as-candidate at §10.3. All SOUND.
- **HY-6 replay stability:** carried at §6.2 and §7.3's check 3. SOUND — but see finding 2 for where the law's coverage is thin.
- **HY-12's floor:** §9.2's three cases carry the ruled clause (imports validate against the importing store's pin). SOUND.

**No silent re-litigation found.** The one place the grammar goes beyond instantiation — the v1/v2/v3 ladder (§1) — is correctly marked [H-togo] and §12.4 names it "confirmable without re-opening Q2." That is the lawful form.

---

## THE FINDINGS — L7-HY-1..L7-HY-11 (a fresh series; each: finding, evidence, price if unaddressed, cure and its lane)

### L7-HY-1 — The `"unbounded"` token needs its own admission-face rule, and the grammar's one-line defense under-prices it

**Finding.** §2.2 composes `maxLength` as "a positive integer **or the closed token `"unbounded"`** (a closed value-space member, admission-checkable — NOT a null, NOT a runtime sentinel; the null-free law is untouched)". The claim is directionally right but mechanically incomplete: in JSON Schema, an integer-or-string union at the admission face is exactly the kind of `oneOf` the structural authoring law (AS-10) disciplines; more importantly, the **projection face** pays: the served schema's `maxLength` property becomes a union type, and the prompt-borne constraint text must carry both branches — the grammar nowhere states that the served form for an unbounded Text field presents the token (or omits the property) consistently across engines. There is also an un-priced near-miss: the model emitting `maxLength: 0` or `maxLength: -1` passes shape only if the value rules declare "positive"; §2.2 says "positive integer" but leaves that constraint to §5.5's value-rules face, unnamed for this parameter.

**Evidence.** §2.2 verbatim; §2.10's caps arithmetic assumes the token is enum-weight-free (a union type is not free at the local lane's ≤2-alternative constraint — AS-2/spec §2.2); mech §a.4's parameter form carries no projection-face note for union parameters.

**Price.** An engine-specific drift at the heaviest-recurring field property (Text): the local lane's ≤2-alternative cap meets a union at every unbounded text field; unpriced near-misses at the value grain.

**Cure (spec-side rider at the checkpoint, RP-4's unlock clause):** one sentence naming the served form — "an unbounded Text field serves `maxLength` prompt-borne as 'no cap', never as a union in the emitted schema" — plus the positivity constraint named at the value-rules face. Cost: one paragraph; the lane is the checkpoint's ruling on RP-4, not a re-composition.

### L7-HY-2 — HY-6's replay-stability law is pinned to the explicit-clear member but not to the OTHER vocabulary surfaces that change meaning across versions

**Finding.** §6.2 correctly pins the explicit-clear member's semantics at introduction under HY-6, and §7.3's check 3 extends the law to "a new ACTION-class member." But the replay surface is wider than the action class: **the condition grammar's operators (§5.3), the trigger payload classes (§5.0 items 8–11), and the computed-source registry's arg schemas (§2.7) are all stored-artifact-resident and replay-relevant.** A v2 vocabulary that redefines `time-relative`'s arg shape or narrows the aggregation set would change what stored flows mean at replay — exactly HY-6's class. The grammar's own dispatch names this law "L6/L7's"; §12 carries "the law's own versioning design remains L6/L7's shared duty, carried" — honest, but the Q-sheet's RP-11 locks the aggregation set as CLOSED ({sum, count, min, max, average}) with no stated stability guarantee for it.

**Evidence.** §6.2, §7.3 check 3, §12's carry; spec §e clause 3 (the law "added to the gap register, L6/L7's to design"); the grammar's §5.3/§2.7/§5.0 lock closed sets with no cross-version stability note.

**Price.** A future vocabulary version can silently break stored flows' replay semantics at three surfaces the law's named application points (§6.2, §7.3) do not obviously cover.

**Cure:** a rider on RP-10/RP-11: "the closed sets locked at introduction (the condition operators, the trigger classes, the aggregation set) are replay-stable members — narrowing any of them is a migration-composing version change, never a silent schema edit." Cost: one sentence; the lane is the checkpoint's ruling text.

### L7-HY-3 — The condition grammar's four consumers do NOT have coincident arg domains, and §5.3's "same typed-arg grammar" over-claims by one case

**Finding.** §5.3 composes one closed condition-type set for four consumers (view filters, branch conditions, loop set-selectors, trigger when-clauses) — the composition's own fusion move, and at the operator level it is sound. But the dispatch's question is exact: **do the arg domains really coincide?** They do not, at one member: `sentinel-state` (§5.3's fifth condition type) is a runtime-data-lane vocabulary by the grammar's own classing (§6.3: "the sentinel set is a runtime/data-lane vocabulary… never a payload null"). A **view filter** over a sentinel-valued field is coherent (views filter data); a **branch condition** mid-flow over sentinel state is coherent (HA's precedent); but the **trigger's when-clause** and the **loop's set-selector** consume the condition grammar at different lifecycle points — and the grammar nowhere classes which condition types are legal in WHICH consumer. The trigger's when-clause over `sentinel-state` is the record-event trigger firing on "unpopulated" — plausibly legal, but the semantics (does a record entering a sentinel state fire the trigger?) are unspecified. The grammar says "the same typed-arg grammar across all four" — true of the grammar, unverified at the per-consumer legality face.

**Evidence.** §5.3 verbatim; §6.3's classing; the four consumers' different lifecycle points (§5.0 item 9's when-clause, §5.1's loop).

**Price.** A schema-authoring ambiguity: the per-kind schemas must either admit all five condition types everywhere (an incoherence at the trigger face) or per-consumer legality must be classed — and the grammar doesn't say which, leaving the schema author (the platform) without a rule.

**Cure:** a rider on RP-10 (or a §5.5-grade note): "the per-consumer legality of condition types is schema-authored per consumer — the grammar fixes the TYPE set; the schemas fix which types each consumer admits." Cost: one sentence; the checkpoint's rider on RP-10's unlock. This is SOUND-WITH-REFINEMENT, not a defect of the composition's direction.

### L7-HY-4 — RP-3's data-lane retirement names the choreography but leaves the DUTY unassigned — the seam is named twice and owned zero times

**Finding.** §3.2 cost 4 composes RP-3 (refuse-while-referenced extended to the data lane) and says "named here so it is not lost; never built here" — and RP-3's Q-sheet entry repeats "the machinery itself L1/L10 route material, named here so it is not lost." The dispatch's question — "does the grammar leave the data-lane duty assigned?" — is answered: **no.** The duty is named as "L1/L3/L10 route material" (§3.2) and "L1/L10" (RP-3) — two different route lists, and neither is a routed assignment in the L7 route's own successor-contract form (the arch §g stubs route scope; the grammar has no per-layer stub of its own to hand the seam to). Compare the spec's precedent: its gap register assigns each carried gap to a named route ("[L7's]", "[L9's]"). G-rikai-1's data-lane CHECK seam gets the same treatment ("L1/L3/L10 route material"). The successor waves exist (arch §j: Wave 3 carries L1/L3, Wave 4 L10) — but nothing in the L7 record names WHICH wave/route the data-lane check duty lands in, and L7's own §12 does not carry G-rikai-1/RP-3 into a routed gap.

**Evidence.** §3.2 cost 1 and cost 4; RP-3's entry; §12's gap list (G-rikai-1 named "L1/L3/L10 route material, never built here" — carried, not routed); spec §(d)'s assignment precedent.

**Price.** The seam is real and load-bearing (the honesty invariant's data-lane coverage); the risk is the route waves composing without it — Wave 3's L1/L3 and Wave 4's L10 would each need it, and neither route's stub names it (the stubs predate the grammar).

**Cure:** the checkpoint's ruling text routes it: "G-rikai-1 + RP-3's data-lane machinery are named inputs to the Wave 3 L1/L3 routes and Wave 4's L10 route." Cost: one line at the ruling. This is the pass's most actionable finding — the composition is honest but the hand-off is un-owned.

### L7-HY-5 — The demand-signal's intent-refusal lane is served-schema-dependent, and the capture's reliability rides a mechanism the grammar doesn't price

**Finding.** §7.1's third queue hooks "the model's own refusal utterance ('I can't do that') + the user's ask." The dispatch asks two exact questions: **is that narrated reliably? is the refusal itself served-schema-dependent?** Yes to the second, and the grammar under-prices both. A model that refuses because it did not understand the served projection (a weak local model's hallucination-avoidance) produces the same utterance class as a genuine inexpressibility refusal — the noise-classing duty (§7.0, HY-8's generation-lane record) classes engine/lane, but the grammar's own text says the intent-miss "never produces a schema error, so the capture hooks the model's own refusal utterance" — an unstructured channel whose capture fidelity is exactly the "telemetry trust" cost §8.2 names, yet no mitigation is composed for THIS lane specifically (the other three lanes capture structured rejects mechanically).

**Evidence.** §7.1's third queue; §8.2's cost 3 ("the signal's quality is the capture's fidelity, and the signal is noisy — §7.0's noise-classing duty is the mitigation, never a cure"); mech §d.2's identical form.

**Price.** The EXTENSION queue — the demand-first inversion's PRIMARY feed (RP-13's whole bet) — rides the least reliable capture lane of the four. The inversion's steering quality is bounded by an unmechanized capture.

**Cure (refinement, not a flip):** a rider naming the mitigation's form — "the intent-refusal lane's capture is best-effort by construction; the demand-evidence review (§7.3 check 6) is the quality gate that separates genuine inexpressibility from model noise before any component is admitted; the lane's known-unreliability is priced into RP-13's telemetry-trust cost." The pieces all exist in the grammar; the connection is one sentence at the ruling.

### L7-HY-6 — The layout's wholesale classing of block children is right under the ruled key — and the grammar's honest seam statement should be carried into the checkpoint's ruling text, not just §4.1

**Finding.** The dispatch's question: "is the wholesale classing of block children right under the ruled key?" **Yes** — HY-10's refined key (vocabulary-semantics of order) classes block children wholesale (position carries no meaning the platform executes), and the census's §A.3 evidence is the ruled key's own example. But §4.1's seam statement — "the spec's §8.1 pre-refinement example named 'block children' under order-as-data; HY-10's refined key re-keyed the test" — is a genuine tension the checkpoint should ratify explicitly, because a future reader of the SPEC (not the grammar) will find §8.1's stale example. The spec's §8.1 was not edited post-HY-10 (its text still carries the pre-refinement example; the refined key lives in §8.1's post-ruling paragraph "The class test's key, refined at the checkpoint"). The grammar resolves it correctly; the checkpoint should carry the resolution as a ruling rider so the spec's stale example is never re-derived.

**Evidence.** Spec §8.1's two paragraphs (the pre-refinement example list includes "block children (a page's section order)"; the post-ruling paragraph carries the refined key); grammar §4.1's seam statement.

**Price.** Low — but the spec-drift class is this seat's mandate: a stale example inside a ruled document is the class of drift verify locks in.

**Cure:** the checkpoint's ruling on RP-2 carries: "HY-10's refined key resolves the spec §8.1 pre-refinement example list; block children are wholesale under the refined key (the grammar §4.1's resolution ratified)."

### L7-HY-7 — RP-9's manifest-shape default leaves the blueprint-economy's TRUST surface partially un-reviewed: the demand-evidence check covers vocabulary components, not blueprints' semantic harm at scale

**Finding.** The dispatch's question is exact: "does the gate's demand-evidence check cover the blueprint-economy's trust surface, or only vocabulary components?" §7.3's six checks + the seventh duty govern **platform-authored vocabulary components**; §8.1 Form 2 governs blueprints with "admission (total, mechanical) + optional signature + review (the human leg)." The human review leg carries the semantic-harm class — but WHO reviews, at what cadence, and with what demand-evidence discipline, is uncomposed for the community-blueprint case. The mechanisms' e.1 names the class; the grammar's Form 2 carries it forward but the review leg's operational shape (a curated catalog per HA's Marketplace precedent — the composed default's own cited form — implies a platform-side curation surface) is left at "the human leg" unpriced. For a non-commercial, foundation-governed economy (Q10), "the human leg" is an unpriced standing operational surface — the same class as the signature-infrastructure bill the grammar DID price (§8.1's key-distribution cost).

**Evidence.** §8.1 Form 2; §8.1's signature cost paragraph (the pricing precedent the review leg lacks); mech §e.1; Q10's foundation shape.

**Price.** The economy's cold-start cure (the seeds) is platform-authored and reviewed by construction; the COMMUNITY lane's review leg is the unpriced half. If unaddressed, the community blueprint lane either grows an unreviewed catalog (the semantic-harm class at the economy's grain) or stalls on an unbuilt review surface.

**Cure:** a rider on RP-9: "the review leg's operational form (who, cadence, the catalog's admission bar) is composed at the build era as the blueprint-lane's standing surface — priced alongside the signature question when the demand queue receives it." One sentence; the ruling text carries it.

### L7-HY-8 — The seeds' coverage arithmetic: four coverages key to five seeds, but the v1-stage cohort can exercise only a SUBSET — and the conformance-battery debt is only partially payable at v1

**Finding.** §10.0's roster is composed "at maturity," version-staged with the ladder — honest. But §10.1's debt (ii) claims the seeds ARE "the vocabulary's own conformance battery… the per-engine compatibility suite's first corpus," while the v1 cohort (dictionary+table only) can exercise at most seeds 3's class (one table + one view) — the flow-heavy seed 4, the cross-vocabulary web of seed 1, the record-event novelty of seed 2 are all v2+ material. The grammar's version-staging sentence ("each ladder step adds the seeds its new namespaces unlock") covers the roster's growth; it does NOT re-time the four debts — the conformance battery, the demand-hypothesis form, and the research corpus's first contents are all claimed as v1-ship debts (FV-14/g.1: "ORP-4's internal-only corpus at ship is the seeds"), but at v1 only a thin seed set exists. The cold-start coupling (§8.2 cost 2: "the seeds are the only demand evidence until users arrive") therefore starts THINNER than §10's composed four-debt story implies.

**Evidence.** §10.0 (the roster's five seeds each requiring flow/block/rule kinds); §1's ladder (v1 = dictionary+table); §10.1's debt (ii) as a ship-time claim; FV-14's "at ship is the seeds."

**Price.** The economy's and research corpus's cold-start at v1 rides dictionary+table seeds only — the automatic research's first corpus is thinner than the composition's own narration, and the demand-hypothesis machinery starts with one-two seeds, not five.

**Cure:** a rider on RP-14: "the four debts pay IN FULL at the ladder's maturity; the v1 cohort pays the battery's dictionary+table rows and the corpus's first entries — the staging is the ladder's own, and the debt schedule re-times with it." The grammar's §10.0 already implies this; the ruling text should make the v1-debt subset explicit so the build era doesn't expect a five-seed battery at v1.

### L7-HY-9 — The finalized manifest schema's `evidence` field allows "verified external sources" inside a blueprint citation without composing WHO verifies at import

**Finding.** §9.3's Instance 2: `evidence: [pointer]` covering "blueprint record-ids… | composition-history entries | verified external sources (ORP-4's explicit-act class)." The grounding check at import re-validates store-internal pointers and "narrates as unverifiable where they are not" — honest. But "verified external sources" inside a BLUEPRINT is a category the ruled ORP-4 form classes as an explicit user-granted act; a blueprint authored on instance A (where the external research was granted) traveling to instance B (where it was not) carries pointers whose verification provenance the importing platform cannot reproduce — the import-time narration covers this ("narrated as unverifiable"), so the seam IS named. The refinement: the manifest's citation form should carry the verification's own provenance (when/where verified) as an optional field, so the narration can be honest about staleness, not just absence.

**Evidence.** §9.3 Instance 2; ORP-4's ruled form (external research an explicit user-granted act); §9.3's grounding paragraph.

**Price.** Low (the narration covers the class); the cost is narration quality — "unverifiable" is coarser than "verified by the authoring instance on <date>, unverifiable here."

**Cure:** optional `verifiedAt`/`verifiedBy` fields on external pointers — additive, flippable, within the family's shape. The checkpoint may adopt or defer to the demand queue.

### L7-HY-10 — The eleven flow members vs the census's seven slots: the delta is accounted, but `do`'s arg-scheming is deferred to L11 with no floor — the flow grammar is incomplete without L11, and the grammar says so honestly; the checkpoint should carry the coupling as a route-order constraint

**Finding.** §5.0's count (one flow kind + five step classes + one payload class + four trigger classes) is definition-pinned and reconciles the census's seven slots fully (sequence=steps, branch, loop, wait, error=onError, subroutine=run-flow, trigger=core four; parallel=mode flag). The dispatch's question — "the grammar incomplete without L11 — named honestly?" — is answered: §5.0 item 2 names it ("the verb set rides the served contracts… the flow grammar fixes the STEP CLASS, the verb set rides the served contracts"). But the Wave order (arch §j: Wave 4 carries L11) means the flow namespace's v2 stage ships with a `do` leaf whose verb set is contract-dependent — and no ruled constraint says a flow-authoring conversation can only offer served verbs at that point. The reach law (axis-9 §1) implies it; the grammar's own §5.0 names the reach law; the checkpoint should carry it explicitly so the v2 ship does not precede L11's served contracts.

**Evidence.** §5.0 item 2; §5.2's connector-borne tail (same dependency); arch §j's wave order.

**Price.** If v2 ships before L11's contract spec exists, the do-leaf has an empty verb set — the flow namespace narrates nothing. The staging already implies L11-first for flow verbs; the ruling should state it.

**Cure:** a rider on RP-6/RP-10: "the flow namespace's v2 stage carries the do-leaf's verb set from L11's served contracts — the contract spec precedes or co-ships with v2." The route-order constraint is the checkpoint's to name.

### L7-HY-11 — The Q-sheet weighed — all fifteen entries, each SOUND / SOUND-WITH-REFINEMENT / NEEDS-REFINEMENT

| RP | Composed direction | Judgment | The evidence | Rider |
|---|---|---|---|---|
| RP-1 | Admit P narrowly | **SOUND** | Two precedents real (§A.8.3); ADMIT/NEVER-ADMIT verbatim; four costs named; the decline path leaves the grammar intact | — (finding 4 rides its costs) |
| RP-2 | Two-surface collapse | **SOUND** | Composes with HY-1 as-is; §4.3 prices the in-enum alternative exactly | Finding 6's ratification rider |
| RP-3 | Refuse-while-referenced at the data lane | **SOUND-WITH-REFINEMENT** | Direction sound; the duty un-routed (finding 4) | Route the seam at the ruling |
| RP-4 | Parameterize + bundle + the rider | **SOUND-WITH-REFINEMENT** | Principle maps to the census's own carrier evidence; the unbounded token's projection face under-priced (finding 1) | Finding 1's one-sentence rider |
| RP-5 | Implicit-default + explicit-override | **SOUND** | n8n's two-sided precedent; duties placed (§5.1's three) | — |
| RP-6 | Core four, tail connector-borne | **SOUND-WITH-REFINEMENT** | The split is precedented; the L11 dependency should be a route-order rider (finding 10) | Finding 10 |
| RP-7 | Direction A (declared empties + clear member) | **SOUND** | The compensating member exists only under A; B's loss priced at the write grain — the correct grain (FV-9's own surface) | — |
| RP-8 | Version-stamped, local-first, consent-gated | **SOUND** | ORP-4's exact form applied to telemetry; the revocability named | — |
| RP-9 | Manifest-shape ship-first, signature deferred | **SOUND-WITH-REFINEMENT** | The default is precedent-grade (HA's Marketplace); the review leg's operational shape unpriced (finding 7) | Finding 7's rider |
| RP-10 | The eleven-member core | **SOUND-WITH-REFINEMENT** | Count definition-pinned; the condition grammar's per-consumer legality unclassed (finding 3) | Finding 3's one-sentence rider |
| RP-11 | Registry first, aggregation closed, micro-grammar as arg FORM | **SOUND-WITH-REFINEMENT** | The boundary test is FV-5's verbatim; the locked set's replay-stability unstated (finding 2) | Finding 2's stability rider |
| RP-12 | Kind-typed slots + substitution-at-import | **SOUND** | HA's form native under the ruled mapping; the wrong-class fill caught at the check | — |
| RP-13 | The inversion, carried OPEN | **SOUND** | The bet named as the design's own; costs and buys both named; E-4 stands unrefuted and unconfirmed — the honest form | Finding 5's telemetry-trust rider |
| RP-14 | ~5 at the floor in the band | **SOUND-WITH-REFINEMENT** | The coverage function is composed judgment, honestly hedged (G-rikai-6); the v1-debt subset should be explicit (finding 8) | Finding 8's rider |
| RP-15 | Five node kinds + annotation enum, shared surface | **SOUND** | The enumeration is [H-togo], marked as such; the shared-surface carriage correct (never annexed); colors/mentions routed | — |

**No composed direction contradicts another's mechanics** — the cross-check (RP-1×RP-3×HY-6; RP-4×§2.10×AS-2; RP-5×RP-10×AS-7; RP-7×HY-6; RP-12×HY-11×HY-12; RP-13×RP-8×ORP-4) found the mechanics mutually consistent. The closest tension — RP-5's implicit default vs the card's disclosure duty — is priced at §5.1 by the composition itself.

---

## THE HEDGES AUDIT (surface (l))

- **[H-togo] statements beyond the inputs' evidence:** §2.8's node set (enumerated beyond G-rikai-7's staged mechanism — correctly marked, now the checkpoint's RP-15), §4.1's layout kinds, §5.0's eleven (definition-pinned per E-9 — the lawful form), §10.0's roster, §1's ladder. All marked; all hedged at §12.2 ("the narrow-core memberships are judgments"). No unmarked [H-togo] found.
- **Derived arithmetic presented as measured?** No — §2.0's "derived (not measured — the mechanisms' hedge)" and §12.1 carry it; the ~2.8% figure rides the census's [V] Frappe datum and is hedged.
- **Inherited tiers upgraded anywhere?** Checked: the census's [V hedge] on Frappe's VARCHAR(140) is carried as "[V hedge]" at §2.2; Craft's Matrix [C] stays [C] at §2.8; HA's record-event precedent [C] stays [C] at §5.0 item 9; the ERP-family rarity hedge carries at RP-1. **No upgrades found.**

## THE MECHANICAL BATTERY (surface (b)–(j), the spot checks not already covered above)

- **The fourteen members' coherence:** the null-free law is held (the "unbounded" token is a closed value-space member, not a null — finding 1 refines the projection face only); Money's carrier (pair-as-enum) is priced against all four alternatives (§2.3); the computed registry's arg depth rides §2.10's rider; the declined classes' routes — JSON, code, formula, password, system-computed, visualization — ALL carry demand-queue routes (§2.9): **the queue does receive them**. The rich-text enumeration is carried as shared, never annexed (§2.8's own [H-togo] marks it). SOUND.
- **The reference grammar's ADMIT/NEVER-ADMIT set vs the six roles:** all six roles run under S; P serves role 1 only (the dictionary field class) — coherent; the uniform never-list (runtime-resolved, cross-store) covers all six. SOUND.
- **The layout's two surfaces vs HY-1:** every layout edit falls under a covered scope — page edits are block-kind scopes (per-generation), form edits are rules-touching scopes (the block carried). The one escape — the third-scope-class in-enum form — is declined at §4.3. SOUND.
- **The exchange unit's closure:** every required field in the three finalized instances has a producer (the manifest's fields authored at export; the fill record at the importing accept; the demand record at the reject/refusal seams); the fill-record placement's provenance story is coherent (the proposal's own accept-time provenance — one seam one place) and priced as flippable (§12.3). The grounding check's two seams (import + serve-time) are named (§9.3; g.3). SOUND.
- **HY-12's three cases:** the pin never wobbles (one transaction; the migration rides inside the proposal — f.3's coherence note carried). SOUND.
- **The consent gate vs ORP-4's exact form:** "internal-economy-only at first; external research an explicit user-granted act (per-session or standing), never ambient" — §7.2 applies it to telemetry verbatim, correctly extending (not reopening) the ruled surface. SOUND.

---

## THE VERDICT

**ADVANCE** — zero-refuting. The grammar composes the ruled ground with no deviation found at any of the six load-bearing clauses, the eleven carried rulings, or the two datums; its fifteen ruling points are internally consistent, both-directions priced, and honestly hedged; the finalized schema family closes the spec's gap 12 coherently. The eleven findings above are refinements — riders and ruling-text sentences, none a re-composition, none blocking. The checkpoint can rule on Q-FUSED-VOCABULARY from this surface with the findings as amendment material, in the L5 precedent's form: adopt the composed directions, carry the riders named here (findings 1–4 and 8–10 the load-bearing set), and the route hands its carried seams (G-rikai-1, RP-3's machinery, the replay-stability design, the L11-before-v2 order constraint) to their named successor waves explicitly.

**The instrument record, restated:** no friction filed this pass (find-before-create honored — no surface gap touched; the structured-read, path-info, and fat-signal laws all composed cleanly over this session's surface).

---

*End of the assess artifact. Seat: hyoka (評価), packet `assess/fused-vocabulary-grammar`, 2026-12-06. The coordinator persists at docs-out/composable-frameworks-design/l7-fused-vocabulary/assess-fused-vocabulary-grammar.md and files the report. The checkpoint rules next.*
