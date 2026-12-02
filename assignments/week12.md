# Week 12 — Where Should Inference Run?

**Time:** about 2 hours 40 min, in two sittings · **Where:** anywhere with a table, a power outlet and your laptop — see [LAB_SETUP.md](../LAB_SETUP.md) · **Covered by:** Checkpoint 3

The camera finally comes out. Two things this week:

1. **Measure the offloading inequality on your own hardware.** Time person detection on the Pi Zero. Time sending the frame to your laptop, detecting there, and getting the answer back. Find out which wins — on a quiet network and on a busy one, with a large frame and a small one.
2. **Build a placement policy that degrades honestly.** The Pi Zero decides frame by frame where to run. When the laptop disappears, it falls back to local detection — and **says so** in every result.

The numbers will be different for every team. That is the point: the right placement depends on *your* environment.

---

## 1 · Workload budget

| Task | When | Budget |
|---|---|---|
| Connect and test the camera | Sitting 1 | ~30 min |
| Install, and time local detection | Sitting 1 | ~20 min |
| The laptop server, and the first offload | Sitting 1 | ~30 min |
| Experiment A — the inequality, quiet and busy | Sitting 2 | ~30 min |
| Experiment B — the policy and its fallback | Sitting 2 | ~20 min |
| Write-up and model spec update | Sitting 2 | ~30 min |

Each task ends with a **Check before moving on**.

---

## 2 · ⚠️ Before you start

**Power the Pi Zero off before connecting the camera cable** — `sudo shutdown now`, wait for the green LED to stop, then unplug. Pico B, powered from the Pi Zero's header, goes off with it; that is fine. You do not need the Picos this week.

**You need the Pi Zero camera cable** (22-pin at the Pi Zero end, 15-pin at the camera end). The cable supplied with the camera module does not fit the Pi Zero.

**No cable yet?** You can still do everything except Task A. Put any photo of a whole, upright person, at 640 × 480, into your working folder on the Pi Zero as `test.jpg`; the code below uses it whenever the camera is unavailable. Do Task A when your cable arrives.

**Cable orientation:** lift the small black latch on each connector, slide the cable in with the metal contacts facing the board, and press the latch closed. A camera that is "not detected" is almost always a cable inserted the wrong way round, or not fully in.

**Your laptop is part of the system this week.** It must be on the same network as the Pi Zero, and its firewall must allow the server's port. On Windows, when the security dialog appears the first time you run the server, click **Allow**.

---

## 3 · The workload: person detection

You will use OpenCV's built-in **HOG person detector**. It needs no model download, installs with one command on both the Pi Zero and your laptop, and answers a real question: *how many people are in this frame?*

It is a classic detector rather than a neural network, and that does not matter here. What this week measures — the cost of computing locally against the cost of moving the input — is the same for any model. And on the Pi Zero it is slow, which is exactly what makes the placement question real.

The detector finds **whole, upright people** best — stand two or three metres from the camera when you test it.

---

## 4 · Task A — Connect and test the camera

1. With the Pi Zero off, connect the camera (§2). Power it on, and SSH in.
2. Check that the camera is detected:

   ```bash
   rpicam-hello --list-cameras
   ```

   *(On an older system, the command is `libcamera-hello --list-cameras`.)*

3. Take a photo:

   ```bash
   rpicam-still -n -o test.jpg
   ```

4. Copy `test.jpg` to your laptop (`scp`) and look at it.

**Check before moving on:** `--list-cameras` lists one camera, and `test.jpg` shows what the camera sees. **Keep `test.jpg`** in your working folder — if the camera ever stops working, the code below falls back to this photo, so you can keep going.

---

## 5 · Task B — Install, and run detection on the Pi Zero

```bash
sudo apt update
sudo apt install -y python3-opencv
sudo apt install -y --no-install-recommends python3-picamera2
```

Then save this as `common.py` on the Pi Zero. Every script this week imports it.

