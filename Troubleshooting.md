# Troubleshooting

Common problems and how to isolate them. For live diagnostics use the [[CLI Commands]] (especially `#L09`, `#L11`, `#L13`, `#L20`/`#L21`) and the config tool's monitor.

---

## The config tool won't connect

- **Use Chrome or Edge** on desktop. Firefox and Safari don't support the Web Serial API.
- **Connect** opens a method modal — pick **USB** for a direct tether, or **Via a WCB** to relay through a USB‑tethered WCB gateway (it also joins a WCB port another same‑origin browser tab already shares). See [[Connecting]].
- Only one program can hold the raw serial port — but a second config‑tool (or WCB Wizard) tab on the **same origin** can *share* one port instead of conflicting, so you don't have to close it; use **Via a WCB** to join (in the WCB Wizard, connect with **Share port across tabs**). A non‑sharing program (Arduino IDE Serial Monitor, another terminal) still blocks the port — close that.
- Re‑plug the USB cable and click **Connect** again, then pick the port. A **charge‑only cable** won't enumerate a data port — use a data cable.
- After a manual reboot the native‑USB port re‑enumerates — just click **Connect** again. (After a *flash* the tool reconnects on its own; if that ever times out it tells you to click Connect.)

## A WCB misbehaves — no name, missing from WCB Status, verbs ignored

Most "one WCB acts different from the others" problems trace to **old WCB firmware**. NaviCore needs remote WCBs on **6.2.0 or newer** — run `?version` on the board's serial to check, and update anything older. Symptoms of a stale board:

- **Shows as bare "WCB N" with no name** in the WCB Status panel while others show names — the board isn't advertising its alias over WDP (or has no alias set). NaviCore falls back to `?WHOAMI` a few times, then leaves it unnamed. Set an alias on the board and update its firmware.
- **Missing from the mesh WCB Status** or slow to appear — pre‑6.2 discovery/heartbeat gaps.
- **HCR/Maestro readable verbs do nothing** — the board's firmware predates the native verb parser; see the verb notes in [[Actions Reference]] and [[Maestro Setup]].
- **Via WCB replies don't come back** through a relay board — the relay needs a recent build to register NaviCore for replies.

## No SBUS / "SBUS not OK" in the monitor

- Confirm the receiver's SBUS line is on **GPIO5**, with **common ground** and correct receiver power.
- Run `#L09` — if `frames` isn't climbing and `fps` is 0, no frames are arriving (wiring, wrong pin, or receiver not outputting SBUS).
- Make sure the radio is **bound** and actually transmitting, and that the model outputs SBUS (not just PWM/PPM).
- `failsafe: YES` or `lost: YES` means frames are arriving but the link is unhealthy — check RF/binding.
- Use `#L13` to see the raw frame; header byte should be `0F`. A 25‑byte frame = SBUS‑16, 36‑byte = SBUS‑24.

## Buttons don't fire (or fire twice)

- **Calibrate** (Config → 🎯) — the default matrix bands are X18 measurements; your radio's values may differ. Watch the matrix value in the monitor as you press each button and confirm it lands in a band.
- **Phantom double‑presses** on a noisy analog matrix: raise **matrix debounce frames** (Config → Channels) from 1 to 2–4. (1 is best for a clean digital SBUS source.)
- **A very fast tap** that presses+releases inside a single ~9–14 ms SBUS frame can't be seen — that's a hard SBUS limit, not a bug.
- Remember mappings are **per mode** — check you're editing the mode the mode‑switch is actually in (shown live in the monitor).

## Mode never changes / wrong mode

- The mode switch defaults to **SE (CH12)**, 3‑position. Verify that switch is on CH12 (or rebind it), and watch `modeVal` in the monitor: **<582** = Mode 1, **582–1401** = Mode 2, **>1401** = Mode 3.

## Save seems to fail / "no ACK received"

- A `SET_CONFIG` waits for the board's ACK. If you see a no‑ACK warning, click **Refresh** to verify what actually persisted, then re‑Save.
- Over **Via WCB**, large configs are fragmented and saving is slower (several seconds) — give it time before assuming failure.
- If saving over WCB is flaky, save over **direct USB** instead.

