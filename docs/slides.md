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

![w:760](../assets/ark-workspace-light.png)

---

# Jev picks the model

- Cheapest option that fits the work
- Steps up for hard work or low scores
- Learns from outcomes
- Spreads load across providers

---

# Jenesis

Moodle, WebUntis, mail, calendar in one place.

Today view · source-linked tasks · offline queue · Plasma widgets

---

# How it compares

| | Ark | Claude Code | Codex CLI | Aider | Conductor |
|---|---|---|---|---|---|
| Parallel isolated agents | Yes | Manual | Manual | No | Yes |
| Independent review in loop | Yes | No | No | No | No |
| Auto model choice | Yes | No | No | No | No |

Details and sources in the README.

---

# Get it

**Ark_&lt;version&gt;_x64-setup.exe**

github.com/whos-tac/ararat-releases

Windows 11 x64 · signed updates · Linux in testing
