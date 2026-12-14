---
marp: true
theme: default
paginate: true
backgroundColor: "#14111f"
color: "#e6e1ff"
style: |
  h1, h2 { color: #b9a7ff; }
  img { background: transparent; }
  a { color: #6fd3ff; }
---

<!-- _paginate: false -->
![w:900](../assets/hero.svg)

---

# One app, two modes

**Ark** builds, reviews and verifies code with agents.

**Jenesis** handles Moodle, WebUntis, mail and calendar (in development).

---

# Ark: agents that build, review and verify

![w:1000](../assets/pipeline.svg)

Each builder works in its own Git worktree. The reviewer never reviews its own work.

---

# See it

![w:760](../assets/ark-workspace-light.png)

---

# Why it is different

- Roles: lead, builder, reviewer, verifier
- Parallel runs with merge handling
- Jev picks the cheapest model that fits
- Your providers, your keys, your control
- Checks kept as evidence

---

# A real editor too

![w:430](../assets/ark-files-changed-dark.png) ![w:430](../assets/ark-ide-editor-dark.png)

---

# Get it

Download **Ark_&lt;version&gt;_x64-setup.exe** from the Releases page.

Signed updates. Windows 11 x64. Linux build in testing.

**github.com/whos-tac/ararat-releases**

---

# Coming next

- Jenesis: Moodle, WebUntis, mail, calendar
- KDE Plasma widgets
- Voice mode
