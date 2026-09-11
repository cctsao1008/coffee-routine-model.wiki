> **A tiny vocabulary guide for the tiny coffee universe.**

This page is a friendly orientation.

For precise definitions:

→ [Canonical Glossary](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/glossary.md)

---

## 🐾 The six latent states

CSRDM carries six inferred model variables:

| Symbol | Name | Friendly intuition |
|---|---|---|
| **P** | Predictability | How stable / expected the routine currently looks |
| **M** | Mutuality | How much observable coordination appears to be shared |
| **V** | Voluntariness | How much room the routine shows for genuine choice |
| **C** | Shared Context | Slowly accumulated shared routine context |
| **E** | Everyday State Sharing | Ordinary visible sharing of day-to-day state |
| **F** | Friction | Observable difficulty, mismatch, or resistance in the routine |

These are **latent model states**.

They are not direct measurements of a person.

---

## 🌫️ Latent

A latent variable is not observed directly.

The model estimates it from evidence.

```text
observations
    ↓
inference
    ↓
latent-state posterior
```

```text
latent != observed
latent != fact
```

---

## 👀 Observation

An observation is something the model is allowed to see.

Examples include generic routine clues such as:

```text
opt-in
reply
reaction
state sharing
routine maintenance
pause / pass
resume signal
```

An observation is evidence.

It is not automatically an explanation of intention.

```text
behavior != private meaning
```

---

## 🎛️ Action

An action is an observable controlled input that can influence modeled state dynamics.

```text
action
→ affects transition dynamics

observation
→ affects likelihood / inference
```

---

## 🌦️ Routine mode

CSRDM also carries a discrete routine mode:

```text
NORMAL
BUSY
LEAVE
SPECIAL
RECOVERY
```

A mode is a model regime.

It is not a personality label.

---

## 🎲 Posterior

A posterior is the model's updated distribution after seeing evidence.

It answers:

> Given the model assumptions and observations so far, which hidden states are more plausible now?

It does **not** mean:

> This is what a person really feels.

```text
posterior != truth
```

---

## 🧪 Particle

A particle is one candidate hidden state carried by Sequential Monte Carlo inference.

```text
many possible hidden states
        ↓
observation arrives
        ↓
compatible candidates gain weight
        ↓
posterior summary
```

One particle is not "the answer."

---

## ☕ Shared Context

`C` is a slower state with accumulation and decay dynamics.

```text
context can accumulate
context can decay
one quiet day does not erase history
```

→ [Memory Garden](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/memory-garden.md)

---

## ⚖️ Epistemic status

CSRDM keeps different kinds of claims separate:

```text
Observed
Probable
Assumed
Undefined
Not-yet-decided
```

```text
Assumption != evidence
Undefined  != zero
Probability != fact
```

→ [Epistemic Status](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/epistemic-status.md)

---

## 📐 Want the exact math?

→ [Starter Math](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/math/starter-math.md)

→ [Full Math](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/math/full-math.md)

---

## ☕ Short version

```text
P M V C E F
= inferred model variables

observations
= visible evidence

actions
= controlled modeled inputs

mode
= routine regime

posterior
= uncertainty-aware model estimate

none of the above
= a person's hidden truth
```

Same coffee universe. Precise words. Fewer misunderstandings. 🐾
