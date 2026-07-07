# Phase 5: Moonlight on macOS

Moonlight is the client application you will run on your MacBook Air M4 to receive the video stream and send inputs to the host.

## 1. Installation

1. Download Moonlight for macOS from the [Moonlight website](https://moonlight-stream.org/).
2. Drag the application to your `Applications` folder.

## 2. Pairing with Sunshine

1. Ensure Tailscale is connected on both devices.
2. Open Moonlight on the MacBook.
3. Click the `+` button in the top right to manually add a PC.
4. Enter the Tailscale IP address (or MagicDNS name) of the HP OMEN.
5. Moonlight will display a PIN.
6. Open the Sunshine Web UI on the host (or tunnel into it securely). Go to **PIN**, enter the PIN from Moonlight, and pair.

## 3. Video and Streaming Configuration

To maximize the visual fidelity and performance on the M4 MacBook Air:

1. Click the **Settings** gear in Moonlight.
2. **Resolution**: Set to the native resolution of your MacBook Air (e.g., `2560x1600`) to avoid scaling artifacts.
3. **FPS**: Set to `60 FPS` (or `120 FPS` if you are using an external high-refresh-rate monitor).
4. **Video Bitrate**: 
   - Over a stable 5G/Wi-Fi 6 connection via Tailscale, `30 - 50 Mbps` provides excellent quality for desktop work and 3D applications.
   - For coding and text-heavy work, lower bitrates (`10 - 20 Mbps`) are perfectly fine and save bandwidth.
5. **Video Codec**: 
   - Choose `HEVC (H.265)` or `AV1`. The M4 chip has hardware decoding for both. AV1 offers the best quality-to-bitrate ratio, provided your RTX GPU on the host supports AV1 encoding (RTX 40-series). Otherwise, stick to HEVC.
6. **V-Sync**: Keep `On` for a tear-free experience.
7. **Window Mode**: Choose `Full Screen` for an immersive, native-feeling experience.

## 4. Input Configuration

- **Optimize mouse for remote desktop instead of games**: Check this setting. It changes how relative mouse movements are handled, vastly improving precision for productivity tasks and 3D modeling workflows.
- **Trackpad Scrolling**: macOS trackpad scrolling is supported natively through Moonlight.
- **Keyboard Shortcuts**: macOS uses `Cmd` while Windows uses `Ctrl`. Consider using a tool like [PowerToys](https://learn.microsoft.com/en-us/windows/powertoys/) on the Windows host to remap keys, or use Moonlight's built-in options to swap Cmd and Ctrl.

> [!TIP]
> Swipe between full-screen spaces on your MacBook. Put Moonlight in its own space so you can swipe seamlessly between your local macOS environment and your remote Windows workstation.

---
[⬅️ Previous: Wake on LAN](./04-wake-on-lan.md) | [Next: Security Hardening ➡️](./06-security-hardening.md)
