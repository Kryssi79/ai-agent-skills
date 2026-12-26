# GUI remote app (Tkinter, config-driven)

Use when the user wants a small button-based GUI ("wenig Knöpfe", status LED)
instead of a CLI tool. Built on the same LAN protocol as the CLI test tool:
WebSocket `wss://<IP>:8002/api/v2/channels/samsung.remote.control`, token file,
approval-popup flow (SKILL.md step 3).

## File layout (deliverable)
- `main.py` — entry point; GUI in `gui.py`, config parsing in `config.py`,
  TV link in `tvlink.py`, theme in `theme.py` (system Python: stdlib +
  `websocket-client`/`requests`)
- `ButtonConfig.xml` — ALL buttons/sections live here; user-editable, the app
  must not hardcode buttons
- `MenuConfig.xml` — the dropdown-menu items (hamburger ☰), same philosophy:
  user-editable, schema documented in a header comment (see "Hamburger menu" below)
- `token.txt` — placeholder file with `#` comment lines explaining the flow;
  the token loader skips `#` lines, so the placeholder is safe and the real
  token overwrites the file on first approval
- `start.sh` — launcher (chmod +x)

## ButtonConfig.xml schema
```xml
<config>
  <settings tv_ip="..." app="TVRemoteCtrl" key_pause="0.25" WinWidth="900" listen="60"/>
  <section id="verbindung" label="Verbindung">
    <button id="connect" label="TV verbinden" action="connect" led="true"/>
  </section>
  <section id="volume" label="Lautstärke" columns="3">
    <button id="vol_minus" label="- Lautstärke" action="key" key="KEY_VOLDOWN"/>
    <button id="vol_plus"  label="+ Lautstärke" action="key" key="KEY_VOLUP"/>
  </section>
</config>
```
- `<section>` = one div-like block (LabelFrame with title). Section order and
  button order in the file = layout order in the window.
- `Btn_per_row="N"` = buttons per row (missing/0 = all in one row); `width` =
  button width in chars; any tk.Button parameter optionally per button
  (`color="#rrggbb"` is the legacy alias for `bg`).
- `WinWidth="N"` = window width in pixels (0/missing = window adapts to the
  widest section); applied at startup and on config reload.
- `action="connect"` = connect/disconnect toggle, gets the status LED;
  `action="key"` + `key="..."` = send that key;
  `action="TvApp"` + `AppID="..."` = launch that TV app via the REST path
  (SKILL.md step 7: `GET` to verify the ID, `POST` to launch). App-launch
  buttons stay in `ButtonConfig.xml` like any other button (one `<button>`
  line), never hardcoded; report launch result in the status bar.
- **Emoji/UTF-8 in labels:** on the system Python (`/usr/bin/python3`, Tk 8.6)
  color emoji render natively inside `tk.Button` text, even with the default
  font; a venv with a newer Tk (9.x) may render white tofu instead - so run the
  GUI on the interpreter that renders color. Every tk.Button parameter
  (bg/fg/font/padx/...) is optionally per-button in `ButtonConfig.xml`
  (`button_kwargs()` auto-deserializes; `color` = legacy alias for `bg`); a
  section-level `font="Blobmoji, 16"` sets the default font for all buttons of
  that section (precedence: button `font` > section `font` > TkDefaultFont 11).
  Before adopting new glyphs, prove they render colored - see
  "Verifying emoji glyphs" below.
- Extensibility rule: new button = one `<button>` line. Document this in the
  XML header comment.
- Key codes MUST come from a verified local key-code reference — unknown codes
  are silently ignored by the TV (no `ms.error`), see SKILL.md pitfalls.

## Hamburger menu (☰) + MenuConfig.xml

When the user wants a menu (not just buttons), add a separate `MenuConfig.xml`
with the same philosophy as `ButtonConfig.xml` — schema documented in a header
comment, one line per item, trivially extensible:

```xml
<menu>
  <item id="connect" label="Mit TV verbinden" action="connect"/>
  <item id="reload"  label="GUI neu laden"     action="reload"/>
  <separator/>
  <item id="exit"    label="Beenden"           action="exit"/>
</menu>
```
- Item order in the file = order in the menu. `<separator/>` (or an `<item>`
  with no `action`) renders as a separator line.
- `action="connect"` MUST reuse the SAME connect handler as the `ButtonConfig`
  button — never duplicate the connect/LED logic. `action="reload"` re-reads
  BOTH xml files and rebuilds the UI in place WITHOUT restarting the app
  (keep the current connection + LED state). `action="exit"` disconnects and
  closes the window.
- An unknown `action` value must not crash the app: show "Unbekannte Menü-
  Aktion: X" in the status bar so the user can experiment with the config.

### Hamburger button (top right)
- Draw the three bars on a `tk.Canvas` (font-independent, reliable) instead of
  a text glyph; put it in the header frame with `pack(side="right")`.
