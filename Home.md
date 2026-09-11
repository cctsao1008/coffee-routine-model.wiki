> **Welcome to the tiny coffee universe. ☕🐾✨**

**CSRDM — Coupled Shared Routine Dynamics Model** is a stochastic dynamic model for voluntary shared coffee routines, with particle-filter estimation of latent states under uncertainty.

This Wiki is a **friendly map**, not a second source of truth.

The project starts with something very small — observable routine moments — and asks a surprisingly serious question:

> How can we describe a shared routine when observations are incomplete, interruptions happen, and uncertainty should stay visible?

---

## 🗺️ Start with the system map

The fastest way to see the whole project:

### → [Open the full interactive CSRDM system map](https://cctsao1008.github.io/coffee-routine-model/csrdm-from-routine-to-posterior.html)

```text
Story
→ observation
→ protocol adaptation
→ CSRDM dynamics
→ particle-filter inference
→ posterior
→ diagnostics / public API
```

The map shows the system.

The repository explains and proves it.

---

## 🌱 Choose your door

### ☕ I just want the idea

Start with:

- [Project README](https://github.com/cctsao1008/coffee-routine-model)
- [How the Coffee Works](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/how-the-coffee-works.md)

No equations required.

### 📖 I want to learn the model gradually

- [Tutorial](https://github.com/cctsao1008/coffee-routine-model/tree/main/docs/tutorial)
- [Documentation Map](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/README.md)

### 🧮 Show me the math

- [🌱 Starter Math](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/math/starter-math.md)
- [📐 Full Math](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/math/full-math.md)

### 🛠️ I want to use the code

- [Public API](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/public-api.md)
- [Architecture](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/architecture.md)
- [Examples](https://github.com/cctsao1008/coffee-routine-model/tree/main/examples)

---

## 🧠 The six latent states

| State | Meaning |
|---|---|
| **P** | Predictability |
| **M** | Mutuality |
| **V** | Voluntariness |
| **C** | Shared Context |
| **E** | Everyday State Sharing |
| **F** | Friction |

These are **latent model states**, not direct observations and not literal descriptions of a person.

→ [[Concepts & Vocabulary|Concepts-and-Vocabulary]]

---

## ☕ What this project refuses to do

```text
✗ read minds
✗ score people
✗ decide what a relationship means
✗ turn probability into fact

✓ model a routine under uncertainty
```

A few house rules:

```text
Probability != fact
Assumption != evidence
Story != evidence
Posterior != human truth
Model the routine, not the person
```

---

## 🏛️ Where the truth lives

```text
Wiki        → helps humans find the right door
README      → explains the system
Archify     → shows the system
Math docs   → define the model
Issues      → explain the journey
Code/tests  → prove the current state
```

The Wiki deliberately stays thin.

Canonical technical material lives in the repository.

---

## 🐾 Tiny coffee universe

The public Cheng & Linda story is a **synthetic teaching layer** used to make the model easier to follow.

It keeps a little human texture around the mathematics without turning people into model objects.

> **Ordinary does not mean meaningless.  
> It means we do not have to manufacture meaning.**

---

→ [[Start Here|Start-Here]]  
→ [[System Map|System-Map]]  
→ [[Concepts & Vocabulary|Concepts-and-Vocabulary]]  
→ [[FAQ & Common Confusions|FAQ-and-Common-Confusions]]

**Cute story. Serious uncertainty.**
