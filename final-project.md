# Final Project

**Weight:** 40% of the course · **Team:** your existing team of two · **Where it lives:** a `project/` folder in your team repository

From Week 14 there is no new theory. The class time is for building your project, and for us to see it.

---

## 1 · What to build

**A working multi-node edge system, on your own cluster.**

You may build on your weekly labs — the Week 13 system is a natural starting point — or do something new. Either is fine. What matters is that by the Final Showcase your team can do four things:

| | By the showcase, you can… |
|---|---|
| **State** | your system's model assumptions: timing, failures, channels |
| **Justify** | your design choices with your own measurements |
| **Show** | what happens when a node fails |
| **Defend** | where each computation runs, and what happens when that place is unreachable |

### The minimum

- **At least two nodes cooperating over a network.** For example, a Pico and the Pi Zero; the laptop may be a third.
- **Something sensed and something decided at the edge** — a count, an alert, a classification, a control action.
- **At least one failure handled visibly.** When a node is unplugged, the system keeps doing something useful, and says that it is degraded.
- **At least one trade-off measured.** For example, latency against accuracy, frame size against detection rate, timeout against false alarms, or sampling rate against power.

Meeting the minimum, well explained, is a full-mark project. A bigger system is not a better one if you cannot explain it.

### Use what is in your kit

Pi Zero 2 W, two Pico 2 W, the camera, the sensor kit (temperature/humidity, ultrasonic, ambient light, pressure, PIR), the ADC board, and your laptop. You may add your own parts, but the project must not depend on equipment the course did not provide unless you can bring it to the showcase yourselves.

---

## 2 · Ideas, if you need one

| Idea | Nodes | What makes it a distributed-systems project |
|---|---|---|
| **Room occupancy counter** | PIR on a Pico, camera on the Pi Zero, laptop | Week 13 extended: what to do when the camera or the laptop is gone |
| **Doorway direction counter** | Two sensors (PIR and ultrasonic) on two Picos | Which sensor fired first? Needs aligned clocks (Week 10) and a known resolution (Week 3) |
| **Environment monitor with alerts** | Sensors on both Picos, Pi Zero as gateway | Fusing readings with different timestamps; stale values (Week 5); deciding when a sensor is dead (Week 8) |
| **Parking-space monitor** | Ultrasonic on a Pico, camera to confirm | A cheap sensor triggers an expensive check (Week 12) — what if they disagree? |
| **No single point of failure** | Both Picos and the Pi Zero | Any node can take over as the aggregator (Week 9); show the hand-over live |
| **Your own idea** | — | Anything that meets §1. Ask in Week 14 if you are unsure |

### How to think about your project

1. **Start from a situation, not a technology.** Name a place, a person, and a decision they make — "students deciding whether to walk to the study room", not "a project with MQTT". The decision tells you what accuracy matters, how fast the answer must be, and what a wrong answer costs.
2. **Ask why it belongs at the edge.** Must it react fast (Week 12)? Keep working without the internet (Week 13)? Keep raw data local (Week 12)? Combine two nodes' views of the same event (Weeks 3, 10)? Let one node take over from another (Weeks 8, 9)? Each "yes" is a part of the course your project will use.
3. **Pick one trade-off to measure.** Frame size against detection rate, timeout against false alarms, sampling rate against freshness, checkpoint interval against loss. That measurement becomes §2.1 of your final report.
4. **Build in three stages.** First *it works*: the simplest path from sensing to a report. Then *it fails well*: unplug each node, make the system degrade and say so. Then *it is measured*. Most projects that go wrong skip the first stage.

**One idea, thought through.** Students walk to a study room and find it full; the decision is "is it worth walking there now?" A PIR on a Pico and the camera count people; the laptop counts, falling back to the Pi Zero; only the count leaves the room. With no laptop, the count is slower and marked; with no camera, the answer is *unknown*, never *free*. The trade-off measured: frame size 640 vs 320 pixels, counting time against people missed, at three distances. At the showcase: stop the camera script, and the display changes to *unknown*. That is the Week 13 lab plus one decision, one display and one measurement — a project can be this small.

