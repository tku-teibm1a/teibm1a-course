# Week 13 — When Several Things Fail at Once

**Time:** about 2 hours 45 min, in two sittings · **Where:** anywhere with a table, a power outlet and your laptop — see [LAB_SETUP.md](../LAB_SETUP.md) · **Covered by:** Checkpoint 3

The last lab of the semester, and the first time the whole cluster works as **one system**:

> Pico A's PIR sees motion → the Pi Zero takes a frame → the laptop (or the Pi Zero itself) counts the people → the result is published.

Then you break it, on purpose, in three ways — the sensor, the laptop, and the gateway itself — and check two things:

1. **Does it degrade honestly?** With parts missing, results keep coming, and every result says what is missing.
2. **Does it recover?** After the gateway crashes, it restarts from a checkpoint — and knows what it lost.

You already built most of the pieces: the PIR (Week 3), MQTT (Week 5), heartbeats and timeouts (Week 8), and offloading with a fallback (Week 12). This week connects them. It is also a good starting point for your final project.

---

## 1 · Workload budget

| Task | When | Budget |
|---|---|---|
| Pico A: motion events and heartbeats | Sitting 1 | ~25 min |
| The gateway, and a first run | Sitting 1 | ~35 min |
| Experiment A — the degradation ladder | Sitting 2 | ~30 min |
| Experiment B — crash and recover | Sitting 2 | ~25 min |
| Video | Sitting 2 | ~10 min |
| Write-up and model spec update | Sitting 2 | ~40 min |

Each task ends with a **Check before moving on**.

---

## 2 · ⚠️ Before you start

**You need everything from Week 12 working:** the camera, `common.py` on the Pi Zero, and `laptop_server.py` on your laptop. If Week 12 is not finished, finish it first — this week builds on it.

**Power the Pi Zero from the 5 V / 2.5 A supply in the kit**, not from a laptop or PC USB port. This week the Pi Zero runs the camera, the detector and the broker at the same time. On a weak supply, the first thing to fail is Wi-Fi — and that looks exactly like the failures you are about to study. If in doubt, run `vcgencmd get_throttled` on the Pi Zero: anything other than `throttled=0x0` means the power is not good enough.

**Pico A goes back to the PIR**, wired as in Week 3 (5 V from `VBUS`, output to one GPIO, grounds joined). Pico A is powered by its USB cable. You do not need Pico B this week.

**Use a stable network.** A phone hotspot can change the Pi Zero's address between sessions; check `hostname -I` at the start of every session and update `config.py` on Pico A and `LAPTOP` in `common.py` if it changed.

---

## 3 · The system

```
 Pico A ──PIR──►  team03/pico-a/motion   (seq 0, 1, 2 …)
        ──────►  team03/pico-a/hb       (every second)
                        │  MQTT broker on the Pi Zero
                        ▼
              Pi Zero:  gateway.py
              ├─ a motion event, or a timer if Pico A is silent
              ├─ grab a frame
              ├─ offload to the laptop, or detect locally
              ├─ publish  team03/result   (says what is degraded)
              └─ checkpoint to state.json every N results
```

The gateway has **four degradation states**, and every result says which one it was in:

| Pico A | Laptop | Trigger | Where detection runs | `degraded` |
|---|---|---|---|---|
| alive | reachable | motion | offload | `ok` |
| alive | unreachable | motion | local (slower) | `laptop` |
| silent | reachable | timer, every 10 s | offload | `sensor` |
| silent | unreachable | timer, every 10 s | local (slower) | `sensor+laptop` |

Without the PIR, the gateway cannot know when to look, so it falls back to looking every 10 seconds. That is the trade-off of this week in one line: **it keeps working, and it is worse** — it can miss someone who passes between two looks, and it spends effort on empty frames.

---

## 4 · Task A — Pico A: motion events and heartbeats

This is the Week 8 heartbeat program, plus one numbered message each time the PIR triggers. Save it as `main.py` on Pico A.

```python
# main.py on Pico A: heartbeats, and one numbered message per PIR trigger
from umqtt.simple import MQTTClient
from machine import Pin
import network, time
from config import SSID, PASSWORD, BROKER    # see LAB_SETUP.md §4

TEAM      = "team03"         # TODO: your team
NODE      = "pico-a"
PERIOD_MS = 1000             # TODO: your Week 8 heartbeat period
HB_TOPIC     = (TEAM + "/" + NODE + "/hb").encode()
MOTION_TOPIC = (TEAM + "/" + NODE + "/motion").encode()

pir = Pin(14, Pin.IN)        # TODO: your GPIO, wired as in Week 3
triggered = False

def on_pir(pin):             # interrupt handler: only set a flag here
    global triggered
    triggered = True

pir.irq(trigger=Pin.IRQ_RISING, handler=on_pir)

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(SSID, PASSWORD)
for _ in range(30):                          # bounded wait, as in Week 4
    if wlan.isconnected():
        break
    time.sleep(0.5)

c = MQTTClient((TEAM + "-" + NODE).encode(), BROKER, keepalive=30)
c.connect()

hb, motion = 0, 0
next_hb = time.ticks_ms()
while True:
    if triggered:
        triggered = False
        c.publish(MOTION_TOPIC, str(motion).encode())
        print("motion", motion)
        motion += 1
    if time.ticks_diff(time.ticks_ms(), next_hb) >= 0:
        c.publish(HB_TOPIC, str(hb).encode())
        hb += 1
        next_hb = time.ticks_add(next_hb, PERIOD_MS)
    time.sleep_ms(10)
```

