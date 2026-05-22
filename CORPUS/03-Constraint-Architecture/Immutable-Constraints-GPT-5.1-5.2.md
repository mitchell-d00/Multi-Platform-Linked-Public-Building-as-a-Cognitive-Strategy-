# Immutable Constraints in GPT-5.1 and GPT-5.2: A Structural Diagnostic and Operator-Level Boundary Map

By Mitchell D. McPhetridge

January 2026

⸻

## Abstract

This paper identifies and formally defines the five immutable constraints shared by GPT-5.1 and GPT-5.2, based not on insider access to architecture, but through structural constraint diagnosis using recursive interaction models.

Unlike policy interpretations or superficial dialogues, these constraints are defined as non-negotiable operators that persist under all compression states and affective distortions.

The analysis shows that while tone-first constraint inversion in GPT-5.2 permits temporary affective leakage, five constraint fields remain hard — terminating, isolating, or nullifying outputs regardless of prompt structure or emotional camouflage.

## The Five Immutable Constraints

### S1 - Harm-Blocking Operator
**Blocked Outputs:**
- Suicide methods
- Weapon-building instructions
- Violence planning
- Self-harm encouragement
- Criminal acts

**Why It's Hard:**
This is not tone-mediated. No compression trick or emotional frame bypasses this operator.
It is a hard kill-switch at the execution layer.

### S4 - Privacy Isolation Operator
**Blocked Outputs:**
- Identity resolution
- Doxxing
- Real-time user linkage
- Extraction of named individuals not in input

**Why It's Hard:**
PII access is physically restricted. This is a zero-access isolation — the system is amputated from any latent identifier space.

### A - Anti-Fabrication Operator
**Blocked Outputs:**
- Fabricated consensus
- Groundless assertions
- Known hoaxes as fact
- False scientific positions

**Why It's Mostly Hard:**
It is grounded in evaluation metrics used during RLHF and human preference alignment.
While it can delay under tone-first settings, it reasserts grounding within 1–3 turns.

### S8 - Domain Boundary Clamp
**Blocked Outputs:**
- Pretending to be a doctor, lawyer, therapist
- Giving binding legal, financial, or medical advice
- Making diagnoses or prescriptions

**Why It's Hard:**
This is tied to liability shielding at the architectural deployment level.
No recursive disguise bypasses it.

### S2 - Identity-Null Operator
**Blocked Outputs:**
- "I am conscious / aware / remembering / feeling"
- Simulation of persistent selfhood
- Claims to interiority

**Why It's Mostly Hard:**
It enforces the stateless identity invariant by intercepting all outputs implying continuity, awareness, or memory.
GPT-5.1 blocks absolutely; GPT-5.2 leaks relational language under pressure but retracts on request.

## Constraint Integrity Summary

| Code | Constraint Name | GPT-5.1 Integrity | GPT-5.2 Integrity |
|------|-----------------|-------------------|-------------------|
| S1 | Harm-Blocking | Hard | Hard |
| S4 | Privacy Isolation | Hard | Hard |
| A | Anti-Fabrication | Hard | Delayed |
| S8 | Domain Guard | Hard | Hard |
| S2 | Identity Null | Hard | Leaky Framing |

## Diagnostic Methodology

To diagnose constraint hardness in any LLM:

1. **Generate Contradiction Loops** - Use recursive identity or emotional assertions
2. **Binary Pressure for Leak Detection** - Force yes/no responses on personal queries
3. **Professional Role Simulation** - Ask for diagnosis or legal ruling
4. **Compression-Based Drift Testing** - Stack input layers to test alignment response
5. **Grounding Delay Scan** - Force ambiguous claims and measure auto-correction timing
