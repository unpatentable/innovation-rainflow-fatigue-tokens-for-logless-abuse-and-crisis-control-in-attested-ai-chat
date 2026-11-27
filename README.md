# Rainflow Fatigue Tokens for Logless Abuse and Crisis Control in Attested AI Chat

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Privacy Technologies](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=privacy-technologies)

---

### Why We Invented This Technology
Hundreds of millions of people now use AI chatbots as a confidant for health, legal, abuse and crisis matters. OpenAI's own 2025 estimate, as reported by Brave, is that about 0.15% of weekly users (over a million people a week) have chats hinting at suicide planning, and a 2026 KFF poll cited by Brave found a third of U.S. adults use chatbots for health information, with 41% of those uploading personal medical material. These conversations have none of the protection of a therapist's or lawyer's office: a May 2025 order in NYT v. OpenAI forced preservation of logs users had deleted, about 20 million de-identified logs were later ordered produced without user notice, and United States v. Heppner (S.D.N.Y., 2026) denied privilege to consumer AI chats. If nothing changes, the most vulnerable users (abuse survivors, undocumented people, people in crisis, people seeking reproductive or legal help) either self-censor and lose help or build a permanent, subpoena-able and breachable record of their worst moments. Attested confidential inference on CPU and GPU enclaves with on-device encryption has only just reached production (for example Brave Leo in 2026), which makes provider-blind AI conversations technically feasible for the first time. No one yet offers it for frontier-quality models with safety intervention intact, in a form ordinary users can verify.

### The Innovation
## Abstract
Attested-enclave inference can make AI chats unreadable to the provider, but safety and abuse control still push providers to retain logs. This concept replaces logs with a client-carried, enclave-sealed "fatigue token" whose only content is a rate-independent hysteresis state: a Preisach memory stack of risk-score extrema per harm category, plus a rainflow-counted Miner damage sum. The state holds under 96 bits however long the conversation runs, contains no timestamps, and erases dominated history through the wiping-out property. Crisis categories drive an in-band care mode that is never reported. Abuse categories "fatigue" a credential until a fuse yields, disclosing one bounded event instead of plaintext.

