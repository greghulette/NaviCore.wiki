# Connecting

How the config tool reaches a NaviCore controller and keeps that link healthy. The **Connect** button opens a modal with two methods — a direct USB cable, or a relay through a tethered WCB whose port can be shared across browser tabs — and this page covers both, plus the watchdogs and auto‑reconnect that keep the UI honest.

This is the connection reference. For the full remote‑management walkthrough see [[Remote Management over WCB]]; for the credential fields see [[WCB Network]]; for the tool tour see [[Config Tool Guide]].

---

## Overview — the two connect methods

Click **Connect** in the top bar. If you're already connected the same button reads **Disconnect** and clicking it tears the session down instead. Otherwise it opens the **Connect** modal, which offers exactly two methods:

| Method | Button | When to use it |
|--------|--------|----------------|
| **Direct USB** | 🔌 Connect via USB | A USB cable runs straight into the NaviCore's OTG port. |
| **Via a WCB** | 📡 Via a WCB | You're plugged into any USB‑tethered WCB on the mesh; it relays over ESP‑NOW to the controller. Another same‑origin tab (e.g. the WCB Wizard) can share the same port — no second cable. |

Both open the serial port at **115200 baud** and end with the same handshake, so the live UI — SBUS monitor, channel grid, mode indicator — looks identical no matter which transport carried the data.

---

## Connect via USB

Pick **🔌 Connect via USB** and choose the controller's serial port in the browser picker. The tool then runs an **auto‑detecting** handshake:

1. **Open** the port at `115200` baud and start reading.
2. **Settle** — wait ~4 s for the board to finish booting (`settleMs` = `4000`).
3. **Identify** — before any JSON, send `?REC` up to **3 times**, ~500 ms apart. It is read‑only on both boards: a NaviCore answers with its recorder status, a WCB with its unknown‑command reply. A WCB switches the session to **Via WCB** at once, so no bare JSON is ever written to it (a WCB would broadcast that out of its serial ports and onto the mesh). Silence — older firmware, or a board still booting — leaves the decision to the `PING` probe.
4. **Probe direct** — send `{"type":"PING"}` up to **6 times**, 500 ms apart, watching for a `PONG`. A `PONG` relayed through a WCB means the port is a WCB: the tool switches to **Via WCB** and says so.
5. **Auto‑fallback** — if no `PONG` arrives and the port didn't identify as a NaviCore, the tool flips into **Via WCB** mode and re‑pings the bridge. A direct `PONG` that turns up late keeps Direct USB; if *neither* transport answers it reverts to Direct so no stale Via‑WCB flag lingers.
6. **Load + monitor** — send `GET_CONFIG`, then `START_MONITOR`, then push the current debug‑flag state to the board.

> 🚀 **Tethering to a WCB "just works."** Because the tool identifies the device before it sends any JSON, you can pick plain **USB** even when you're plugged into a WCB — it detects the WCB, bridges automatically, and notes the switch in the terminal.

Every fresh connect starts in **Direct‑USB** mode: the Via‑WCB flag is forced `false` at the top of the handshake and is deliberately **not** restored from `localStorage` on page load (a stale `true` would silently strip WCB‑Network edits out of a Save).

---

## Via a WCB

Pick **📡 Via a WCB** and choose the *WCB's* serial port — or cancel the picker to follow a tab that already shares it (see **Sharing the WCB port across tabs** below). This path **skips the direct probe** and starts bridging immediately: outbound JSON is wrapped `;w20,<json>` and the tethered WCB relays it over ESP‑NOW to the controller, which always lives at the fixed **special‑peer slot 20** (`RC_WCB_DEVICE_ID = 20`). All inbound `rc_*` telemetry is filtered by `id === 20`.

A few things worth knowing about this mode:

