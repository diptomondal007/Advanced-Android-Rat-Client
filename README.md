# Advanced-Android-Rat-Client

An educational Android client written in Java, built in 2020 to study Android background
services, socket communication, and how remote-administration apps are structured. It is
the client half of a two-part learning project; the Go server lives at
[advanced-rat-server](https://github.com/diptomondal007/advanced-rat-server).

This was a student project for learning the Android service lifecycle, permissions, and
client-server networking. It is shared for reference and study only.

## What it does

On a device you own and control, the app connects to the companion server and
demonstrates:

- A long-running background service and process-restart handling
- Socket communication with a remote server
- Responding to operator commands (file listing, device info, and similar)

## Build

1. Open the project in Android Studio.
2. Set your server IP address in `IOSocket.java`.
3. Build the APK and install it on a device you own and are testing with.

## Intended use and disclaimer

This project is for **education and authorized security research only** — on devices you
own, or where you have the owner's explicit written permission. Installing monitoring or
remote-administration software on someone's device without their consent is illegal in
most jurisdictions. The author does not endorse or take responsibility for any misuse.
