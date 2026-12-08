# Design Review — Team NN

> Copy this file to `project/design.md` and replace every *italic* line. Due **23:59, Tuesday 22 December**. About **one page** (500–900 words). There is no presentation; you will get written feedback.

**Project title:**

---

## 1. Architecture

*A diagram — an image in `project/evidence/`, a Mermaid block, or ASCII art. Show every node, every link (UART, UDP, MQTT …), and what runs where.*

```
  Pico A ──MQTT──►  Pi Zero  ──TCP──►  Laptop
  (sensor)          (gateway)          (offload)
```

## 2. Model assumptions

| | Our assumption | Based on |
|---|---|---|
| **Timing** | *e.g. heartbeats every 1 s; a node is suspected after 6 s* | *e.g. Week 8 measurement* |
| **Failures** | *e.g. nodes crash or go silent; no node lies* | |
| **Channels** | *e.g. MQTT QoS 0: messages may be lost, not reordered per sender* | |
| **Placement** | *e.g. detection on the laptop, fallback on the Pi Zero* | *e.g. Week 12 measurement* |

## 3. What works now

*List what already runs end to end, with **one** piece of evidence for it: a log file, a measurement, or a photo in `project/evidence/`.*

- *…* — evidence: `project/evidence/…`

## 4. Failure plan for the showcase

| Inject | Expected behaviour | How the user is told | Tested yet? |
|---|---|---|---|
| *Unplug …* | | | *yes / not yet* |

## 5. What is left

| Still to do | Who | If time runs short, we will… |
|---|---|---|
| | | *keep / simplify / drop* |

## 6. Changes since the proposal

*What changed, and why. "None" is a fine answer.*