```python
# common.py — on the Pi Zero: the camera, the detector, and the link to the laptop
import json, socket, struct, time
import cv2

TEAM   = 3                               # TODO: your team number
LAPTOP = ("192.168.1.30", 9300 + TEAM)   # TODO: your laptop's address

hog = cv2.HOGDescriptor()
hog.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())

try:                                     # the camera, if it works
    from picamera2 import Picamera2
    cam = Picamera2()
    cam.configure(cam.create_still_configuration(main={"size": (640, 480), "format": "RGB888"}))
    cam.start()
    time.sleep(2)                        # let exposure settle
    def grab(): return cam.capture_array()
except Exception as e:                   # no camera yet: use a photo instead
    print("camera not available (%s) - using test.jpg" % e)
    _img = cv2.imread("test.jpg")
    def grab(): return _img.copy()

def shrink(frame, width):
    h, w = frame.shape[:2]
    return cv2.resize(frame, (width, int(h * width / w)))

def detect(frame):                       # "inference": how many people are in the frame?
    boxes, _ = hog.detectMultiScale(frame, winStride=(8, 8))
    return len(boxes)

def offload(frame, timeout=2.0):
    # send one JPEG to the laptop; return (people, t_total_ms, t_remote_ms, n_bytes)
    ok, jpg = cv2.imencode(".jpg", frame, [cv2.IMWRITE_JPEG_QUALITY, 80])
    data = jpg.tobytes()
    t0 = time.monotonic()
    with socket.create_connection(LAPTOP, timeout=timeout) as s:
        s.sendall(struct.pack("!I", len(data)) + data)
        reply = b""
        while not reply.endswith(b"\n"):
            chunk = s.recv(256)
            if not chunk:
                raise OSError("connection closed")
            reply += chunk
    t_total = (time.monotonic() - t0) * 1000
    r = json.loads(reply)
    return r["people"], t_total, r["t_remote_ms"], len(data)
```

`grab()` returns a 640 × 480 colour frame; `shrink()` makes it smaller; `detect()` counts people; `offload()` sends one frame to your laptop and returns what came back. The JPEG encoding is part of the cost of offloading, and `offload()` includes it.

**Check before moving on** — stand in front of the camera, and on the Pi Zero:

```bash
python3 -c "from common import grab, detect; print(detect(grab()))"
```

It prints a number of people — usually 1 when you are clearly in view, 0 when you step away. It will be slow. *How* slow is the first number you need.

---

## 6 · Task C — The laptop server, and the first offload

On your **laptop**:

```bash
pip install opencv-python numpy
```

Save and run this:

```python
# laptop_server.py — on your LAPTOP:  pip install opencv-python numpy
import json, socket, struct, time
import cv2, numpy as np

TEAM = 3                                  # TODO: your team number
PORT = 9300 + TEAM

hog = cv2.HOGDescriptor()
hog.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())

def recv_exact(conn, n):
    buf = b""
    while len(buf) < n:
        chunk = conn.recv(n - len(buf))
        if not chunk:
            raise OSError("connection closed")
        buf += chunk
    return buf

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("0.0.0.0", PORT))
srv.listen(1)
print("listening on port", PORT)

while True:
    conn, addr = srv.accept()
    with conn:
        try:
            n = struct.unpack("!I", recv_exact(conn, 4))[0]
            data = recv_exact(conn, n)
            t0 = time.monotonic()                       # T_remote: decode + detect
            frame = cv2.imdecode(np.frombuffer(data, np.uint8), cv2.IMREAD_COLOR)
            boxes, _ = hog.detectMultiScale(frame, winStride=(8, 8))
            t_remote = (time.monotonic() - t0) * 1000
            conn.sendall((json.dumps({"people": len(boxes), "t_remote_ms": round(t_remote, 1)}) + "\n").encode())
            print("%s  %d bytes  %d people  %.1f ms" % (addr[0], n, len(boxes), t_remote))
        except OSError as e:
            print("error:", e)
```

Find your laptop's address — `ipconfig` on Windows, `ipconfig getifaddr en0` on macOS, `hostname -I` on Linux — and put it into `LAPTOP` in `common.py` on the Pi Zero.

The server measures **its own** inference time and sends it back. The Pi Zero measures the **whole** round trip on **its own** clock. Subtracting one from the other gives the network cost — and, as in Weeks 8 and 10, no measurement ever compares two different clocks.

**Check before moving on** — on the Pi Zero:

```bash
python3 -c "from common import grab, offload; print(offload(grab()))"
```

It prints `(people, total_ms, remote_ms, bytes)`, and the laptop prints one line. If it hangs and then fails, the firewall or the address is wrong.

---

## 7 · Task D — Experiment A: the inequality, measured

```python
# measure.py — on the Pi Zero:  python3 measure.py <label>     e.g.  quiet, busy
import statistics, sys, time
from common import grab, shrink, detect, offload

LABEL = sys.argv[1] if len(sys.argv) > 1 else "run"
N = 20
out = open("measure_%s.csv" % LABEL, "w")
out.write("width,where,t_ms,t_remote_ms,bytes,people\n")

for width in (640, 320):
    local, remote = [], []
    for i in range(N):
        frame = shrink(grab(), width)
        t0 = time.monotonic()
        people = detect(frame)
        t_local = (time.monotonic() - t0) * 1000
        local.append(t_local)
        out.write("%d,local,%.1f,,,%d\n" % (width, t_local, people))
        try:
            people, t_total, t_rem, nbytes = offload(frame)
            remote.append(t_total)
            out.write("%d,offload,%.1f,%.1f,%d,%d\n" % (width, t_total, t_rem, nbytes, people))
        except OSError as e:
            out.write("%d,offload-failed,,,,\n" % width)
            print("offload failed:", e)
        out.flush()
    print("%d px wide:  local median %.0f ms   offload median %s ms" % (
        width, statistics.median(local),
        "%.0f" % statistics.median(remote) if remote else "-"))
print("saved measure_%s.csv" % LABEL)
```

For each frame it runs detection **both** ways, at two frame widths — 640 and 320 pixels — and saves everything.

1. Run `python3 measure.py quiet` with the network quiet.
2. Run `python3 measure.py busy` while someone streams video on the same network.
3. For each of the four cases, work out the median of each term:

| Width | Network | T<sub>local</sub> | T<sub>send</sub> + T<sub>receive</sub> | T<sub>remote</sub> | Winner |
|---|---|---|---|---|---|
| 640 | quiet | | | | |
| 640 | busy | | | | |
| 320 | quiet | | | | |
| 320 | busy | | | | |

`T_send + T_receive` is the offload total minus `t_remote_ms`.

Then answer, from your own numbers:

- **Does the winner change** between quiet and busy? Between 640 and 320?
- **At what bandwidth would it break even?** Use the frame size in bytes from the CSV.
- **Did the smaller frame change the answer** — and what did it cost? (Look at the people counts: does the detector still find you at 320 pixels?)

That last question is the whole edge trade-off in one line: a smaller input is cheaper to move, and may be less accurate.

**Check before moving on:** both CSVs have 80 rows, and you can fill in all four rows of the table.

---

## 8 · Task E — Experiment B: a placement policy that says when it is degraded

Now let the Pi Zero decide for itself, frame by frame:

```python
# placement.py — on the Pi Zero: decide, frame by frame, where to run
import statistics, time
from common import grab, shrink, detect, offload

WIDTH = 320                   # TODO: the frame size you chose
RETRY_EVERY = 10              # after a failure, try the laptop again every N frames

# measure the local cost once, at start-up
samples = []
for _ in range(5):
    frame = shrink(grab(), WIDTH)
    t0 = time.monotonic()
    detect(frame)
    samples.append((time.monotonic() - t0) * 1000)
t_local = statistics.median(samples)
print("local inference: %.0f ms" % t_local)

last_offload = 0.0            # most recent offload time (0 = not measured yet)
failed_at = None              # frame number of the last failure
log = open("placement_log.csv", "a")

for n in range(10**9):
    frame = shrink(grab(), WIDTH)
    use_remote = (failed_at is None or n - failed_at >= RETRY_EVERY) and last_offload < t_local
    if use_remote:
        try:
            people, t, _, _ = offload(frame)
            last_offload, failed_at, mode = t, None, "offload"
        except OSError:
            failed_at, last_offload = n, 0.0
            t0 = time.monotonic(); people = detect(frame); t = (time.monotonic() - t0) * 1000
            mode = "FALLBACK"                     # say so: degraded, not normal
    else:
        t0 = time.monotonic(); people = detect(frame); t = (time.monotonic() - t0) * 1000
        mode = "FALLBACK" if failed_at is not None else "local"
        if failed_at is None and n % RETRY_EVERY == 0:
            last_offload = 0.0                    # occasionally re-test the network
    line = "%s,%d,%s,%.0f,%d" % (time.strftime("%H:%M:%S"), n, mode, t, people)
    print(line)
    log.write(line + "\n")
    log.flush()
```

