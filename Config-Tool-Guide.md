# Config Tool Guide

Everything is configured from the browser — no IDE, no app, no server. The config tool talks to the board over the **Web Serial API**.

> **Browser:** Chrome or Edge (desktop). Firefox and Safari don't support Web Serial.

---

## Connecting

Open `config_tool/index.html` (locally, or the hosted GitHub Pages link), then click **Connect**. A modal offers two transports:

- **🔌 Connect via USB** — plug straight into a NaviCore over USB and pick its serial port. The normal path.
- **📡 Via a WCB** — plug into a USB‑tethered WCB; commands relay over ESP‑NOW to the NaviCore, which always claims WCB device ID **20**. Use this when you can't tether the controller directly. It shares that WCB's port with another same‑origin browser tab (e.g. your WCB Wizard) through `serial-hub.js` — no second cable.

On connect, the tool pings the board (reads its firmware version), pulls the current config (`GET_CONFIG`), and starts the live monitor. The board's version shows in the footer.

### Working over a WCB bridge

**Via a WCB** relays through a USB‑connected WCB over ESP‑NOW:

- Large `SET_CONFIG`/`GET_CONFIG` payloads are automatically fragmented to fit ESP‑NOW's ~250‑byte packets, so saving over the bridge is slower than USB but works.
- A Save over the bridge is capped at **192 fragments**, and the Config window footer shows a live **Mesh push** readout of how much of that budget your next Save needs. It stays low in normal use because only changed branches are sent — it pegs mainly if you Save *without loading from the board first* (no baseline to diff against, so the whole config ships). If it goes red, save over **Direct USB**, which has no fragment cap.
- **Bootloader/esptool flashing** and **⚡ Update over USB (OTA)** are USB‑only, but **📡 Update over WCB (OTA)** performs a brick‑safe OTA firmware update to the *remote* RC across the bridge — it's enabled only while connected Via WCB. See [[Flashing the Firmware]] and [[Remote Management over WCB]].
- Some settings can't travel over the bridge (WCB Network fields, calibration) — see the notes below.

---

## The live monitor

While connected, the board streams a `PWM_UPDATE` ~20×/second. The tool uses it to:

- show every SBUS channel's live value,
- highlight the active transmitter control on the SVG,
- display **SBUS health** — frames/sec, lost‑frame and failsafe flags, detected channel count (16 or 24),
- light up the matrix button currently being pressed and the current mode.

If SBUS isn't healthy (no frames, lost frames, or stale data), the monitor flags it — see [[Troubleshooting]].

---

## Mapping controls

Open **Config** (gear) to reach the tabs: **General**, **Channels**, **Logical Buttons**, **Transmitter**, **WCB Network**, **Audio**, **Maestro**, **WLED**, **Smoothing**, **Baud Rates**, and **Firmware**. **Audio** holds all three sound destinations — HCR vocalizer, MP3 Trigger, and DFPlayer Mini.

A few tabs beyond the transmitter mapping:

- **General** — board/PCB type, the multi‑tap **tap window**, and SBUS‑output options.
- **WLED** — up to **4** WLED slots, each addressed by id and routed to a **local** aux‑serial port or a **remote** WCB over ESP‑NOW (see [[WLED and HCR Audio]]).
- **Smoothing** — per‑Maestro/per‑channel **easing** profiles (servo speed + acceleration); a knob or a Maestro switch action can load one on demand (see [[Maestro Setup]]).
- **Firmware** — flashing and OTA updates (see [[Flashing the Firmware]]).

### Buttons

- **Click a button** on the transmitter graphic to open its mapping editor.
- Each button has **four tiers**: single, double, and triple tap, plus **long press**. Add up to **5 actions** per tier — build them in the action editor (see [[Actions Reference]] and [[Action Editor and Command Library]]).
- **Long press** fires when you hold the button past the **Long Press** threshold (default **750 ms**, set in Config → General). It fires *the moment you cross the threshold*, while you are still holding — so you know it took — and releasing afterwards does nothing more.
- **Exclusive vs cumulative**:
  - *Exclusive* — only the matched tier fires (a double‑tap fires the double‑tap actions alone).
  - *Cumulative* — every tier up to the match fires (a double‑tap fires single **then** double).
  - **Long press always fires alone**, whichever mode you pick. It is a different gesture, not a fourth tap, so the tiers below it are never "passed through" on the way.
- Mappings are **per mode** — switch the mode tab (1/2/3) to map the same button differently in each mode.
- The **tap window** (how long the board waits to see if more taps are coming) defaults to **500 ms** and is adjustable.

You can also **fire a button from the tool** to test its mapping without touching the radio:
- **Shift+Click** = single tap · **Shift+Ctrl+Click** = double · **Shift+Alt+Click** = triple · **Shift+Ctrl+Alt+Click** = long press.

### Switches

- Most switches (**SA–SJ**) are **2‑** or **3‑position**; assign each one's SBUS channel and per‑position actions.
- A few inputs are **momentary push buttons** rather than levers — **SI/SJ** (and **SE/SF** on some TX models) — so they behave like a button you hold.
- Switch actions are edited on **Down / Mid / Up** position tabs (a 2‑position switch shows just Down / Up), mirroring the knob mode tabs. A switch fires its actions when it **changes** to a position.

