> **From a tiny routine to a probabilistic posterior.**

The CSRDM system map is the fastest way to understand how the pieces fit together.

## ✨ Open the full interactive map

→ **[CSRDM — From Tiny Routine to Posterior](https://cctsao1008.github.io/coffee-routine-model/csrdm-from-routine-to-posterior.html)**

The README shows a compact preview.

The interactive version gives the diagram room to breathe.

---

## 🌱 The five stages

```text
01 / Story
02 / Observe
03 / Model
04 / Infer
05 / Explain
```

### 01 / Story

The story layer gives the model a human-readable teaching context.

Cheng & Linda appear here as **synthetic teaching personas**.

```text
persona
↓
story
↓
observable event
```

They are not part of the core mathematical ontology.

---

### 02 / Observe

The system does not ingest intention.

It works from observable routine clues.

```text
observable event
        ↓
protocol adapter
        ↓
actions + observation clues
```

The adapter separates:

```text
human-readable story
        ↓
generic model semantics
```

---

### 03 / Model

CSRDM maintains six latent model states:

```text
x_t = [P M V C E F]
```

along with a routine mode.

The model describes a shared routine under uncertainty.

It does not convert a person into a state vector.

---

### 04 / Infer

A particle filter carries many candidate hidden states forward.

Conceptually:

```text
predict
→ score observations
→ reweight
→ summarize
→ resample when needed
```

The output is a posterior distribution.

```text
posterior != human truth
```

---

### 05 / Explain

The posterior can then be exposed through:

```text
diagnostics
public API
named summaries
```

Diagnostics challenge the model.

The public API makes the model usable.

Neither changes what the model means.

---

## ⚠️ What the map does NOT mean

```text
Observation != intention
Posterior   != human truth
Model       != person
Diagram     != specification
```

The system map is a visual explanation.

It does not create new model semantics.

---

## 🧩 Artifact roles

```text
JSON IR → reproducible authored topology
SVG     → compact README preview
HTML    → full interactive reading target
```

→ [Archify JSON IR](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/diagrams/csrdm-from-routine-to-posterior.dataflow.json)

→ [Diagram Documentation](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/diagrams/README.md)

→ [Architecture](https://github.com/cctsao1008/coffee-routine-model/blob/main/docs/architecture.md)

---

## ☕ Short version

```text
Story gives context.
Observations give evidence.
CSRDM gives structure.
Particle filtering gives uncertainty-aware inference.
Diagnostics test it.
The API exposes it.
```

→ **[Open the interactive map](https://cctsao1008.github.io/coffee-routine-model/csrdm-from-routine-to-posterior.html)**

Tiny routine. Serious uncertainty. 🐾
