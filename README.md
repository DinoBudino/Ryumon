<p align="center">
  <img src="https://raw.githubusercontent.com/DinoBudino/ryumon-releases/main/ryumon.svg" width="88" alt="">
</p>

<h1 align="center">ryūmon</h1>

<p align="center">your environment swims with you</p>

<p align="center">
  <img src="page/welcome.gif" width="300" alt="The app opening: ASCII koi gather into the ryūmon ensō, then the welcome with three steps">
</p>

Your PC's projects on your phone: files, git, terminal, databases, previews and the AI that codes for you. The phone talks to your own PC, encrypted, on your home network or through Tailscale. No account, no cloud in between.

<table align="center">
  <tr>
    <td align="center"><img src="page/first-project.gif" width="230" alt="Right after pairing, the projects found on the PC, one tap to add"></td>
    <td align="center"><img src="page/git.png" width="230" alt="A project's git: branch, fetch, pull, push and history"></td>
    <td align="center"><img src="page/terminal.png" width="230" alt="The PC's terminal on the phone"></td>
  </tr>
  <tr>
    <td align="center">your projects, found for you</td>
    <td align="center">git in one tap</td>
    <td align="center">a real terminal</td>
  </tr>
</table>

## 1. Install it on your PC

**Windows 10 or 11**

[Download RyumonSetup.exe](https://github.com/DinoBudino/ryumon-releases/releases/latest/download/RyumonSetup.exe), open it and follow the steps. It asks once for permission to let your phone through the Windows firewall.

Windows may say *"Windows protected your PC"*, because the setup is not signed yet: choose **More info**, then **Run anyway**.

**Linux** (64-bit, with systemd: Ubuntu, Fedora, Arch, Mint…)

Open a terminal and paste:

```
curl -fsSL https://github.com/DinoBudino/ryumon-releases/releases/latest/download/install-linux.sh | bash
```

It installs for your user (no root), starts by itself with your session, and asks once about the firewall if yours is on.

## 2. Install the app on your phone (Android 8 or later)

On the phone, [download ryumon.apk](https://github.com/DinoBudino/ryumon-releases/releases/latest/download/ryumon.apk) and open it. Android asks to allow installing apps from your browser the first time: allow it, then install.

## 3. Pair them

On the PC, open **Ryūmon** from the Start menu or the application menu. In the app, tap **scan qr** and point the phone at the code. The app then shows the projects it found on the PC: tap one and you are in.

<p align="center">
  <img src="page/panel.png" width="720" alt="The Ryūmon panel on the PC: what is left to do, the projects and the paired phones">
</p>

Keep the phone on the same Wi-Fi as the PC. To use it away from home, install [Tailscale](https://tailscale.com/download) on both and sign in with the same account; the app picks up the PC's Tailscale address the next time it connects at home.

## Updates

The PC updates itself when a new version is out, while you are not using it. The app tells you when there is a new version and installs it with one tap.

## Privacy

Everything stays between your phone and your PC. Ryūmon has no servers and no account; the only thing it fetches from the internet is the update check on this page. (The AI tools you use on your PC, such as Claude Code or OpenCode, talk to their own services as they always do.) Connections are encrypted with the PC's own certificate, which the phone learns when it pairs.

## Uninstall

- **Windows:** Settings → Apps → Ryūmon → Uninstall.
- **Linux:** `~/.local/lib/ryumon/uninstall.sh` (add `--purge` to also delete settings and paired phones).
- **Phone:** uninstall the app as any other.

---

All versions and their changes: [releases](https://github.com/DinoBudino/ryumon-releases/releases).
