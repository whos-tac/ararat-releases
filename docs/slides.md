---
marp: true
theme: default
paginate: true
backgroundColor: "#13111c"
color: "#e6e1ff"
style: |
  h1, h2 { color: #b9a7ff; }
  a { color: #6fd3ff; }
  table { font-size: 0.65em; }
---

<!-- _paginate: false -->
![w:900](../assets/hero.svg)

---

# The problem

AI writes code fast. Trusting it is slow.

- One agent, one chat, one diff to read by hand
- A green tick that only means "the model said so"

---

# The bet

A change is only as good as the evidence behind it.

- The writer is never the judge
- Agents work in parallel without colliding
- Your own checks run on the exact diff

---

# One app, two modes

Ark runs locally or on a backend you set up.

| Ark | Jenesis |
|---|---|
| Builds software | Runs school and life |
| Ships today | In development |

Same core underneath.

---

# Ark: the loop

![w:1000](../assets/pipeline.svg)

---

# See it

![w:760](../assets/shots/ark-workspace-light.png)

---

# Jev picks the model

- Class table: tier, strengths, effort levels
- Cheapest sufficient tier; steps up on hard work or a score under 7
- Learns from recorded runs; explores rarely used models
- New models: research, then one trial item, then assignable
- Load and provider caps respected
- On dev now. Self-updating classes and settings screen in progress

---

# Jenesis

Moodle, WebUntis, mail, calendar in one place.

Today view · source-linked tasks · offline queue · Plasma widgets

---

# How it compares

| | Ark | Others |
|---|---|---|
| Parallel agents | Yes | Common now |
| Multi-model | Yes | Common now |
| Review | Mandatory, different model, in every local run | Often a separate PR product |
| Your checks as stored evidence | Yes | Not described |
| Auto model choice per role | Jev | Auto modes exist (e.g. Cursor) |

Details and sources in the README.

---

# Fleet run

![w:900](../assets/gif/02-fleet-run.gif)

---

# Jev and usage

![w:900](../assets/gif/03-jev-and-usage.gif)

---

# Jenesis Today (demo data)

![w:900](../assets/gif/04-jenesis-today.gif)

---

# Get it

**Ark_&lt;version&gt;_x64-setup.exe**

github.com/whos-tac/ararat-releases

Windows 11 x64 · signed updates · Linux in testing