- A click opens the dropdown BELOW the button:
  `menu.tk_popup(btn.winfo_rootx(), btn.winfo_rooty() + btn.winfo_height())`.
  Build the `tk.Menu` once with `tearoff=0`; rebuild it inside the reload path.

## Architecture (threading)
- One **persistent** WebSocket for the app's lifetime; key buttons send on
  demand through it (connect/disconnect toggle on the connect button).
- `connect()` runs in a **worker thread** so the GUI stays responsive; EVERY
  UI update from that thread goes through `root.after(0, callback)` — Tkinter
  is not thread-safe.
- Reader thread: `ws.recv()` -> `queue.Queue()` (ping-frame workaround, see
  SKILL.md pitfalls). A monitor thread drains the queue afterwards:
  `ms.error` -> status-label text only (LED stays green, connection is fine);
  queue `None` -> connection lost, LED red.
- Approval wait (no token yet): status "waiting" -> LED **orange blinking**
  (~700 ms toggle via `root.after`) + status text "Bitte am TV bestätigen";
  honor the >= 60 s wait and reminders from SKILL.md step 3.
- LED colors: green = connected, red = disconnected/error, orange = connecting
  / waiting. Blinking is a pure UI concern — cancel the blink job on any
  status change away from "waiting".
- Connect button label toggles ("TV verbinden" <-> "Trennen") and is disabled
  while connecting; re-enable after the worker finishes.

## Verifying emoji glyphs (pixel probe)

Before shipping a new glyph into a button label, prove it renders colored in
the environment the GUI actually runs in (system Python, Tk 8.6, the section's
font). Vision alone can misread color, and some BMP symbols render
monochrome even inside color-emoji fonts (⎋ U+230B is black under Blobmoji;
⬆️⬇️️➡️ render black under the *default* font but colored under Blobmoji):

1. Probe script: one `tk.Label` row per glyph group, `font=("Blobmoji", 16)`
   (the real section font), run in background: `DISPLAY=:0 /usr/bin/python3
   probe.py`.
2. Capture the window (computer_use) and pixel-scan per row with PIL -
   colored = `max(r,g,b)-min(r,g,b) > 30 and r+g+b > 270`, sampling step 2 px;
   a row with 0 colored pixels = tofu/monochrome. Cross-check with vision
   analysis to map glyphs to colors.
3. Kill the probe afterwards (`pkill -f "probe.p[y]"` bracket trick - a
   pattern containing the literal kills your own shell).

Verified colored nav set under Blobmoji (remote D-pad): directions `⬆️ ⬇️ ⬅️ ➡️`
(U+2B06/07/05 FE0F, U+27A1 FE0F) or triangles `🔼 🔽 ◀️ ▶️`; back `🔙`
(U+1F519) or `↩️` (U+21A9 FE0F); exit `⏏️` (U+23CF FE0F), `🚪` (U+1F6AA),
`❌`, `⛔`, `🚫`. Avoid `⎋` (monochrome).

## Tkinter pitfalls
- **Never grid two widgets into the same cell** — they overlap invisibly.
  LED + button in one section cell = wrap both in a child `Frame`, grid the
  Frame, `pack` LED and button inside it.
- One `LabelFrame` per config section gives the div-like look for free.
- Status bar at the bottom via `StringVar` so worker threads update text
  safely through `after()`.

## start.sh pattern (system Python — color emoji need Tk 8.6)
```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"
PY="/usr/bin/python3"; command -v "$PY" >/dev/null || PY="$(command -v python3)"
exec "$PY" main.py "$@"
```
Check that the chosen interpreter actually renders color emoji before shipping;
a newer Tk in a venv may render white tofu.

## Smoke test before delivering (no TV needed)
1. `py_compile main.py`.
2. Config parse check: count sections/buttons, assert every `action="key"`
   button has a non-empty `key` attribute, print settings.
3. **GUI build test without mainloop:** on a desktop host with `DISPLAY` set,
   `root = tk.Tk(); App(root); root.update(); root.destroy()` — `update()`
   forces real rendering of all widgets and catches construction/layout errors.
   No xvfb needed when the session runs on a desktop host; if `DISPLAY` is
   unset, say so and skip (do not claim the GUI is visually verified).
4. `bash -n start.sh` + chmod +x; verify the interpreter-detection branch.
5. The real TV connection + approval popup can only be confirmed by the user —
   tell them exactly what to expect on the first connect click (popup, LED
   orange blinking, token saved afterwards).
6. If a hamburger menu exists: assert the button + `tk.Menu` were built
   (`hasattr(menu, "tk_popup")`), parse `MenuConfig.xml` into the expected
   item list (incl. the separator), and call the reload function once to prove
   the UI rebuilds in place without a restart.