## HCR is silent

1. Run **`#L20`** (S3) or **`#L21`** (S4) — sends a test phrase straight to the port, bypassing config.
   - **HCR responds** → the wiring is fine; the issue is config/mapping. Check the **Config → Audio → HCR Vocalizer** destination (transport + port/WCB ID) is saved, and that your button is actually mapped to an HCR action.
   - **No response** → wiring: confirm NaviCore **TX → HCR RX** (GPIO15 for S3, GPIO17 for S4), common **ground**, correct voltage, and the right **baud** (HCR = 9600) in Config → Aux Serial.
- For **HCR over WCB**: it's **unicast only** — the destination is a WCB ID **1–20** (broadcast isn't supported). NaviCore sends `;H,…` and the receiving WCB routes it to its **own** configured HCR port (set on that WCB with `?HCR,PORT`). See [[WLED and HCR Audio]].

## MP3 Trigger doesn't play

- **Local (S3/S4):** set that port to **38400** baud (MP3 Trigger v2). Confirm TX→RX wiring and ground.
- **Over WCB:** the destination WCB must have its MP3 driver set up (`?MP3,S<port>` on that WCB), and you target that WCB's ID.
- `PLAY` track range is 1–255; `VOL` is 0 (loudest) … 64 (silent).

## Remote Maestro / servo doesn't move

- The Maestro **slot (1–8)** must be set to **Remote** in Config → Maestro, and the **device number** must match the unit's number in **Maestro Control Center**.
- Discrete servo commands to a Remote slot now go **WCB‑native**: NaviCore sends a `;M<dev>,<verb>` text verb (e.g. `;M12,setTarget,0,6000`) and the WCB builds the Pololu frame itself. It's **unicast to the WCB that advertises that device number** over WDP, so:
  - the receiving WCB firmware must support the **native Maestro verb** (a recent WCB build) and have a **Maestro port configured** — check with `?MAESTRO`;
  - that WCB must have **advertised** the device# over WDP. If WDP hasn't converged yet, NaviCore **falls back to the legacy raw broadcast**, which needs **Kyber forwarding** enabled on the WCB (`?KYBER,REMOTE`; check `?KYBER,LIST` doesn't say "Not used"). Passthrough / scrub / replay streams also stay on the raw path.
- For a **local** Maestro: it's on Serial2 (GPIO6), and its baud must match **Config → Aux Serial → Maestro** (default 115200) — or set the Maestro to *Detect Baud Rate*.
- Each Maestro on a shared bus needs a **unique** Pololu device number, or they'll collide.

## WLED doesn't light up

- WLED rides NaviCore's per‑id routing table (buttons/switches fire a `;L<id>,<verb>` command). Check the slot in **Config → WLED**: it needs the right **WLED id (1–9)** and a valid destination.
- **Local WLED:** the slot's transport is a local aux port (**S3/S4/S5**). WLED wants **115200** baud, which only **S3 (hardware UART0)** handles reliably — S4/S5 receive in software (SoftwareSerial) and stay ≤ 57600. Put a local WLED on **S3** and set that port to 115200 in Config → Aux Serial.
- **Remote WLED:** the slot targets a **WCB ID 1–20**; that WCB must have its own WLED configured. NaviCore forwards the full `;L<id>,…` string to it.
- A bare `;L,` command acts on this board's **lowest‑id local WLED**; if none is configured it's a no‑op. Confirm the id in your action matches a configured slot.
- See [[WLED and HCR Audio]].

## Record won't capture / clip won't replay