**The interrupt handler only sets a flag.** Publishing inside an interrupt is not safe; the main loop does it.

**The motion count is numbered for the same reason as the heartbeats:** a gap in the numbers shows that something was lost, and a count that starts again from 0 shows that Pico A restarted.

**Check before moving on** — on the Pi Zero:

```bash
mosquitto_sub -h localhost -t "team03/pico-a/#" -v
```

You see one `hb` line per second. Wave in front of the PIR: a `motion` line appears, and its number goes up by one each time. (The PIR holds its output high for a few seconds after a trigger, so a second wave straight away may not count. That is the sensor, not your code — see Week 3.)

---

## 5 · Task B — The gateway

Save this as `gateway.py` on the Pi Zero, next to `common.py` from Week 12.

```python
# gateway.py — on the Pi Zero:  python3 gateway.py <checkpoint_every> <label>
import json, os, sys, threading, time
import paho.mqtt.client as mqtt
from common import grab, shrink, detect, offload

TEAM       = "team03"                 # TODO: your team
WIDTH      = 320                      # TODO: your Week 12 frame size
HB_TIMEOUT = 3.0                      # TODO: your Week 8 timeout, in seconds
TIMER_S    = 10                       # degraded trigger: capture every N s without the PIR
RETRY_S    = 10                       # after an offload fails, try the laptop again after N s
CKPT_EVERY = int(sys.argv[1])         # checkpoint after every N results
LABEL      = sys.argv[2]              # names the log file, e.g. ladder, k1, k20
STATE      = "state.json"

# ---------- recovery: start from the last checkpoint, if there is one ----------
state = {"boot": 0, "n": 0, "people_total": 0, "last_motion": -1}
if os.path.exists(STATE):
    with open(STATE) as f:
        state.update(json.load(f))
state["boot"] += 1

def checkpoint():
    t0 = time.monotonic()
    with open(STATE + ".tmp", "w") as f:
        json.dump(state, f)
        f.flush()
        os.fsync(f.fileno())                  # really on the SD card, not just in memory
    os.replace(STATE + ".tmp", STATE)         # atomic: old state or new state, never half of each
    return (time.monotonic() - t0) * 1000

checkpoint()                                  # record the new boot number at once
logf = open("log_%s.csv" % LABEL, "a")

def log(*fields):
    line = ",".join([time.strftime("%H:%M:%S"), str(state["boot"])] + [str(x) for x in fields])
    print(line)
    logf.write(line + "\n")
    logf.flush()

log("START", "recovered n=%d people_total=%d last_motion=%d"
    % (state["n"], state["people_total"], state["last_motion"]))

# ---------- MQTT: motion events and heartbeats from Pico A ----------
last_hb, pending = None, []                   # last_hb is on the gateway's own clock
lock = threading.Lock()

def on_connect(client, userdata, *args):      # works with paho-mqtt 1.x and 2.x
    client.subscribe(TEAM + "/pico-a/#")      # (re)subscribe after every reconnect

def on_message(client, userdata, msg):
    global last_hb
    with lock:
        last_hb = time.monotonic()            # any message from Pico A proves it is alive
        if msg.topic.endswith("/motion"):
            pending.append(int(msg.payload))

try:
    c = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
except AttributeError:
    c = mqtt.Client()
c.on_connect, c.on_message = on_connect, on_message
c.connect("localhost", 1883, 60)
c.loop_start()

# ---------- the main loop: decide, detect, publish, checkpoint ----------
next_timer, retry_at = time.monotonic() + HB_TIMEOUT, 0.0   # give Pico A time to be heard first
while True:
    now = time.monotonic()
    trigger = None
    with lock:
        sensor_ok = last_hb is not None and now - last_hb <= HB_TIMEOUT
        if pending:
            seq, trigger = pending.pop(0), "motion"
    if trigger == "motion":
        expected = state["last_motion"] + 1
        if state["last_motion"] >= 0 and seq > expected:
            log("MISSED", "%d motion events (%d to %d)" % (seq - expected, expected, seq - 1))
        elif seq < expected:
            log("RESET", "Pico A restarted: seq %d" % seq)
        state["last_motion"] = seq
    elif not sensor_ok and now >= next_timer:
        trigger, next_timer = "timer", now + TIMER_S   # degraded: no PIR, so look every TIMER_S
    if trigger is None:
        time.sleep(0.05)
        continue

    frame = shrink(grab(), WIDTH)
    place = None
    if now >= retry_at:
        try:
            people, ms, _, _ = offload(frame)
            place = "offload"
        except OSError:
            retry_at = now + RETRY_S
    if place is None:
        t0 = time.monotonic()
        people = detect(frame)
        ms = (time.monotonic() - t0) * 1000
        place = "local"

    degraded = []
    if not sensor_ok:
        degraded.append("sensor")             # no PIR: results come from the timer
    if place == "local":
        degraded.append("laptop")             # laptop unreachable: slower, local detection
    state["n"] += 1
    state["people_total"] += people
    result = {"boot": state["boot"], "n": state["n"], "trigger": trigger, "place": place,
              "people": people, "ms": round(ms), "degraded": degraded}
    c.publish(TEAM + "/result", json.dumps(result), retain=True)
    ck = "%.1f" % checkpoint() if state["n"] % CKPT_EVERY == 0 else ""
    log("RESULT", state["n"], trigger, place, people, round(ms), "+".join(degraded) or "ok", ck)
```

