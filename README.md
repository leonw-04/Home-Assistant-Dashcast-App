# TECHO5 Dashcast – Home Assistant App repository

A Home Assistant OS app that runs the official [TECHO5 Dashcast server](https://github.com/HuskerMinion/techo5/tree/main/dashcast).

It lets TECHO5 devices such as the Echo Show 8 display Home Assistant dashboards in **Streamed** mode, including custom cards, themes and built-in Home Assistant pages.

## Install

1. In Home Assistant, open **Settings → Apps → App store**.
2. Open the menu in the top-right corner and choose **Repositories**.
3. Add this repository:

   `https://github.com/leonw-04/Home-Assistant-Dashcast-App`

4. Find **TECHO5 Dashcast** in the app store and install it.
5. Configure the Home Assistant URL, a non-administrator user's long-lived access token, and a random Dashcast key.
6. Start the app.

See [the app documentation](techo5_dashcast/DOCS.md) for the complete setup and Echo Show instructions.

## Design

- Uses the upstream `ghcr.io/huskerminion/techo5-dashcast` image as its base.
- Does not fork or modify Dashcast itself.
- Uses Home Assistant app options to pass configuration to Dashcast.
- Includes a small Chrome launcher wrapper to avoid relying on a larger Docker `/dev/shm` allocation, which the Supervisor app configuration does not expose.

## Supported architectures

- `amd64` (typical Proxmox x86-64 Home Assistant VM)
- `aarch64`

## Upstream

Dashcast is developed by [HuskerMinion](https://github.com/HuskerMinion/techo5). This repository only packages it for Home Assistant OS.

Dashcast's security guidance applies: use a dedicated Home Assistant user without administrator rights, keep TCP port 9555 on your local network, and never forward it from your router.