---

## 3 · Milestones

**Use the templates.** Each written milestone has a template in [`templates/project/`](templates/project/): copy it into a `project/` folder in your team repository and fill it in.

| Template | Copy to | For |
|---|---|---|
| [proposal.md](templates/project/proposal.md) | `project/proposal.md` | Week 14 proposal |
| [design.md](templates/project/design.md) | `project/design.md` | Week 15 design review |
| [report.md](templates/project/report.md) | `project/report.md` | Final report |

| When | What | Graded? |
|---|---|---|
| **Week 14 · Wed 16 Dec** | **Proposal** — in class, about 5 minutes per team | No — feedback only, but required |
| **Week 15 · Tue 22 Dec, 23:59** | **Design review** — written, `project/design.md` in your repo. No presentation; Week 15's class time is for building | No — feedback only, but required |
| **Week 16 · Wed 30 Dec** | **Final Showcase** — in class, live | **Yes — this is your project score** |
| **Tue 12 Jan, 23:59** | **Final version on GitHub** — code, logs and `project/report.md`, tag `final`. No PDF on iClass | **It can raise your score** |

### Week 14 — Proposal

About 5 minutes per team, with up to 4 slides. Answer three questions:

1. What does your system sense, and what does it decide?
2. Where does each step run, and why?
3. What happens when one node disappears?

Add what you will **demonstrate** at the showcase, and the **biggest risk** — the part you are least sure you can make work. Commit the slides, or a short `project/proposal.md`, before class.

### Week 15 — Design review (written)

`project/design.md`, about one page:

- an architecture diagram — nodes, links, and what runs where
- your model assumptions for the project — timing, failures, channels, placement
- what already works, with one piece of evidence (a log, a measurement, a photo)
- what is left, and what you will drop if time runs short

You will get written feedback. Use the class time to build.

---

## 4 · The Final Showcase (Week 16)

About **15 minutes per team**, including a few minutes of feedback on your design: explain the situation and your architecture, show the system working, then **fail a node in front of us** and show what the system does, and present your measured trade-off.

**A live demo is best.** The classroom has few power outlets and a shared network, so prepare for it:

- Arrive with everything **already set up and booted**. Power the Picos and the Pi Zero from power banks if you can.
- Know your Pi Zero's address on the classroom network before you start.
- **A backup video is required.** Commit a video of under 3 minutes to `project/evidence/` **before** the showcase, showing the same demo, including the failure. If the live demo fails, we play the video.
- Screenshots are a last resort: they cannot show that the system really runs.

**Your score is decided on the day.** It can still go **up**: improve your project and push it by **Tuesday 12 January, 23:59** — see §5.

---

## 5 · The final version, and raising your score

Push your final version to GitHub by **23:59, Tuesday 12 January**, and tag it `final`. **You do not need to upload a PDF to iClass.** Work that improves the project after the showcase can raise your score: fixing a problem we discussed, adding a missing measurement, or completing the report. List what you changed at the top of `project/report.md`, so it is easy to find.

### The report

`project/report.md`, in English, using the same six sections as your weekly reports:

1. **What we built** — the system, with the architecture diagram
2. **Evidence** — your measurements, including the trade-off from §1, and the failure from the showcase
3. **The question** — *What does your system promise, under which assumptions, and what does it give up when a node fails?*
4. **Model spec** — the project's model assumptions
5. **Problems and reflection** — what went wrong, and what you changed because of it
6. **Who did what, and how you used AI**

Code and evidence go in `project/`. Check that the code in the repository is the version you actually run.

**Commit as you go, under your own accounts.** As at every checkpoint, the history should show both members working through the weeks, not one large commit at the end.