Four things to notice:

- **The checkpoint is atomic.** The state is written to `state.json.tmp`, forced onto the SD card with `fsync`, and then renamed over `state.json`. A rename either happens completely or not at all, so a crash at any moment leaves either the old state or the new one — never a half-written file.
- **It recovers on start-up.** It reads the last checkpoint, adds 1 to `boot`, and carries on numbering results from there. Every result carries `boot` and `n`, so whoever reads the results can see a restart.
- **It notices what it missed.** If the next motion number is higher than expected, the events in between were published while the gateway was not listening — it logs `MISSED`. If the number is lower, Pico A restarted — it logs `RESET`.
- **Every result says what is degraded.** `ok`, `sensor`, `laptop`, or `sensor+laptop`. A result from a degraded system that looks like a normal one is the dangerous case.

Each log line starts with the time and the boot number. A `RESULT` line then has: `n`, trigger, place, people, milliseconds, degraded, and — if a checkpoint was written — how long it took in milliseconds.

**Check before moving on:**

1. Start the laptop server. On the Pi Zero: `python3 gateway.py 5 test`.
2. Wave in front of the PIR. Within a few seconds a `RESULT` line appears with `motion`, `offload`, and `ok`.
3. In a second terminal: `mosquitto_sub -h localhost -t "team03/result" -v` shows the same result as JSON.
4. Press Ctrl-C, and start the same command again. The `START` line shows the `n` it recovered, and the boot number is now 2.

Before the experiments: `rm state.json log_test.csv` to start clean.

---

## 6 · Task C — Experiment A: the degradation ladder

Walk the gateway down through all four states and back up again — one failure at a time. Keep someone moving in front of the PIR and the camera during the whole run.

1. Start the laptop server. Start `python3 gateway.py 5 ladder`. Run normally for 1 minute.
2. **Stop the laptop server** (Ctrl-C). Run for 1 minute.
3. **Unplug Pico A's USB cable.** Run for 1 minute. Now both have failed.
4. **Start the laptop server again.** Run for 1 minute.
5. **Plug Pico A back in.** Run for 1 minute, then stop the gateway with Ctrl-C.

Write down the time of each step — the clock on the Pi Zero is fine.

From `log_ladder.csv`, fill in this table:

| Step | What was failed | `degraded` in the log | Time until the log changed | Results per minute | Typical ms per result |
|---|---|---|---|---|---|
| 1 | nothing | | — | | |
| 2 | laptop | | | | |
| 3 | laptop + sensor | | | | |
| 4 | sensor | | | | |
| 5 | nothing | | | | |

**What to look for:** how long each failure took to show up in the log, and why. Unplugging Pico A shows up only after `HB_TIMEOUT` — your Week 8 trade-off again. A stopped laptop shows up at the next frame. A laptop that comes back is noticed only after `RETRY_S`. After step 5, find the `RESET` line: Pico A's motion count started again from 0.

---

## 7 · Task D — Experiment B: crash and recover

Now crash the gateway itself, and compare two checkpoint intervals: after **every** result, and after every **20**.

To make the two runs comparable, a script on the Pi Zero stands in for the PIR, sending one numbered motion event every 2 seconds and recording when. **Unplug Pico A** for this experiment, so its own numbers do not mix in. Keep the laptop server running.

```bash
# fake_motion.sh — on the Pi Zero:  bash fake_motion.sh
for i in $(seq 0 999); do
  mosquitto_pub -h localhost -t team03/pico-a/motion -m $i
  echo "$(date +%T) $i" | tee -a feeder.txt
  sleep 2
done
```

