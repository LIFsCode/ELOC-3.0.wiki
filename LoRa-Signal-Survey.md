# LoRa Signal Survey (coverage mapper)

Firmware **V1.72 and newer**.

Walk or drive a route and find out where a gateway can actually hear an ELOC. The device transmits
its position as it goes; the gateway records how well it received each transmission, and the result
becomes a coverage map. On demand it will also ask the network how much signal margin it has and
beep the answer, so a ranger standing at a candidate tree gets a yes/no on the spot.

Use it to answer three questions:

* **Can I deploy a device here?** — stand at the spot and press *Measure here*.
* **Where does coverage end?** — walk or drive the boundary and look at the map afterwards.
* **Would a different antenna position help?** — survey twice and compare.

---

## Before you start

* The device must be **joined to LoRaWAN** (survey mode refuses to start otherwise).
* An **SD card must be inserted.** This is not optional — see [Why the SD card
  matters](#why-the-sd-card-matters) below. Without it the survey will not start.
* A **GPS fix** is needed for points to be plotted. The device keeps logging without one, but those
  points cannot appear on a map.
* Use it on **your own gateways.** A survey transmits far more often than normal operation.

While a survey runs the device **suspends the intruder alarm** — it is being carried and knocked about
all day, and the buzzer belongs to the survey readout — and **will not duty-cycle sleep**, because
sleeping would end the session and the next wake would start a fresh one with a new file.

**Recording and AI detection keep running.** They do the survey no harm, but they cost battery and fill
the SD card with audio of you walking, so **switch the record mode off before you start a survey**
unless you actually want that audio. It is a handheld tool, not something to leave in the forest.

---

## Running a survey

### From the app

**Device Settings → LoRa signal survey → Open survey screen.**

The screen shows the current reading, the session so far, and two buttons:

| Control | What it does |
|---|---|
| **Start survey** / **Stop survey** | Begins or ends a session. The choice is saved on the device. |
| **Measure here** | Asks the network how well it heard this transmission. Takes a few seconds; the device beeps the answer. **Uses one of the ten downlinks allowed per day** — use it where it matters, not continuously. |

### From the device

**Press the GPIO0 button** to drop an extra point on the map at the spot you are standing. This is
free — it does not use a downlink and does not return a reading, it just makes sure this exact place
is recorded. Recording is suspended during a survey, so the button has no other job.

The two buttons are deliberately different: the physical one costs nothing and anyone can press it,
the app one spends a scarce downlink and so sits behind a deliberate tap.

### Over Bluetooth directly

```
setSurveyMode#mode=on      start (also survives a reboot)
getSurveyStatus            live reading + session counters
getLinkCheck               "measure here"
setSurveyMode#mode=off     stop (writes the KML/GPX)
```

---

## What the beeps mean

The device beeps a reading after every link check — the ones you ask for, and the periodic automatic
ones. **Count the beeps: more beeps and a higher pitch is better signal.**

| You hear | Level | Meaning |
|---|---|---|
| One long low tone (175 Hz) | — | **No answer.** The gateway did not hear you, or you did not hear it back. In practice this means out of range. |
| 1 short beep (440 Hz) | 1 | **Marginal.** Packets will drop here. |
| 2 short beeps (587 Hz) | 2 | **Weak.** |
| 3 short beeps (740 Hz) | 3 | **Usable.** |
| 4 short beeps (880 Hz) | 4 | **Good.** |
| 5 short beeps (1175 Hz) | 5 | **Excellent.** |
| …plus one short high tick | | **Two or more gateways** heard you. A site with redundancy is meaningfully better than one without, and nothing else tells you this. |

Level 3 or better is a comfortable deployment. Level 1–2 will work in good conditions and fail in
rain or when the vegetation grows.

> **Wait for the beep to finish before knocking on the device.** The buzzer shakes the accelerometer,
> so the knock sensor is deliberately ignored for about a second after any sound.

See also: [[Status LEDs and Buzzer]].

---

## How often it transmits

The device sends a point when it has **moved far enough**, not on a fixed timer. A fixed timer would
give roughly 36 m between points on foot and 168 m from a vehicle — one wastefully dense, the other
too coarse to find a boundary — and a device standing still would keep transmitting the same
coordinate until the day's allowance was gone.

Two settings control it, both in the app:

| Setting | Walking | Driving |
|---|---|---|
| **Distance between points** | 25 m | 100 m |
| **Minimum time between points** | 10 s | 10 s |

Both presets give roughly **three hours of surveying per day** within the network's fair-use
allowance. The time setting is only a floor; the distance is what sets the resolution of your map.

If the device has not moved at all it still logs one point every 10 minutes, so a stationary stretch
is distinguishable from a gap in the log.

### Spreading factor, and why the interval changes on its own

**Spreading factor** is how far each transmission is designed to reach. SF7 is the shortest range but
by far the cheapest in airtime; SF12 reaches much further but a single transmission takes 26× as long
on air, and radio regulations cap how much of the time a device may transmit.

The firmware therefore enforces its own minimum interval per spreading factor, and it always wins
over the one you configured:

| Spreading factor | Minimum interval |
|---|---|
| SF7 | 10 s |
| SF9 | 25 s |
| SF10 | 45 s |
| SF12 | 180 s |

So a longer-range setting automatically means fewer points, with no action from you.

**Leave the spreading factor on SF7.** It maps the worst case, and the result converts to every
higher setting by a fixed offset (about +5 dB at SF9, +12.5 dB at SF12) — one SF7 survey tells you
about all of them. When the device walks out of SF7 range it steps up to SF9, SF10 and then SF12 by
itself, so the boundary still gets mapped; it steps back down when coverage recovers.

---

## What you get afterwards

### On the SD card

Every session writes to `/sdcard/survey/`:

| File | What it is |
|---|---|
| `<device>_<date>_<time>.csv` | Every transmission, with position, spreading factor, frame counter and any measured margin. The authoritative record. |
| `<device>_<date>_<time>.kml` | **Open this in Locus Map or Avenza.** Colour-coded points plus the route you walked. |
| `<device>_<date>_<time>.gpx` | Same data as GPX, if your app prefers it. |

The KML and GPX are written when the session **stops**, so stop the survey before pulling the card.
If a session ended badly — flat battery, device switched off — the CSV is still complete and the
other two files can be regenerated with `setSurveyExport#file=/sdcard/survey/<name>.csv`.

#### Times in the CSV

From **firmware 1.78** the first column is `utc` and holds UTC in ISO-8601 form
(`2026-09-11T17:42:04Z`), not device local time.

This is deliberate. Local time is a rendering, and its offset can change *during* a session: the
GPS works a timezone out from your longitude — which cannot know about daylight saving, so it is an
hour out for half the year across most of Europe — while the app pushes its own offset whenever it
connects. A survey that crosses one of those changes used to get a time column whose meaning
shifted partway down the file, with nothing to indicate it. UTC never moves.

It also means the CSV can be lined up with the server records by time, because TTN timestamps its
uplinks in the same UTC. Before, the two could only be matched by frame counter.

The **coverage map converts UTC to your own timezone** when it shows a point, so you do not need to
do the arithmetic. Files from firmware 1.77 and earlier have a `time` column in unstated local time;
the map shows those exactly as written rather than shifting them a second time.

The last column, `clock`, says what had set the device clock when the row was written:

| `clock` | Meaning |
|---|---|
| `gps` | Set from GPS. Accurate. |
| `app` | Set by the phone over Bluetooth. Accurate — the app sends an absolute time, so the timezone it also sends does not affect this. |
| `build` | **Nothing had set the clock yet.** The timestamp is the firmware build date and is wrong. Expect this on the first rows of a session started before the GPS has a fix. |

Rows marked `build` still carry valid signal readings, frame counters and positions — it is only
their timestamp that means nothing.

The session **filename** is still local time, and is stamped when the survey starts — which is often
before the first GPS fix. Trust the `utc` column inside the file over the name on it.

### On the ELOC dashboard

**Tools → LoRa Coverage Map.** Enter the device ID in its TTN form (`eloc-00246`, lower case with a
hyphen — not the `ELOC_00246` form the app shows) and load the session.

Points are coloured by how well the **gateway** heard each transmission, which is the number that
decides whether a deployment will work. You can switch to the device-side link-check reading, but
note that only the points where you pressed *Measure here* (or where the automatic check fell) carry
one. The two are different measurements and are deliberately kept on separate colour scales.

---

## Why the SD card matters

**A transmission nobody hears leaves no trace on the server.** If the device transmits from a spot
with no coverage, that point simply never arrives — so a map built from network data alone shows you
where coverage *is*, while "no coverage here" and "nobody ever walked here" look identical.

The card is what closes that gap. Every transmission is written to the CSV whether or not anyone
heard it, each with its frame counter. On the coverage map, **upload the session CSV** and the tool
matches it against what actually arrived: every row on the card with no matching record on the server
is a **confirmed dead spot**, shown in black, with a GPS position on it.

That is usually the most useful half of a survey, and it exists nowhere else. Copy the card before
running the next survey.

---

## Limits and safeguards

A survey transmits far more than a deployed device, so the firmware bounds it:

* **Session timeout** — 2 hours by default, then it stops on its own. A survey left running would
  otherwise keep transmitting and flatten the battery, and survey mode deliberately survives a
  reboot.
* **Daily budgets** — 400 transmissions and 20 downlinks per day. The counters survive a reboot.
  When the transmission budget runs out the session stops; when the downlink budget runs out it
  keeps mapping but stops answering *Measure here*.
* **Radio duty cycle** — the device enforces the legal 1% limit itself and will refuse to transmit
  early, regardless of what the settings ask for.

The app screen shows all of these under **Session**, so you can see how much of the day's allowance
a survey has used.

---

## Notes and gotchas

* **Survey mode survives a restart.** If it was on when the device was switched off, it resumes when
  it comes back and takes a reading straight away. Switch it off in the app when you are done.
* **"No answer" is genuinely ambiguous.** It means the gateway did not hear you *or* you did not hear
  the gateway. The transmission is the weaker direction in practice, so it almost always means out of
  range — but it is not proof.
* **Battery** — GPS runs continuously during a survey, which is the largest single draw, and recording
  and AI detection keep running unless you turn them off. Expect a comfortable field day, not a week.
* **The intruder alarm is off** while surveying. Turn it back on before redeploying the device.

---

## Settings reference

All fields are under `config.surveyCfg` — see [[Settings ‐ Config & Status]].

## Command reference

`setSurveyMode`, `getSurveyStatus`, `getLinkCheck`, `setSurveyExport` — see
[[ELOC 3.0 App Interface]].