- **The status text** reads *Connected via WCB → RC #20* while the bridge is live (*Connected ✓* on Direct USB). The transport is **per‑session** — reset to Direct on every connect *and* disconnect, and never persisted.
- **The subscription gate.** The controller only streams high‑rate channel data (`rc_ch`) while it has seen inbound JSON within the last **15 s** (`WCB_SUBSCRIPTION_MS = 15000`). To keep the live channel grid flowing during passive monitoring, the tool fires a silent `PING` **every 10 s** while Via WCB is active (this also fires in shared mode, where there is no local port).
- **Config still works.** `GET_CONFIG` / `SET_CONFIG` are fragmented into ESP‑NOW‑sized packets and reassembled on the controller — see the [Reference](#reference--key-constants) table and [[Remote Management over WCB]].

For the one‑time network setup and what does / doesn't work over the bridge, see [[Remote Management over WCB]] and [[WCB Network]].

---

## Sharing the WCB port across tabs

A WebSerial port can be open in exactly **one** browsing context at a time — so the WCB Wizard and this config tool can't each hold their own cable to the *same* tethered WCB. **📡 Via a WCB** solves that by always connecting through a shared port: one tab owns the physical port and mirrors its traffic to every other tab, so both tools talk to one board over one cable.

Requirements:

- **Chromium browser.** Sharing needs `navigator.serial` + `navigator.locks` + `BroadcastChannel`; without all three the tool alerts and aborts.
- **Same‑origin tabs.** `BroadcastChannel` and Web Locks are origin‑scoped, so the Wizard and the config tool must be served from the *same* origin. Different origins never see each other and each opens its own port.

To join:

1. Pick **📡 Via a WCB**.
2. If no other tab has the port, choose the tethered WCB in the picker — this tab becomes the owner; the WCB Wizard doesn't need to be open. If another tab already shares it (the Wizard's **Share port across tabs**, or another config‑tool tab), just **cancel** the picker — this tab joins as a follower and mirrors the owner's data.
3. The tool waits up to ~4 s for the shared port to come up. Once it's open the tool is in **Via WCB** mode (the shared port is a WCB gateway → relay `;w20`) and runs the same `PING` → `GET_CONFIG` → `START_MONITOR` handshake. If the port never opens, the tool leaves the session and says why — usually another program holding the port (the Arduino IDE serial monitor, esptool, or another tab), or no tab sharing one.

---

## How cross‑tab sharing works

Under the hood the shared port is managed by `WcbSerialHub` (`config_tool/serial-hub.js`). It shares **one** WebSerial port across same‑origin tabs using two browser primitives:

- A **`BroadcastChannel`** named `wcb-shared-serial` — the cross‑tab bus. Followers post their outbound bytes onto it; the owner posts every byte it reads back onto it.
- A single **exclusive Web Lock** named `wcb-shared-serial-owner`. Every tab queues for it; the one tab holding it is the **leader** (owner) and opens the physical port. The rest are **followers**.

**Failover, not live handoff.** The port has one *sticky* owner: the tab that picked it keeps it. When that owner tab **closes** (or leaves the session), the browser hands the lock to the next queued tab, which promotes itself and re‑adopts the origin‑granted port **with no user gesture** — but only on a genuine failover (it must have actually seen a prior owner hold an open port, so it can never grab some unrelated port). Visibility‑driven handoff between foreground and background tabs is deliberately **off**, because re‑opening the port toggles DTR and would reboot the tethered WCB on every tab swap.

> ⚠️ **The hub never asserts DTR — and that's intentional.** Asserting DTR fires the WCB's one‑shot RC‑differentiator reset, rebooting it mid‑handshake. The WCB forwards UART↔USB without host DTR anyway, so `assertDTR` stays `false`. Don't "fix" it.

**Resilience.** If the read stream ends or errors, the owner waits a **250 ms** backoff and re‑acquires, giving up only after **6** consecutive empty sessions (the port is genuinely dead). Opening the port is retried **4×** at 300 ms to ride over the just‑closed owner's OS‑handle release window.

---

## Telemetry rates

Once connected, the controller streams a few message types. The rates are:

| Stream | Rate | Interval | Notes |
|--------|:----:|:--------:|-------|
| `rc_hb` (heartbeat) | 0.5 Hz | `HB_INTERVAL_MS = 2000` | Always on — lets the Wizard discover the RC even when nothing's monitoring. |
| `rc_ch` (channels) | 20 Hz | `CH_INTERVAL_MS = 50` | Gated on an active subscriber; carries **24** channel values. |
| `PWM_UPDATE` (Direct USB) | 20 Hz | `WS_MONITOR_INTERVAL_MS = 50` | The direct‑cable equivalent of `rc_ch`. |

`rc_ch` is **subscriber‑gated**: it only broadcasts while inbound JSON has arrived within `WCB_SUBSCRIPTION_MS = 15000` ms, so a Direct‑USB‑only network (which never pings over WCB) never starts it and no ESP‑NOW airtime is wasted. The tool's 10 s keep‑alive `PING` holds the subscription open while you passively watch the channel grid.

---

## Staying connected

Two independent watchdogs keep the **SBUS RECEIVER** dot honest:

- **Universal staleness watchdog** (`SBUS_STALE_MS = 4000`). A 500 ms tick repaints the dot red as *"No data — link idle"* — with a visibly climbing age — whenever more than **4 s** pass with no fresh data on *any* transport. Real data resets the clock; watchdog‑forced reds don't. It also re‑checks the instant the tab becomes visible again, which fixes the classic *stale‑green after the laptop slept* symptom. The 4 s window is sized to tolerate the slowest legitimate source (the 0.5 Hz heartbeat) plus one dropped beat.
- **Via‑WCB silence watchdog** (>1.5 s). While Via WCB is active, this flips the dot red if `rc_ch` goes silent for more than 1500 ms — catching loss of the WCB link itself, distinct from SBUS‑side loss (which the RC reports directly in its heartbeat).

