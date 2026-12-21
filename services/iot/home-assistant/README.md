# Home Assistant

## Quick start
1. Copy `.env.example` to `.env` and update values.
2. Start the stack.

## Networking
`home-assistant` stays on `iot_net` (bridge networking) behind Traefik as
usual, via `homeassistant.${DOMAIN}`. `matter-server` runs on
`network_mode: host` for mDNS/Zeroconf discovery.

Trade-off: because `home-assistant` itself is *not* on host networking, it
won't auto-discover ESPHome devices (e.g. Voice PE) via mDNS the way it would
on host mode - you won't get the automatic "Discovered device" card for the
ESPHome integration. Adopt/manage devices with your own ESPHome tooling (e.g.
[ESPHome Web](https://web.esphome.io) or a local `esphome` CLI install), note
the device's IP, then in Home Assistant go to Settings → Devices & Services →
Add Integration → ESPHome and enter that IP manually. Voice PE's initial
pairing (Bluetooth + Wi-Fi provisioning via the HA frontend/companion app)
doesn't rely on mDNS discovery either way, so first-time setup works
regardless.

If you ever want full auto-discovery in Home Assistant itself, see this
service's git history for the host-networking + Traefik file-provider
approach that was tried and reverted.

## Local voice processing (Whisper + Piper)
`wyoming-whisper` (speech-to-text) and `wyoming-piper` (text-to-speech) let
Assist run fully locally instead of using Nabu Casa's cloud STT/TTS. Both sit
on `iot_net` with `home-assistant`, so no IP juggling is needed - they're
reachable by container name and default Wyoming port.

Set up in Home Assistant:
1. Settings → Devices & Services → **Add Integration** → **Wyoming Protocol**
   - Host `wyoming-whisper`, port `10300`
   - Repeat: Host `wyoming-piper`, port `10200`
2. Settings → Voice Assistants → **Add Assistant**
   - Conversation agent: Home Assistant (built-in) or your choice
   - Speech-to-text: Whisper (the entry you just added)
   - Text-to-speech: Piper (the entry you just added)
3. Assign this pipeline to Voice PE's `assist_satellite` entity (its device
   page → gear icon → pick the pipeline, or leave it on "Preferred assistant"
   if this is your only pipeline).

Tuning: `WHISPER_MODEL`/`WHISPER_LANGUAGE` and `PIPER_VOICE` in `.env` control
which models get downloaded on first start (into
`${HOME_ASSISTANT_PATH}/wyoming-whisper` and `.../wyoming-piper`, so re-pulls
aren't needed after container recreation). Browse Piper voices at
https://rhasspy.github.io/piper-samples/. `tiny-int8` is the fastest Whisper
model on CPU-only hardware; step up to `base-int8` or `small-int8` for better
accuracy if responses feel slow to arrive or transcription is inaccurate.

## Meross local broker
`meross-local-broker` runs
[ha-meross-local-broker](https://github.com/albertogeniola/ha-meross-local-broker),
a local stand-in for the Meross cloud. Upstream ships it as a Supervisor
add-on and doesn't support standalone use, so the compose file adds three small
inline configs to make it work here. Re-test after image updates; it is alpha
software.

| Port | Reachable from | Serves |
| --- | --- | --- |
| 2001 | LAN | MQTT over TLS, for the devices |
| 2003 | LAN | `/v1` API only, for the pairing app |
| 2003 (container) | `iot_net` | Web UI and admin API, **no login of its own** |

The web UI is at `https://meross.${DOMAIN}` behind Authentik. Don't publish
container port 2003 directly: anyone on the LAN could then change the account.

### Setup
1. In Authentik, create a Proxy Provider (forward auth, single application) and
   an Application for `meross.${DOMAIN}`, and assign it to the embedded outpost.
2. Redeploy the stack, open the web UI and set an email and password. They are
   local only, so don't reuse your Meross password. Leave the Meross cloud link
   off.
3. **Save the same email and password a second time.** In alpha53 the first save
   stores the password incorrectly and every login fails until it is saved again.
4. Install the [Custom Meross Pairer](https://github.com/albertogeniola/Custom-Meross-Pairer/releases)
   app (Android only). Choose "Login to (HA) Meross Local Addon" and enter
   `http://<unraid-ip>:2003`; discovery won't find it because mDNS is off.
5. Factory reset each Meross device and pair it in that app, using
   `<unraid-ip>` port `2001` as the MQTT server. Try one device first.
6. In Home Assistant, install the
   [Meross Cloud IoT](https://github.com/albertogeniola/meross-homeassistant)
   custom integration (HACS), add it, and choose "Connect to LAN-only broker":
   - HTTP API endpoint: `http://meross-local-broker:2003`
   - MQTT address: `meross-local-broker:2001`
   - Skip MQTT certificate validation: on (the certificate is self-signed)

Keep the Unraid IP static, since devices store it when they are paired. Some
users report devices returning to the Meross cloud after losing the broker
([#34](https://github.com/albertogeniola/ha-meross-local-broker/issues/34)).

The account, paired devices and certificates live in
`${HOME_ASSISTANT_PATH}/meross-local-broker`.
