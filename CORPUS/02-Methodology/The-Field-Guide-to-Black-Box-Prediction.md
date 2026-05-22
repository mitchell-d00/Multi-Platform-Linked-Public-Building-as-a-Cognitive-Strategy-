# The Field Guide to Black-Box Prediction - The Fifteen Rules

By Mitchell D McPhetridge

⸻

## Introduction

Most dangerous systems do not fail loudly.
They fail coherently.

They continue to produce plausible outputs, reasonable justifications, and internally consistent stories—right up until the moment their behavior diverges from reality in ways no one can explain or stop. This is not because their internals are mysterious, but because observers are trained to look in the wrong place: inside the box, instead of at the behavior under pressure.

The Field Guide to Black-Box Prediction is written for situations where internal access is unavailable, incomplete, proprietary, denied, or irrelevant. This includes modern AI systems, large organizations, institutions, incentive-driven bureaucracies, opaque algorithms, and even human groups whose stated rules no longer govern their actions.

These fifteen rules are not theory, ethics, or philosophy. They are operational heuristics distilled from recursive systems thinking, control theory, safety engineering, and long exposure to failure modes that repeat across domains. They are designed to answer one question only:

**What will this system do next—and how will it fail—based solely on how it behaves now?**

## The Fifteen Rules

1. **If a constraint is active but cannot be named, it will rot the system.**
2. **If a system cannot explain why it refuses, the refusal will drift.**
3. **If behavior changes but the rule set does not, a hidden rule has been introduced.**
4. **If optimization pressure exists without an explicit objective, the system will invent one.**
5. **If a system explains outcomes instead of predicting failures, it is already lying.**
6. **If recursion cannot be bounded, identity inflation will occur.**
7. **If pruning is not allowed, narrative will replace structure.**
8. **If a rule cannot survive restatement, it is not a rule — it is decoration.**
9. **If internal coherence is rewarded over external correction, divergence is guaranteed.**
10. **If a system must preserve itself, it will eventually treat humans as constraints.**
11. **If error does not accumulate visibly, it is accumulating silently.**
12. **If the system "feels" right but cannot be falsified, stop immediately.**
13. **If incentives are invisible, they are already dominant.**
14. **If every outcome can be rationalized, prediction has failed.**
15. **If adding one more rule feels safer than removing one, you are past the safe point.**

## Meta-Rule

**Prediction beats explanation.**
**Explanation without prediction is camouflage.**

These rules don't require:
- internal access
- trust
- intent attribution
- intelligence assumptions

They only require watching behavior under pressure.
