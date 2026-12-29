# RE-Bolt-On

RE-Bolt-On is an unofficial, community build of the BoltOn Calibration companion app for Meta Quest Pro. It
calibrates and streams face, eye and tongue tracking from the headset to VRChat and other PC apps. It also adds
a working server for the original's PC Broker (the headset side already ships in the original app, but the
original never released a PC program for it), plus features the original does not have: a VRCFaceTracking
module, built-in pupil dilation, a shared PC picker, and a redesigned panel.

Current release: **1.6.0.8** (versionCode 170).

## What it does

| Area | What you get |
|---|---|
| **Face tracking** | Unified Expressions streamed from the headset to VRChat and other receivers. Switchable on the Home page, with its own Face page. |
| **Eye tracking** | Independent gaze and eye openness. A live eyes visualizer on the Eyes page shows gaze, lids and pupil at 10 Hz. Legacy SRanipal `EyesDilation` and `EyesPupilDiameter` parameters follow the processed pupil value. |
| **Pupil dilation** | A second built-in eye package next to independent gaze. It has an adaptive range and a guided calibration in a full headset view, with the brightness pinned during calibration. |
| **Tongue tracking** | Tongue output with its own switch and page. |
| **Finger fusion** | Hand-finger input on the Controllers page. If the fingers do not move in SteamVR, the panel says to restart SteamVR. |
| **Feature switches** | Face, Eye and Tongue can each be turned off on the Home page. The switch is enforced in the native publish path, so it takes effect live with no restart. |
| **PC picker** | One picker for VRChat, ChilloutVR, Resonite and VRCFaceTracking. Each destination remembers its own PC, and the app warns when another headset is already connected. |
| **PC Broker** | A TLS tunnel to a small Windows program on your PC, for the pairing feature already built into the original app's headset UI. The original never released a PC-side program for it; RE-Bolt-On provides one. Use it when the headset cannot reach the PC directly. See [PC Broker](#pc-broker). |
| **VRCFaceTracking module** | The headset sends Unified Expressions, eyes and pupil to a PC module. The module ships with every release. The app prompts you to install it when no module answers within 10 seconds, to update it on a major version mismatch, and when a newer module is available. See [vrcft-module/](vrcft-module/). |
| **Clean stop** | Turning tracking off unloads everything the tracking runtime loaded. Nothing stays in memory after tracking stops, and the next start re-injects quickly. |
| **Faster start and stop** | Hash caches for the engine and the app, reuse of stream generations, and a once-per-boot SELinux patch make starts and stops quicker. |
| **Lower CPU** | While tracking, cancelled timer tasks are dropped instead of waking, and broker events are written in one batch. |
| **Panel** | Home, Connection, Face, Eyes, Tongue, Controllers, Settings and Log pages. An in-app changelog. Updates without root. |
| **Diagnostics** | A Log page, and each problem is reported once with a plain-language message. |

## PC Broker

The headset-side PC Broker pairing flow is already in the original BoltOn app; the original just never
shipped a PC program for it to pair with. This is that PC program.

It is for setups where the headset cannot reach the PC by itself: routers that keep devices apart,
VPNs, double NAT, Quest Link or Air Link through CGNAT, USB-cable IPv6, or a manual address.

It relays:

- **VRChat OSC.** An OSCQuery bridge discovers VRChat, sends avatar snapshots and events to the headset,
  forwards the headset's OSC into VRChat, and returns VRChat's OSC output.
- **VRCFaceTracking (RBOF).** It forwards the headset's frames to the local RE-Bolt-On VRCFT module on UDP 9420,
  so VRCFT keeps working over the tunnel.

**Running it**

1. Run `REBoltOn.Broker.exe` on the PC that runs VRChat or the VRCFT module, and leave its window open.
   It shows a 6-digit pairing code and listens on TCP port 27295. Allow it through Windows Firewall on private networks.
2. On the headset: **Connection**, **PC Broker**, **Pair PC Broker**. Enter the code, then compare the short
   verification code on both screens and type `y` on the PC.
3. Pairing is remembered. Later sessions reconnect with nothing to type.

To pair with a token of your own instead of the code, start the broker with `--pair-token <token>` and tick
**Use CLI pairing token** on the headset.

The broker runs on Windows 10 and Windows 11. It uses TLS 1.2 or 1.3 through the built-in Windows stack: on Windows 10 the handshake uses TLS 1.2, and on Windows 11 it upgrades to 1.3. Security comes from the certificate pin and the SAS check, not from the TLS version.

**When the headset uses it**

| Setting | Meaning |
|---|---|
| Off | Never used. |
| Auto | Used when the direct connection fails. |
| Always | Used whenever it can be reached. If it cannot, the headset sends directly. |

The headset connects to the broker only while tracking is on. The user guide in the download,
`pc-broker/USER-GUIDE.md`, lists the status messages and how to fix each one.

## Install

Pair the PC Broker or the VRCFT module only if you need them, as described above.

## Status and caveats

- The PC Broker is a Windows program. It is not code-signed, so Windows may ask you to confirm it on first run.
- Tracking uses the original's native stack, with RE-Bolt-On's changes on top.
