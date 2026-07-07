# Phase 3: Tailscale Deployment

Tailscale provides the secure, zero-configuration WireGuard mesh network that connects your MacBook to your HP OMEN without exposing any ports on your home router.

## 1. Account Creation & Setup

1. Go to [Tailscale.com](https://tailscale.com) and create an account (using Google, Microsoft, GitHub, or Apple SSO).
2. Download the Tailscale client for both your **HP OMEN (Windows)** and your **MacBook Air M4 (macOS)**.

## 2. Device Enrollment

1. Install Tailscale on the HP OMEN, log in, and authorize the device.
2. Install Tailscale on the MacBook, log in, and authorize the device.
3. Verify in the Tailscale Admin Console that both devices appear under the **Machines** tab and show as "Connected."

## 3. MagicDNS & IP Addressing

Tailscale automatically assigns each device a stable `100.x.y.z` IP address and a MagicDNS name (e.g., `omen.tailnet-name.ts.net`).

- You can use the Tailscale IP of the HP OMEN to connect via Moonlight, bypassing the need to know your home's public IP address.
- MagicDNS allows you to simply type the machine name (e.g., `omen`) instead of the IP address, which is highly recommended for convenience.

## 4. ACL Policies (Security)

By default, Tailscale allows all devices on your Tailnet to talk to each other. For a professional setup, we implement **Access Control Lists (ACLs)** to adhere to the principle of least privilege.

1. Open the Tailscale Admin Console and navigate to **Access Controls**.
2. Restrict access so only your MacBook can access the specific ports required for Sunshine on the HP OMEN.

Example snippet for `tailscale.acl`:
```json
{
  "acls": [
    // Allow MacBook to access Sunshine ports on the OMEN
    {
      "action": "accept",
      "src": ["macbook"],
      "dst": ["omen:47984,47989,47998,47999,48000,48002,48010"]
    }
  ]
}
```

## 5. Unattended Access (Windows)

For the HP OMEN to reconnect to Tailscale immediately upon booting (before you log into Windows), you must enable **Run Unattended**.

1. On the HP OMEN, click the Tailscale icon in the system tray.
2. Go to **Preferences**.
3. Check **Run Unattended**.
4. Authenticate as an Administrator if prompted.

> [!WARNING]
> Do NOT use Tailscale Funnel or Serve for this setup. Those features expose services to the public internet, completely defeating the purpose of the private mesh VPN.

---
[⬅️ Previous: Sunshine Installation & Hardening](./02-sunshine-installation.md) | [Next: Wake on LAN ➡️](./04-wake-on-lan.md)
