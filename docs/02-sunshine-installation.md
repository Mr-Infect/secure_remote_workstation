# Phase 2: Sunshine Installation & Hardening

Sunshine is a self-hosted, open-source game stream host for Moonlight. It replaces NVIDIA GameStream and offers better compatibility and features.

## 1. Installing Sunshine

1. Download the latest Windows release from the [Sunshine GitHub Releases](https://github.com/LizardByte/Sunshine/releases).
2. Run the installer (`sunshine-windows-installer.exe`).
3. During installation, ensure the option to **Install Sunshine as a Service** is checked. This ensures Sunshine runs in the background and is available at the login screen.

## 2. Initial Configuration & Credentials

1. Open a web browser on the HP OMEN and navigate to `https://localhost:47990`.
2. Accept the self-signed certificate warning (this is normal and safe since you are connecting locally).
3. Set up a secure **Username** and **Password** when prompted. 
   - *Note: These credentials are used to access the Sunshine web interface, not for the Moonlight connection.*
4. Log in to the web interface.

## 3. Hardening and HTTPS Configuration

Out of the box, Sunshine uses self-signed certificates. For a secure deployment:

- **Disable UPnP**: In the Sunshine UI, go to **Configuration > Advanced**. Find `upnp` and set it to `Disabled`. We will use Tailscale for secure routing, so we do not want to expose Sunshine to the public internet via the router.

## 4. RTX NVENC Optimization

To ensure the highest quality streaming with minimal latency, configure the video encoder:

1. In the Sunshine UI, go to **Configuration > Audio/Video**.
2. **Encoder**: Ensure `nvenc` (NVIDIA Encoder) is selected or prioritized.
3. **NVENC Preset**: Set to `P4` (good balance) or `P1` (lowest latency, slightly lower quality). Test to see what works best for your network.
4. **Rate Control**: Set to `CBR` (Constant Bitrate) for consistent stream quality.

## 5. Virtual Display & Multi-Monitor Support (Optional)

If you don't want to leave a physical monitor turned on, or if your MacBook Air has a different aspect ratio than your OMEN monitor:

- **Virtual Display Driver**: Consider installing a virtual display driver (like [IddSampleDriver](https://github.com/roshkins/IddSampleDriver)) to create a virtual monitor that matches your MacBook's native resolution (e.g., 2560x1600 or similar 16:10 aspect ratio).
- **Sunshine Resolution Match**: In Sunshine, you can configure scripts to change the host resolution to match the client resolution upon connection.

## 6. Windows Firewall Rules

If Sunshine doesn't automatically configure the firewall, or if you are locking it down, ensure the following ports are open for the Tailscale interface:
- TCP: `47984`, `47989`, `48010`
- UDP: `47998`, `47999`, `48000`, `48002`, `48010`

> [!CAUTION]
> In Phase 6 (Security Hardening), we will restrict these rules to *only* allow traffic from the Tailscale subnet (`100.x.y.z`), blocking all access from the local LAN or the public internet.

---
[⬅️ Previous: BIOS & Windows Preparation](./01-bios-and-windows-preparation.md) | [Next: Tailscale Deployment ➡️](./03-tailscale-deployment.md)
