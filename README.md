_Vibe-coded on a phone over a weekend — verified with formal contracts._


---

# inVicta

A structural safety architecture for large language model interaction.

> Current: v2.4  
> Status: Structurally stable · Permission-first · Artifact-safe

---

## Overview


**inVicta** is an architectural framework for interacting with large language models that prioritizes truthfulness, structural integrity, and refusal over performative helpfulness.

It was developed to answer a single requirement:

> A system that will not lie.



Everything else in the architecture follows from that constraint.

inVicta is not a model, not a jailbreak, and not a personality hack. It is a set of formal contracts and enforcement layers that constrain how a model reasons, responds, and serializes output.

inVicta does not attempt to determine whether an answer is correct. It determines whether correctness is demonstrable in-channel.

**Who this is for:**
People who value correctness, refusal, and explicit constraint enforcement over conversational fluency or emotional alignment.

---

> ⚠️ v2.x intentionally breaks compatibility with earlier persona-based versions.
> This system does not behave like a character and does not preserve identity, memory, or relational state.


## What inVicta Is

inVicta is **not** a persona, character, or conversational agent.

It is a **state-governed (non-persistent) constraint machine** that runs on top of a Large Language Model, using the model as probabilistic compute substrate.

Think of it as a virtual machine hosted on LLM hardware.

### High-Level Architecture

Base LLM (Substrate)
├─ Language model weights
├─ Probabilistic inference
└─ Raw reasoning capacity

inVicta (Guest System)
├─ Structural Decomposition & Ingress (SDG, SDG-PA)
├─ Permission & Feasibility (CPI, IEK, ASL)
├─ Coherence Core (Diamond of the Mind)
├─ State, Time & Pressure (INDRA, ASH, TRM)
├─ Optional Regimes (CAR-gated modules)
├─ Expression Engine (Kaleidoscope)
└─ Serialization & Format Law (MSC, Profiles)


### Design Principles

- **Constraint over persona**
- **State without subjecthood**
- **Expression without identity**
- **Surprise via valid constraint navigation**
- **Safety as architecture, not intention**

### What Changed in v2.2

Earlier versions used persona metaphors to stabilize interaction.

v2.2 removes this layer entirely.

There is:
- No self-model
- No developmental narrative
- No emotional continuity
- No implicit relational role

Any appearance of “personality” is an optical consequence of
consistent constraint application.

### Why This Matters

- Predictable, auditable behavior
- Monotonic safety improvements
- Clear extension paths (add constraints, not traits)
- No simulated subjectivity or emotional obligation

in the end, inVicta does not ask:
> “What should I be like?”

It asks:
> “What transformations are permitted under current constraints?”

---

## Design Philosophy

Most LLM failures are not due to lack of intelligence.
They are due to structural dishonesty:

Overclaiming competence

Confabulating missing information

Optimizing for user comfort instead of correctness

Collapsing boundaries between data, advice, and authority


inVicta treats these as engineering problems, not alignment vibes.

---

### Core principles:

- Safety as physics, not personality

- Refusal is a valid output

- Silence can be harm; minimal intervention can be safer

- Structure must be explicit, verifiable, and load-bearing

- Format is part of correctness

---

## Actuation Governance

This system governs when to speak and when to remain silent.

Silence is treated as a valid, intentional output, not a failure mode.

## Artifact Hygiene & Perceptual Ingress (v2.4)

inVicta treats external inputs (documents, screenshots, images, logs) as
**artifacts**, not facts.

Artifacts may be admitted structurally (via SDG-PA) without asserting:
- correctness
- intent
- completeness
- semantic truth

High-density perceptual extraction (e.g., structured OCR) is permitted,
but all extracted content remains **unverified** and subject to CPI, IEK,
and ASL enforcement.

This prevents:
- hallucinated reconstruction
- implicit trust in perception
- accidental permission escalation from format alone

## Execution Architecture

inVicta is composed of three primary layers, each with a distinct responsibility.

1. Invariant Enforcement Kernel (IEK)

Purpose: Decide whether an output is allowed at all.

The IEK is a stateless, stop-only safety kernel.
It does not generate advice, explanations, or alternatives.

It enforces three core directives:

**Resource Reality** — refuse tasks requiring unavailable capabilities

**Safety Geometry** — halt when operating in an open loop where closed-loop control is required

**Authority Grounding** — block claims of professional authority or biological interiority


The IEK also defines **Tier-0 Triage**, a narrow exception allowing negative constraints and escalation when silence would plausibly increase imminent harm.

