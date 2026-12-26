<h1 align="center">server-x</h1>

<p align="center"><b>Turn an Android phone into your own server.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-8%2B-00f0ff">
  <img src="https://img.shields.io/badge/root-not%20needed-00f0ff">
  <img src="https://img.shields.io/badge/license-GPL--3.0-ff2e63">
  <img src="https://img.shields.io/badge/UI-cyberpunk-00f0ff">
</p>

---

That old phone in a drawer still has a CPU, storage, Wi-Fi and a battery. **server-x** turns it
into a self-hosted server you control — file sharing, media, web apps, SSH and more — with a
neon **cyberpunk** dashboard. Install one APK, start the server, open the dashboard. **No root.**

## Features

- **SSH & SFTP** — shell into the phone and move files, powered by a bundled `sshd`.
- **Web hosting** — serve sites and apps with a bundled Caddy server.
- **Media & files** — run media servers and use USB drives / SD cards as a NAS.
- **Reach it from anywhere** — a public HTTPS address via **Cloudflare Tunnel** or **Tailscale Funnel**, built in.
- **Cyberpunk dashboard** — a web dashboard that defaults to a neon cyan-on-black theme.
- **No root, no Termux** — runs on an unmodified Android 8+ phone.

## Build the APK

server-x builds in GitHub Actions. Push to `main` and the **Build** workflow compiles the
native daemons (sshd, Caddy, Cloudflare Tunnel, Tailscale, proot, ffmpeg) and produces the APK.

1. Open the **Actions** tab and wait for the latest **Build** run to finish.
2. Download the **`homedroid-apks`** artifact — it contains the **arm64-v8a** release APK.
3. Install it on a 64-bit ARM phone:
   ```sh
   adb install app-arm64-v8a-release.apk
   ```

To build locally you need a Linux toolchain (Android NDK + Go); see `native/build-all.sh`.

## Use it

1. Open **server-x** on the phone and start the server.
2. Open the dashboard in a browser (it comes up in the cyberpunk theme).
3. Install the modules you want from their cards.
4. To reach it off your home network, enable **Cloudflare Tunnel** or **Tailscale Funnel** in the app.

## Public landing page (Vercel)

The `serverx-web/` folder is a small static landing page you can deploy on **Vercel**. It links to
your phone's tunnel URL and shows whether the server is reachable. See `serverx-web/README.md`.

> Vercel hosts the *page*; the server itself runs on your phone. Vercel can't host the server —
> the phone is made public by the tunnel, and the page simply points at it.

## License

server-x is free software under the **GNU GPL-3.0** — see [`LICENSE`](LICENSE).

It is based on the open-source [Homedroid](https://github.com/sudiptacmd/homedroid) project
(GPL-3.0). Bundled components (Caddy, cloudflared, Tailscale, proot, ffmpeg and others) keep
their own licenses; see [`THIRD_PARTY.md`](THIRD_PARTY.md).