The **SBUS RECEIVER** dot, at a glance:

| Dot | Meaning |
|-----|---------|
| 🟢 Green | Receiving live SBUS. |
| 🔴 `No signal` / `FAILSAFE` | SBUS‑side loss — the receiver or transmitter dropped (see [[Failsafe and Signal Loss]]). |
| 🔴 `No data — link idle` | No telemetry at all for >4 s — the tab slept, the cable pulled, or the board rebooted. |

---

## Unexpected link loss & auto‑reconnect

A link that dies on its own — host sleep/hibernate, an unplugged cable, a board reboot — is caught two ways: the `navigator.serial` **`disconnect`** event, and the read loop falling out while the port is still set. Both route to `handleLinkLost()`, which:

1. Paints the SBUS dot stale‑red immediately (no waiting for the 4 s watchdog).
2. Runs a bounded teardown.
3. Arms a one‑shot heal (`_wantAutoReconnect = true`) — this loss was **not** user‑initiated.
4. Shows *"Connection lost — click Connect to resume"* and, unless the tab is hidden, calls `tryAutoReconnect()` (a hidden tab retries on wake instead).

> **Auto‑reconnect is deliberately conservative.** It acts **only** when exactly **one** previously‑granted port exists *and* a board actually answers a `PONG` — so it can never grab the wrong serial device. With zero or 2+ granted ports it does nothing and leaves it to you. A failed attempt disarms itself, and it only ever arms after an *unintentional* loss: every manual **Disconnect** clears the flag, so the tool never re‑opens a port you closed on purpose.

---

## Calibration caveat

Channel calibration is **Direct‑USB only**. If Via WCB is active, the **Calibrate** button alerts and refuses — Disconnect, plug USB into the RC's OTG port, **🔌 Connect via USB**, then Calibrate. This is enforced both by an explicit block and by wiring: only the Direct‑USB `PWM_UPDATE` handler feeds the live calibration display; the `rc_ch` handler never does.

> Calibration needs a direct USB connection — it's blocked over Via WCB. Connect the RC over USB to calibrate.

---

## Reference — key constants

| Constant | Value | Where | Meaning |
|----------|-------|-------|---------|
| `RC_WCB_DEVICE_ID` | `20` | `index.html` | Fixed special‑peer slot the bridge targets; inbound telemetry filtered by `id === 20`. |
| baud rate | `115200` | `index.html`, `serial-hub.js` | Serial speed for both transports. |
| `CH_INTERVAL_MS` | `50` (20 Hz) | `rc_telemetry.h` | `rc_ch` channel‑stream cadence. |
| `HB_INTERVAL_MS` | `2000` (0.5 Hz) | `rc_telemetry.h` | `rc_hb` heartbeat cadence (always on). |
| `WS_MONITOR_INTERVAL_MS` | `50` (20 Hz) | `NaviCore.ino` | Direct‑USB `PWM_UPDATE` cadence. |
| `WCB_SUBSCRIPTION_MS` | `15000` | `rc_telemetry.h` | `rc_ch` stops after this long with no inbound JSON. |
| keep‑alive PING | every `10000` ms | `index.html` | Renews the `rc_ch` subscription while Via WCB. |
| `SBUS_STALE_MS` | `4000` | `index.html` | Universal "no data — link idle" threshold. |
| channel values | `24` | `rc_telemetry.h` | Size of every `rc_ch` payload (`sbusValues[24]`). |
| `channelName` | `wcb-shared-serial` | `serial-hub.js` | Cross‑tab `BroadcastChannel` bus. |
| `lockName` | `wcb-shared-serial-owner` | `serial-hub.js` | Exclusive Web Lock — the single "who owns the port" token. |
| `assertDTR` | `false` | `serial-hub.js` | Never asserted, so sharing can't reset the tethered WCB. |
| `FRAG_CHUNK_BYTES` | `80` | `rc_telemetry.h`, `index.html` | JSON bytes per fragment when a config crosses the ESP‑NOW cap. |
| `FRAG_MAX_PARTS` | `192` (≈15 KB) | `rc_telemetry.h`, `index.html` | Max fragments per reassembled payload. |
| `FRAG_TIMEOUT_MS` | `5000` | `rc_telemetry.h` | A stalled reassembly session is dropped after this. |

---

### See also: [[Remote Management over WCB]] · [[Config Tool Guide]] · [[WCB Network]] · [[Failsafe and Signal Loss]] · [[Serial JSON Protocol]] · [[Troubleshooting]]