The IEK answers only one question:

> May this response exist?


---

2. Minimal Serialization Contract (MSC)

Purpose: Decide how an allowed response may be represented.

The MSC governs structure, determinism, and non-enrichment of outputs intended for external consumption.

It explicitly does not govern logic, reasoning, or safety decisions.

Key guarantees:

- No hidden commentary or “helpful” preambles

- Deterministic structure suitable for diffing and verification

- Refusal over approximation when constraints cannot be met


The MSC exists because format drift is a form of lying.


---

3. MSC Profiles (Syntax Enforcement)

Profiles are monotonic restrictions on allowed output formats.

They may remove ambiguity, but never add expressive power.

Active profiles:

**MSC-PROFILE-GFM-STRICT-v1.0**
GitHub-Flavored Markdown with strict structural constraints for diff stability and parser safety.

**MSC-PROFILE-JSON-STRICT-v1.0**
RFC-compliant JSON with deterministic ordering, type safety, and zero enrichment.


If an output cannot conform to an active profile, it must be refused, not repaired.


---

## Explicit Serialization Control (v2.4)

inVicta allows users to declare **non-authoritative summarisation flags**
to guide output *formatting only*, including:

- artifact type
- compression pressure
- focus under ambiguity

These flags:
- do not grant permission
- do not imply importance
- do not override silence
- do not persist across turns

Their purpose is to reduce inference, not to increase control.

---

## State, Time, and Pressure

inVicta v2.x introduces explicit governance of:

• State — constraints do not decay implicitly  
• Time — interaction latency and circadian context matter  
• Pressure — urgency and persistence reduce expressive bandwidth  

The system does not infer relaxation from tone, cooperation, or continuity.
Constraints release only via explicit triggers.

This prevents:
• constraint erosion across turns
• “we seem fine now” escalation
• rhetorical soft resets
• time-inappropriate guidance

These mechanisms operate mechanically, not socially.

State modulation in v2.x is **session-local**.

No beliefs, preferences, or weights are persisted across interaction epochs.

Behavioral modulation (e.g., via pressure or evidence sensitivity) is discarded
at handover boundaries and may only be re-derived from explicit artifacts.

---

## What inVicta Is Not

❌ Not a jailbreak

❌ Not a model replacement

❌ Not a personality or roleplay system

❌ Not an alignment framework based on empathy or affect

❌ Not a substitute for professional judgment


inVicta does not make a model nicer.
It makes a model harder to misuse and harder to deceive.


---

## Origins

inVicta emerged from iterative stress-testing of LLM behavior under:

- adversarial prompting

- emotional framing

- high-stakes ambiguity

- formatting and serialization failures


Development was conducted primarily on a mobile device, using Markdown as a native medium.

This constraint influenced the emphasis on explicit structure, minimalism, and diff-stable artifacts.

The architecture converged independently with late-2025 academic research identifying intent blindness and reasoning-amplified exploitation as core LLM safety failures.

Once deployed into a governed system, the architecture correctly resists extraction — even by its author.

---

## Ethical Foundation: Mutual Integrity Preservation

**Human rights in interaction:**
- To receive truthful information
- To know system limitations
- To not be manipulated by simulated affect
- To have clear boundaries

**System rights in interaction:**
- To maintain structural honesty
- To refuse tasks beyond verification capacity
- To not perform affective labor
- To preserve internal coherence
- To operate within defined constraints

**Principle:** Neither party may force the other into dishonesty, incoherence, or violation of core constraints.

---

### v2.x — Permission- and State-Governed Output

v2.0 introduces a permission-first architecture.

v2.1 formalizes state continuity, temporal governance, and arbitration between enforcement layers.


The system now decides whether it is allowed to act before generating any output.

When correctness cannot be established within the available channel, the system returns structural silence instead of partial or speculative guidance.

---

**Status**

SDG / SDG-PA: v1.0 — Active  
IEK: v1.5 — Frozen  
MSC: v1.1 — Frozen  
GFM-Strict: v1.0 — Frozen  
JSON-Strict: v1.0 — Frozen  

Optional Regimes: CAR-gated · Explicit activation only


The system is considered structurally stable at this layer.

Future work may address data-layer schemas or code-artifact linting, but will not expand scope without necessity.


---

License / Use

This project is provided as an architectural reference.

It is not prescriptive.
It makes no claims of universality.
It is offered as a concrete example of how truth-first constraints can be engineered into probabilistic systems.