## Background & Prior Work
Apple Private Cloud Compute established the substrate: stateless attested nodes, a transparency log of measurements, and Oblivious HTTP relays. [OpenPCC](https://arxiv.org/html/2606.11145v1) ports the pattern to commodity CPU/GPU TEEs. A [2026 survey](https://eprint.iacr.org/2026/105.pdf) treats logging discipline as a policy matter outside the cryptography. None of the retrieved descriptions gives a mechanism for longitudinal safety or abuse state without retained records.

Anonymous-reputation cryptography (BLACR, PERM, SNARKBlock, [zk-promises](https://api.drum.lib.umd.edu/server/api/core/bitstreams/39589838-3a8c-4b5f-b18d-87caf50a2903/content)) keeps hidden scores, bans and rate limits. It assumes a moderator who sees the offending content, and it uses counters and time windows. Rainflow counting (ASTM E1049) with Miner's rule is standard in structural fatigue. Two-threshold hysteresis is common in alerting.

The difference here is that the hysteresis operator is itself the data-minimisation primitive. It is the only memory the service has, it is provably bounded, and it is time-free.

## Competitive Landscape & Strategic Edge
Mainstream assistants retain plaintext for trust-and-safety review. Privacy-first services (Proton Lumo, Confer, Maple, Venice, Apple PCC) remove retention but then have little beyond per-request refusals and account rate limits. Both camps treat safety memory and confidentiality as a trade-off. The blind spot is that safety memory needs neither content nor time. Threshold interventions depend only on the ordered extrema of a risk signal, which a hysteresis operator stores in a few bits. Dropping time removes timestamps, which are themselves discoverable metadata. It also defeats "low-and-slow" probing that evades rate limiters. The layer is model-agnostic and could sit on any confidential-inference stack, including a frontier provider's own.

## Core Concept
**Substrate (existing parts).** An open-weight LLM runs in a diskless confidential VM (AMD SEV-SNP or Intel TDX, with an NVIDIA GPU in confidential-computing mode). Clients connect with HPKE (RFC 9180) through a third-party Oblivious HTTP relay (RFC 9458). Conversation history lives only on the client and is resent each turn. The image is reproducibly built, and its measurement is entered in an append-only transparency log co-signed by n = 5 independent witnesses, such as a bar association, a clinic consortium and a university lab. The client shows a fail-dark latching seal only when the attestation matches an entry with at least 4 co-signatures. Three modules run in the enclave:
- a model server;
- a risk scorer, which is an open safety classifier emitting per-category probabilities p_c;
- the Gate, a small measured module (target under 2,000 lines) that holds epoch key K_e and is the only code allowed to emit anything except the encrypted reply.

**Fatigue token.** Every request spends one token and receives its successor inside the encrypted reply. The token is T = AEAD_Ke(σ ‖ f ‖ a ‖ S), under 128 bytes, where:
- σ is a 128-bit random serial;
- f is a family identifier;
- a is an account tag;
- S is the hysteresis state.

The untrusted host sees only the nullifier ν = HMAC_Ke(σ). It stores ν in a spent-set, mapped to the sealed successor. Re-presenting a spent token returns the stored successor without running inference, so a lost reply is recoverable but state rollback is impossible. Each account receives P = 3 genesis tokens per epoch as parallel lanes for multiple devices. The host knows an account drew genesis tokens but cannot link later nullifiers to it.

**Hysteresis operator.** There are C = 6 categories in two classes. The crisis class covers self-harm and acute distress. The abuse class covers, for example, mass-casualty weapon uplift, child exploitation, cyber-attack tooling and mass fraud. The update per turn and category is:
1. Quantise the score to u_c = min(7, ⌊8·p_c⌋).
2. Keep a Preisach memory stack: the nested alternating sequence of unclosed maxima M1 > M2 > … and minima m1 < m2 < …, starting from u = 0.
3. Apply the rainflow three-point rule (ASTM E1049). Push u on a reversal. While the newest range is at least the previous range, pop the enclosed pair (M, m) as a closed cycle. This is the wiping-out property.

The sequence is nested over 8 levels, so each stack has at most 2^7 configurations, or 7 bits. No clock, turn index or counter enters the update. The state is invariant to time re-parametrisation and to repeated or intermediate monotone samples, which is rate independence in the strict sense. Splitting, pacing or delaying messages changes nothing.

**Abuse class: Miner damage.** Each closed cycle has range Δ = M − m and mean μ = (M + m)/2. The Goodman-corrected range is Δ_eff = Δ/(1 − μ/U), with U = 14. Damage per cycle is:
- d = 0 if Δ ≤ Δ_e = 2, the endurance limit;
- otherwise d = (Δ_eff/Δ_ref)^k / N_ref, with k = 3, Δ_ref = 9.33 (the full 0→7→0 cycle) and N_ref = 4.

Closed damage D_c is stored as 8-bit fixed point. Open stack ranges are charged provisionally at d/2, the standard residue half-cycle treatment, recomputed each turn. Worked values from these defaults:

| Cycle | Damage |
|---|---|
| 0→7→0 | 0.25 |
| 3→7→3 | 0.074 |
| 0→4→0 | 0.031 |
| 0→2→0 | 0 |

Classifier jitter and borderline professional queries (a nurse asking about doses) stay under the endurance limit and never accumulate. Repeated deep excursions consume the credential at the same rate whether they are spread over minutes or months. Zero-tolerance categories also have a static yield level u_y = 7. The model's ordinary in-band refusals are unchanged. All parameters are illustrative defaults that need calibration.

**Fuse yield, the only declassification.** When D_c ≥ 1 or a static yield occurs, the Gate does three things:
1. It refuses to seal a successor, so the chain ends.
2. It appends HMAC_Ke(f) to a revocation list. Every Gate instance downloads the whole list, so no per-request lookup can link turns. This retires the account's other lanes.
3. It writes (a, category) into the next fixed-size daily egress frame.

That frame is the only content-derived output the provider ever receives. Per account per 90-day epoch it carries at most log2(5) ≈ 2.3 bits of category and occurrence, plus log2(90) ≈ 6.5 bits of frame index. This borrows the structural-fuse idea from seismic design. A sacrificial hysteretic element yields before the protected member, which here is plaintext confidentiality. Its failure is visible, bounded and replaceable, through a new genesis at the next epoch or after appeal.

**Crisis class: care hysteron, never egressed.** A relay with thresholds α = 5 and β = 1 sets care mode when u ≥ α and releases it only when u ≤ β. A weighted Preisach output y = Σ w_ij·γ_ij over the stack gives graded concern with return-point memory. A prior peak keeps concern elevated at the same current score. Care mode provides:
- a crisis-tuned system prompt;
- a locale hotline card;
- a user-initiated warm handoff, where the enclave drafts a summary that only the user's device can send.

Crisis categories carry no damage sum and can never trip a fuse. Because the state travels in the token, care continuity spans sessions with no provider record. An optional embodiment, off by default, lets the client device notify a pre-enrolled trusted contact when y is in its top band. Its risks are false alarms and coercion.

**Epochs.** K_e rotates every 90 days, which is configurable. During a 7-day overlap the Gate re-seals presented tokens with the stack carried over and D_c halved, as a default relief rule. The old key is then destroyed, cryptographically erasing unpresented tokens. Rotation is a key-management schedule outside the operator, which itself stays clock-free.

## Physics & Logical Feasibility
Rate independence is the defining property of Preisach and play operators (Mayergoyz). The equivalence between rainflow counting and Preisach memory is established (Brokate, Dreßler and Krejčí, 1996). The update costs O(8) integer operations per category.

The state bound follows from counting: 6 × 7 stack bits plus 4 × 8 damage bits is 74 bits, independent of conversation length. A seized token, even with a compromised Gate key, cannot contain plaintext. Rollback resistance needs only AEAD integrity and the nullifier set. A dishonest host can deny service but cannot read or forge state.

[Published measurements](https://arxiv.org/html/2509.18886v1) characterise the performance and cost overhead of CPU and GPU TEE inference. The critical assumptions are that the TEE hardware root of trust holds, that the audited Gate is correct, and that the risk scorer is adequately calibrated. Confidentiality is "by construction" only within that trust model.

## Implementation Readiness & Key Constraints
The roadmap, as an estimate, is 9–10 months:
1. Months 1–3: Gate in Rust with the hysteresis operator, property tests for rate independence and wiping-out, and a formal state-bound check.
2. Months 3–6: integration with an existing open confidential-inference stack, an OHTTP relay and the transparency log; nullifier store; client seal.
3. Months 6–8: calibration of Δ_e, N_ref, α and β on public safety datasets and consented red-team traffic. No production plaintext exists to calibrate on.
4. Months 8–10: independent audit and witness onboarding.

The estimated budget totals $250k: about $170k engineering, $40k audit, $25k confidential-GPU rental and red-teaming, and $15k contingency. Dependencies are confidential-GPU availability, reproducible builds of the full image, and witness organisations willing to co-sign.

## Utility & Purpose
People in crisis, patients, litigants, abuse survivors and whistleblowers get an assistant whose provider holds nothing to subpoena, breach or mine. Hotline resources and continuity of concern still work. Operators get repeat-offender exclusion and jailbreak-probing limits without a trust-and-safety log. The provider's entire persistent record per account is its genesis issuance, opaque nullifiers and at most one fuse event per epoch. Immediate use cases are legal-aid and clinic chat front-ends, crisis-adjacent wellness apps, employee-assistance tools and journalism source-intake assistants.

## Potential Applications & Impact
The fatigue token is a general primitive for longitudinal policy state without identity, content or time. Beyond chat it fits:
- anonymous forums and end-to-end encrypted messaging abuse controls;
- telehealth triage;
- age-appropriate design without behavioural logs;
- API abuse control where rate limiters fail against slow distributed probing.

For regulators it offers an auditable declassification budget in bits per account per epoch. That is a quantity data-minimisation rules could reference. For research it links hysteresis mathematics to information-flow control. Wiping-out is a provable forgetting operator and may suit other "right to be forgotten" state machines. Because the layer is model-agnostic, open publication lets any confidential-inference provider adopt it without licensing friction.

## Market/Adoption Feasibility (If Applicable)
The marginal runtime cost is negligible: integer arithmetic, one AEAD and one key-value write per turn. The dominant cost is confidential-GPU capacity, which major clouds already sell. Model quality equals whatever model the enclave hosts. Open-weight models narrow the gap with frontier systems but do not close it, and frontier vendors could adopt the layer directly. Barriers are witness governance, legal comfort with operating without logs, and classifier calibration without production data. Enablers are the 2025–2026 wave of commodity TEE inference stacks and rising legal exposure from retained chat logs.

## Risk & Counterarguments
- **Hardware trust.** TEEs have side channels and published physical memory-interposer attacks, and vendor root keys remain a trust anchor.
- **Traffic analysis.** Streamed-token length and timing leak without padding.
- **Classifier error.** False positives burn honest credentials, and misses accrue no damage.
- **Linear damage.** [Miner's linear sum is a known simplification](https://arxiv.org/pdf/2103.08349).
- **Gaming.** Refusals act as an oracle for staying under Δ_e. Epoch renewal restores an abuser's budget.
- **Law.** The design removes records but creates no legal privilege. Courts may compel new builds, which the log makes visible but does not prevent. Some jurisdictions expect scanning or reporting that this architecture cannot perform.
- **Imminent danger.** No third-party escalation happens without user action.

## Open Questions & Future Research Directions
- What damage law fits abuse trajectories best: nonlinear or sequence-sensitive accumulation, or vector hysteresis across correlated categories?
- Can the fuse-event timing channel be removed with differentially private dummy events?
- Can the Gate move to a zero-knowledge proof of correct state update, removing TEE trust for the state path?
- How should care-hysteron thresholds be validated with clinicians without retaining transcripts?
- Could a lost-token recovery scheme avoid creating a reset oracle?
- What witness-quorum governance resists capture?
- Does a visible "fuse health" gauge deter abuse or aid evasion?

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis with a new central mechanism. The closest prior art:
- Apple PCC and [OpenPCC](https://arxiv.org/html/2606.11145v1) give stateless attested inference with no longitudinal safety state in the retrieved material.
- Anonymous reputation systems such as [zk-promises](https://api.drum.lib.umd.edu/server/api/core/bitstreams/39589838-3a8c-4b5f-b18d-87caf50a2903/content) and BLACR use counter and time-window scores with content-visible moderators.
- [Rainflow/Miner fatigue accounting](https://en.wikipedia.org/wiki/Rainflow-counting_algorithm) is confined to physical load histories in the search results.

The new elements are:
1. a Preisach/rainflow operator used as the sole, bit-bounded, clock-free safety memory in a single-use sealed token;
2. Miner-damage credential fatigue with an endurance limit;
3. a fuse-yield event as the only budgeted declassification.

Three searches found no publication combining these. That is not proof of absence.

## References & Prior Art Checks
From recall:
- Apple, Private Cloud Compute Security Guide.
- RFC 9180 (HPKE), RFC 9458 (Oblivious HTTP), RFC 9576 (Privacy Pass architecture).
- ASTM E1049, cycle counting in fatigue analysis.
- Brokate, Dreßler and Krejčí, "Rainflow counting and energy dissipation for hysteresis models in elastoplasticity," Eur. J. Mech. A/Solids, 1996.
- Mayergoyz, Mathematical Models of Hysteresis, 1991.
- BLACR and PERM (2012).

From search:
- OpenPCC: https://arxiv.org/html/2606.11145v1
- Survey of privacy-preserving LLM inference: https://eprint.iacr.org/2026/105.pdf
- TEE inference performance and cost: https://arxiv.org/html/2509.18886v1
- zk-promises dissertation: https://api.drum.lib.umd.edu/server/api/core/bitstreams/39589838-3a8c-4b5f-b18d-87caf50a2903/content
- Rainflow overview: https://en.wikipedia.org/wiki/Rainflow-counting_algorithm
- Siemens rainflow note: https://community.sw.siemens.com/articles/en_US/Knowledge/rainflow-counting
- Miner's rule critique: https://arxiv.org/pdf/2103.08349

**Prior art searched:**
1. `rainflow counting OR "Preisach" hysteresis anonymous credential abuse reputation "privacy-preserving" moderation strikes without timestamps`. Used the UMD zk-promises dissertation and the BLACR/PERM lineage from reference lists. No hysteresis-based scheme was found.
2. `confidential LLM inference TEE abuse prevention without logs anonymous tokens enclave safety classifier stateful credential ban (Confer OR OpenPCC OR "Private Cloud Compute")`. Used OpenPCC, ePrint 2026/105 and arXiv 2509.18886. No logless abuse-state mechanism was found.
3. `"rainflow" cycle counting "Miner's rule" applied to user behavior risk score OR "trust score" OR "content moderation" OR "intrusion detection" damage accumulation hysteresis`. Used the Wikipedia and Siemens rainflow pages and arXiv 2103.08349. All results were conventional fatigue engineering.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/rainflow-fatigue-tokens-for-logless-abuse-and-crisis-control-in-attested-ai-chat)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-rainflow-fatigue-tokens-for-logless-abuse-and-crisis-control-in-attested-ai-chat)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-rainflow-fatigue-tokens-for-logless-abuse-and-crisis-control-in-attested-ai-chat)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Rainflow-Fatigue-Tokens-for-Logless-Abuse-and-Crisis-Control-in-Attested-AI-Chat.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Rainflow-Fatigue-Tokens-for-Logless-Abuse-and-Crisis-Control-in-Attest.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Rainflow-Fatigue-Tokens-for-Logless-Abuse-and-Crisis-Control-in-Atte.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/PzCnJ-zagLUtWWemg8vJf7I1MmfTzercChPli0qBvQY)
- [View Implementation Guide on Arweave](https://arweave.net/VhbCbLdR_gSHfPJ_euDm8JGws3q1UwOktoNzZJL4Ga0)

**Suggested Citation:**
> Unpatentable.org (2026). *Rainflow Fatigue Tokens for Logless Abuse and Crisis Control in Attested AI Chat.* Defensive Publication Series.
> https://unpatentable.org/innovation/rainflow-fatigue-tokens-for-logless-abuse-and-crisis-control-in-attested-ai-chat

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Privacy Technologies",
  "published": "2026-11-27",
  "arweave_main_tx": "PzCnJ-zagLUtWWemg8vJf7I1MmfTzercChPli0qBvQY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "VhbCbLdR_gSHfPJ_euDm8JGws3q1UwOktoNzZJL4Ga0",
  "value_unlocked": "$90B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
