# Samsung TV LAN - Protocol Reference

Deep details for direct LAN control. Read SKILL.md first for the workflow.

## Ports
- **8001** - device info, plain HTTP: `http://<IP>:8001/api/v2/`.
- **8002** - remote control, WebSocket (wss), self-signed TLS cert.

## Device-info fields (port 8001, `/api/v2/`)
Useful keys in the returned JSON:
- `remote` / `remote_available` - remote-control channel version + support flag.
- `remote_fourDirections`, `remote_touchPad`, `remote_voiceControl` - remote capabilities.
- `TokenAuthSupport` - whether token approval applies.
- `PowerState` (`on`/`off`), `modelName`, `model`, `wifiMac`, `ip`, `networkType`.
- `id` / `duid` / `udn` - device identifiers.
- `smartHubAgreement`, `developerMode`, `firmwareVersion`, `OS` (Tizen), `countryCode`, `Language`.

## Remote-channel URL (port 8002)

    wss://<IP>:8002/api/v2/channels/samsung.remote.control?name=<base64>&token=<token>

- `name` = base64 of the app name, then URL-encoded (`quote(b64, safe="")`).
- `token` = append only once you have one (from approval). With a valid token the TV accepts immediately (no popup).

## TLS
The cert is self-signed -> disable verification:
- Python `websocket-client`: `create_connection(url, sslopt={"cert_reqs": ssl.CERT_NONE}, timeout=...)`.

## Message shapes
- **Send a key:**

        {"method":"ms.remote.control","params":{"Cmd":"Click","DataOfCmd":"<KEY>","Option":"false","TypeOfRemote":"SendRemoteKey"}}

- **TV errors:** `{"method":"ms.error", ...}` - e.g. `unrecognized method value : <x>` means you sent a client method the TV does not accept (do not send handshakes).
- **Approval / channel events (verified):** after the user approves, the TV sends `{"event":"ms.channel.connect","data":{"token":"<short opaque string>", ...}}` - read the token from `data.token`. Harmless `ms.remote.touchEnable`/`touchDisable` events arrive before it; ignore them. A stale/revoked token is rejected and the TV re-shows the popup on every connect - re-approve and re-save the new token.

## Timing
- >= 200-300 ms between consecutive keys, else commands are dropped.
- Approval popup: wait >= 60 s, remind the user every ~10 s.
- After sending keys, allow a short drain window (~2 s) to catch any `ms.error`.

## Key codes
- Source of truth: the bundled `references/Key_codes.md`. Rules that matter:
  - 2016+ models: `KEY_POWER` toggles power; do NOT use `KEY_POWEROFF` / `KEY_POWERON`.
  - Common: `KEY_VOLUP`, `KEY_VOLDOWN`, `KEY_MUTE`, `KEY_UP` / `KEY_DOWN` / `KEY_LEFT` / `KEY_RIGHT`, `KEY_ENTER`, `KEY_BACK`, `KEY_HOME`, `KEY_MENU`, `KEY_SOURCE`, `KEY_0`..`KEY_9`, `KEY_EXT*` for extra keys.
- Test with net-zero combos (VOLUP + VOLDOWN) to avoid changing TV state.

## Wake-on-LAN (optional)
- Use `wifiMac` from device info as the target MAC.
- Send a magic packet to the broadcast address of the TV's subnet (typically 255.255.255.0).

## Reading without blocking
Run a reader thread that pushes `ws.recv()` results into a `queue.Queue`; treat a `None` sentinel as "connection closed". Enforce deadlines by polling the queue with timeouts, not by manipulating `recv()` timeouts - ping frames make `recv()` block deceptively.
