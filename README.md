# RE-Bolt-On

Face, eye and tongue tracking companion for **Meta Quest Pro**.

RE-Bolt-On runs on the headset and sends tracking to your streaming app (Virtual Desktop,
WiVRn, Steam Link, ALVR) or straight to VRChat, ChilloutVR and Resonite over OSC.

## Features

- Separate Face, Eyes and Tongue switches, applied live
- Tongue tracking with calibration profiles and a live preview
- Independent eye gaze and pupil dilation, with a live eye view
- Direct OSC output with per-channel muting and filters
- Legacy SRanipal and v2 (Unified Expressions) parameters
- Optional start with your streaming app
- In-app updates from this repository's releases

## Requirements

- Meta Quest Pro
- Root access (Magisk)

## Install

1. Download `RE-Bolt-On.apk` from the latest [release](../../releases/latest).
2. If the original BoltOn app is installed, uninstall it first.
3. Install with `adb install RE-Bolt-On.apk`.
4. Open RE-Bolt-On and allow root access when Magisk asks.

Later versions install from inside the app (Settings → App updates).

## Notice

RE-Bolt-On is an independent, unofficial project. It is not affiliated with, endorsed by or
supported by the authors of BoltOn, by Meta, or by any streaming app or social VR platform
named here. All product names and trademarks belong to their owners and are used only to
describe compatibility.

This project was made for interoperability, research and personal, non-commercial use, so
that Quest Pro owners can keep using hardware they own with the apps they choose. It is
offered in good faith as fair use. This repository publishes release builds and
documentation only; it does not distribute the original BoltOn application.

The software is provided "as is", without warranty of any kind. Rooting and modifying your
headset is at your own risk.

## Third-party software

The app includes Frida (core and Gum), LIEF, CEL and Tabler Icons. Their licences ship
inside the app and are listed under Settings → About.