- Recording buffers dispatched actions in **PSRAM**. If `?REC,START` answers **`busy / no buffer`**, either a record/replay is already running (`?REC,STOP` first) or the PSRAM buffer couldn't be allocated — confirm the board actually has PSRAM.
- `?REC,PLAY,<name>` or `?REC,LOAD,<name>` answering **`busy (RECORDING)`** or **`busy (REPLAYING)`** means the recorder is in use — `?REC,STOP` first. A busy recorder is reported as busy, never as a missing clip.
- Saved clips persist to a **separate LittleFS "clips" partition**, independent of `/config.json`. Run **`?REC,LS`** to list clips and see partition usage — a full clips partition can make `SAVE` fail. Remove old clips with `?REC,RM,<name>`.
- See [[Record and Replay]].

## WCB peers show offline

- Run `#L11` (or the tool's WCB Status panel). If peers are `dn`, check that **MAC octets, password, and quantity** match the rest of your system (`?WCBM` / `?WCBP` / `?WCBQ` on a known‑good WCB).
- **A board on another channel** hears nothing and nobody hears it. With channel sync on (the default), NaviCore — leading its group — searches the other channels for a board it misses and brings the groups together; `?CHSYNC` shows the leader, the missing board and the search count, and `?CHSYNC,SEARCH` looks again now. A WCB on firmware without channel sync has to be moved by hand (`?WCBCH` on it, then reboot). See [[WCB Network]].
- **Channels 12–13** need the same **Region** on NaviCore and on every WCB (`?REGION`).
- **WCB network changes need a reboot** — save, then `REBOOT` (or power‑cycle).
- Orange status LED at boot = WCB init failed; re‑check the credentials.

## Boot log: `[CHSYNC] *** The saved mesh channel is 12, but this boot runs on channel 1`

The saved channel is outside the region — the region is `01` (or a 1–11 country) and the channel 12 or 13, after a region was changed back or a config came from a droid in another region. NaviCore runs on channel 1 for that boot and **keeps the saved channel**: set the region every board on the mesh uses (**Config → WCB Network → Region**), Save over direct USB, and reboot.

## NaviCore restarted by itself after `[CHSYNC] the mesh moved to channel …`

Expected. The mesh moved — a WCB joined a WiFi network on another channel, a search brought two groups together, or someone ran `?CHSYNC,MOVE` — and NaviCore's own access point can only change channel by coming up again. Phones and laptops on the droid's WiFi lose it for a few seconds and find it on the new channel. With the droid's WiFi off, NaviCore follows live with no restart.

## Intellex asks for "this droid's access token"

NaviCore has an access token set (the boot line says `(login token: set)`), so an app connecting over the droid's WiFi must sign in first. Enter the token in Intellex; it remembers it for this droid. If Intellex says the board **refused** the saved token, it was wrong or has changed — enter it again. Forgotten it? Set a new one, or blank it, over **direct USB** (see [[Config Tool Guide]]) — a save Via WCB can't change it.

## "Via WCB" can't flash firmware

- Correct — flashing needs a **direct USB** connection (esptool drives the chip's bootloader). Tether the board over USB to update firmware.

## Board seems frozen when nothing's connected

- It isn't — hot‑path logging is non‑blocking and is dropped when no host is draining USB. Connect the config tool (or a serial terminal) and it resumes normally. Saved config and dispatch keep running regardless.

## Recover a bad config / start fresh

- **Config → Restore Defaults** (direct USB), or send `RESET_DEFAULTS`, puts the config back to factory defaults — everything except the network identity (WCB Network settings and profiles, board type, WiFi settings and access token), so the droid stays on its mesh. Channel sync goes back to on. It changes the live config only: **Save** afterwards to write it to `/config.json` on the LittleFS partition.
- For a deeper reset (stale OTA/NVS state or partition trouble), use the flasher's **⚠ Full Wipe & Flash**, which erases NVS (learned mesh peers) + OTA data and rewrites the firmware. Note it does **not** erase the LittleFS config partition, the command library or recorded clips, so follow it with **Restore Defaults** and a **Save** if you also want to reset the saved config. See [[Flashing the Firmware]].

---

Still stuck? Capture a `#L09` dump and the boot banner, and open an issue on the repository.

See also: [[Connecting]] · [[Config Tool Guide]] · [[CLI Commands]] · [[Failsafe and Signal Loss]]