### Knobs, sliders & joystick axes

Analog sources — knobs **S1/S2**, sliders **LS/RS/S3**, gimbal axes **J1–J6** — continuously map their position to an output. Two functions:

- **Maestro Pass‑Through** — drive a servo: pick a Maestro (1–8), its servo channel (0–31), and the target positions (in quarter‑µs, e.g. 4000–8000) at the stick's min/max. One source can drive **up to 10** outputs at once.
- **HCR Volume** — map position to an HCR audio channel's volume (0–99).
- A **Reverse** toggle inverts the source around centre.

> ⚠️ Analog sources dispatch continuously. With many outputs active at the SBUS frame rate, you can generate a lot of traffic — keep active outputs reasonable.

### Per‑button matrix value

Each matrix button matches a **PWM band** on the matrix channel (default CH7) — a `min`/`max` window stored around the band's center. The defaults sit about **±12 counts** apart, leaving a narrow neutral gap between adjacent buttons (SBUS noise is only ±1–2). Edit a band in **Config → Channels → Buttons**, or via the button's hardware card — both edit the same table. **Calibration** (below) sets these for you.

### Logical buttons

The **Logical Buttons** tab adds up to **15** extra buttons on the matrix channel that aren't on the transmitter graphic. Mix a transmitter switch (or any spare source) onto the matrix channel, then set the **value** that source outputs. When the matrix channel reaches that value (±10), the logical button fires — with the same **per‑mode, multi‑tap** actions as a physical matrix button. Switch the mode tabs to map different actions per mode; **Configure actions** opens the standard editor. Leave a slot's trigger blank to disable it.

---

## Calibration

**Config → 🎯 Calibrate RC** walks you through each control on your model:

1. The wizard highlights one control and shows the live SBUS value.
2. Move/press that control; it captures the value (with optional **auto‑advance**), or use **Force Capture**.
3. For switches/knobs you can also type the channel manually.
4. **Next/Previous** to step through; the step counter shows progress.

While the wizard is open, **all action dispatch is muted** (so nothing fires while you wiggle controls). Closing the wizard — or stopping the monitor — restores normal dispatch.

> Calibration requires a **direct USB** connection. The tool blocks the wizard in Via WCB mode and asks you to reconnect over USB — auto‑detecting a quick stick/switch move is reliable only on the direct link.

---

## Saving & loading

- **Refresh** re‑reads the config from the board (`GET_CONFIG`). With unsaved edits it asks first, because the board's copy replaces them.
- **Save to Board** writes it (`SET_CONFIG`) and persists it as `/config.json` on the board's LittleFS partition. The board replies with an ACK; the tool waits for it and warns if no ACK arrives (see [[Troubleshooting]]).
- Baud changes apply **live** on save — no reboot. **WCB Network** changes (region included) need a **reboot** to take effect, and can only be written over a **direct USB** connection — over Via WCB the tool strips those transport fields from the save and shows a terminal warning (changing them would break the very bridge you're on). **Channel Sync** on that tab is the exception: it applies on Save, live, over either transport (see [[WCB Network]]).
- **Restore Defaults** (direct USB only) puts the board's live config back to factory defaults — except its network identity: the WCB Network settings and saved profiles, the board type, and the WiFi settings (access token included) are kept, so the droid stays on its mesh. Channel Sync goes back to on. The defaults take effect at once (baud rates, SBUS‑OUT, easing) but only in RAM: **Save** to store them in `/config.json` — until then a reboot brings back the saved config.
- Config is also import/exportable for backup and sharing.

---

## The access token (droid WiFi)

If you have turned on NaviCore's own WiFi access point — experimental and off by default, for desktop apps such as **Intellex** — its settings, beside the access point's name and password, include an **access token**: the login for NaviCore's WiFi console. With a token set, an app that connects over the droid's WiFi is sent nothing, and nothing it sends runs, until it signs in with the token. **Intellex asks you for it once** and signs in for you from then on.

- **8–32 characters:** letters, digits and punctuation, with no spaces and none of `,` `^` `;` `?` `"` `\`. The field is masked (👁 shows it). A token the board would refuse turns the note under it red and is not applied — the old one stays.
- **Blank = no token.** Anyone who joins the droid's WiFi can then use it; the access point's password is the only lock.
- **Applies on Save, at once,** to connections opened after it — no reboot. An app already signed in stays signed in.
- **Set it over direct USB, or over the droid's WiFi.** NaviCore never sends its token over the mesh: Via WCB the field is disabled, and a config loaded Via WCB — or a backup taken that way — carries no token, so restoring it leaves the board's token as it is.
- **Never printed.** The console's boot line says only `(login token: set)` or `(login token: none)`.
- **USB never needs it.** The token guards WiFi connections only.

The sign-in is the same one the WCB boards and the management relay use (the WCB wiki's **WiFi** page has the protocol). Forgotten the token? Connect over USB and set a new one, or blank it.

---

### Next: [[Actions Reference]] · [[WCB Network]] · [[Troubleshooting]]

See also: [[Connecting]] · [[Remote Management over WCB]] · [[Flashing the Firmware]] · [[Action Editor and Command Library]] · [[Record and Replay]]