The policy, in plain words: measure local inference once. Offload whenever the last offload was faster than local. If an offload **fails**, run locally and mark the result **`FALLBACK`** — then try the laptop again every 10 frames. If the network is merely slow, run locally and mark it **`local`**: that is a choice, not a failure, and the log should say which it was.

1. Run `python3 placement.py` with the laptop server running. Watch which mode it chooses.
2. **Stop the laptop server** (Ctrl-C) — or switch off the laptop's Wi-Fi — for about 30 seconds. The log switches to `FALLBACK`, and results keep coming.
3. Start the server again. Within about 10 frames, the log goes back to `offload`.
4. If you have time, repeat step 1 while someone streams video, and see whether the policy moves between `offload` and `local` by itself.

This is the semester's ideas in one loop: the Week 8 detector (a failed connection), the Week 4 channel measurements (the offload time), and the lecture's rule that **a fallback must say it is a fallback**.

**Check before moving on:** `placement_log.csv` shows `offload`, then `FALLBACK` while the server was down, then `offload` again.

---

## 9 · Optional — a cheaper first look

An early-exit idea you can build in ten lines: run detection on a **160-pixel** frame first. If it finds someone, report that and stop. Only if it finds nobody, run the full-size detector (or offload it). Measure how often the cheap check is enough, and how much time it saves — and how often it misses someone the full check would have found.

If you would rather try a neural network, LiteRT (`pip install ai-edge-litert`, 64-bit Raspberry Pi OS only) runs small TensorFlow Lite models on the Pi Zero. Only attempt this once everything above is measured and written up.

---

## 10 · Answer these in your report

**Report §3:** *For your cluster, where should person detection run — and under what conditions would your answer change?*

Use your measured T<sub>local</sub>, T<sub>send</sub> and T<sub>remote</sub>. A strong answer gives a condition, not just a winner: "offload while the link gives more than about X KB/s; below that, run locally", and says what your fallback gives up.

---

## 11 · What to submit

Everything goes in `week12/` — see the [Submission Guide](../SUBMISSION_GUIDE.md) and the [Report Guide](../REPORT_GUIDE.md).

- **Code** — `common.py`, `laptop_server.py`, `measure.py`, `placement.py`
- **Experiment A data** — `measure_quiet.csv`, `measure_busy.csv`, and your four-row table
- **Experiment B data** — `placement_log.csv`, showing `offload`, `FALLBACK`, and the return to `offload`
- **One photo** of your camera setup
- **Report §3** — the question in §10
- **Model spec update** — the *placement* section: where each stage runs, and why; and what happens when the preferred location is unreachable

---

## 12 · When it does not work

| Symptom | Most likely cause |
|---|---|
| `--list-cameras` shows nothing | Cable reversed or not fully seated, or the wrong cable — power off and reseat |
| `camera not available … using test.jpg` | `python3-picamera2` not installed, or the camera is in use by another program |
| `offload()` hangs, then fails | Laptop firewall blocking the port, or the wrong address in `LAPTOP` |
| Detector always reports 0 | Stand further back — it needs a whole, upright person in the frame |
| Detection takes many seconds | Expected on the Pi Zero at 640 pixels. That is a result — record it |
| `ModuleNotFoundError: cv2` on the laptop | `pip install opencv-python` went into a different Python — run the server with the same `python` you installed into |
| The Pi Zero restarts during detection | Power: use the 2.5 A supply that came with the kit, not a laptop USB port |

---

## 13 · Next week, and Checkpoint 3

Week 13 is about what happens when several things fail at once — graceful degradation, and recovering state after a crash. It brings together the pieces you have built.

**Checkpoint 3** covers **Weeks 12 and 13**, and closes at **23:59 on Tuesday 15 December**.