For each interval — first `1`, then `20`:

1. `rm -f state.json`, so the run starts clean.
2. Terminal 1: `python3 gateway.py 1 k1` (the second time: `python3 gateway.py 20 k20`).
3. Terminal 2: `bash fake_motion.sh`.
4. When the gateway has produced about **35 results**, crash it from terminal 3: `pkill -9 -f gateway.py`. That is a real crash — no clean-up code runs.
5. Wait 10 seconds. Start the gateway again with the same command. Let it produce about 10 more results.
6. Stop the feeder and the gateway with Ctrl-C.

From `log_k1.csv`, `log_k20.csv` and `feeder.txt`, fill in:

| Checkpoint every | Checkpoint time (ms, typical) | Last `n` before the crash | `n` recovered at restart | Result numbers used twice | `MISSED` reported | Events actually never processed |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 20 | | | | | | |

**What to look for:** with a checkpoint after every result, the gateway restarts exactly where it stopped, and `MISSED` counts only the events sent while it was down. With one every 20, it restarts from an older state: it numbers some results a second time, and it reports as "missed" events that it had in fact processed — **it can no longer tell**. Against that, compare what each checkpoint costs, and how often you pay it.

Use `feeder.txt` and the time of the crash to count the events that were really never processed: those sent while the gateway was down.

---

## 8 · Task E — Video evidence

This is one of the weeks that needs **video**. Record **one continuous clip, under 2 minutes**, showing:

1. the system running normally — a wave at the PIR, and a `RESULT` line,
2. Pico A being **physically unplugged**, and the laptop server being stopped, and the log changing to `sensor+laptop`,
3. the gateway being killed with `pkill -9`, restarted, and its `START` line showing what it recovered.

Frame it so the **hardware and the gateway's output are visible together**. Record at 720p or 1080p, under 50 MB, and put it in `week13/evidence/`.

---

## 9 · Optional — make the timer smarter

Without the PIR, the gateway looks every 10 seconds. Can the camera stand in for the sensor? One idea: grab a small frame every second and compare it with the previous one (`cv2.absdiff`); run the detector only when enough pixels changed. Measure how many frames it skips, and how many people it misses compared with looking every second. That is the Week 12 early-exit idea, used as a fallback.

---

## 10 · Answer these in your report

**Report §3:** *When two parts of your system had failed at the same time, what could it still promise — and what had it given up? And from Experiment B: which checkpoint interval would you choose, and what would that choice cost in a crash?*

Use your own numbers from both tables. A strong answer names what was given up in concrete terms — "with no PIR, a person who passes in under 10 seconds can be missed" — and says what your system tells its user about it.

---

## 11 · What to submit

Everything goes in `week13/` — see the [Submission Guide](../SUBMISSION_GUIDE.md) and the [Report Guide](../REPORT_GUIDE.md).

- **Code** — Pico A's `main.py`, `gateway.py`, `fake_motion.sh`, and `common.py` if you changed it
- **Experiment A data** — `log_ladder.csv`, your step times, and the five-row table
- **Experiment B data** — `log_k1.csv`, `log_k20.csv`, `feeder.txt`, and the two-row table
- **Video** — in `week13/evidence/`
- **Report §3** — the question in §10
- **Model spec update** — add a new section, **10. Degradation and recovery**: for each failure (sensor, laptop, gateway), what your system does, how it tells its user, and what it recovers after a restart

---

## 12 · When it does not work

| Symptom | Most likely cause |
|---|---|
| No `motion` lines, but `hb` lines arrive | PIR wiring or GPIO number — check against Week 3; the PIR also needs about a minute to settle after power-on |
| Every result says `sensor`, even with Pico A plugged in | `TEAM` differs between `main.py` and `gateway.py`, so the gateway subscribes to the wrong topics |
| Every result says `laptop` | The laptop server is not running, its firewall blocks the port, or `LAPTOP` in `common.py` is the wrong address |
| `START` shows `n=0` after a restart | `state.json` was deleted, or the gateway was started from a different folder |
| Results stop altogether while Pico A is unplugged | Expected for about `HB_TIMEOUT` seconds; after that the timer takes over. If they never resume, check that `TIMER_S` is set |
| Wi-Fi drops while the gateway is busy | Power — see §2. Run `vcgencmd get_throttled` |

---

## 13 · Checkpoint 3, and the final project

**Checkpoint 3** covers **Weeks 12 and 13**, and closes at **23:59 on Tuesday 15 December**. Tag `cp3`, and upload one PDF per team to iClass — see [CHECKPOINT_SUBMISSION.md](../CHECKPOINT_SUBMISSION.md).

This is the last lab. From next week, the class time is for your **final project** — see [final-project.md](../final-project.md). The system you built this week is a reasonable place to start.
