# Phase 6: Security Hardening

Since this workstation acts as a remote powerhouse and potentially holds sensitive code or data, strong security measures are non-negotiable. 

## 1. Restricting Sunshine to the Tailscale Interface

By default, Sunshine binds to all network interfaces (`0.0.0.0`). This means anyone on your local network could attempt to connect. We must restrict Sunshine so it only listens on the Tailscale interface.

1. Open the Tailscale app on Windows and note your `100.x.y.z` IP address.
2. Open the Sunshine Web UI.
3. Go to **Configuration > Advanced**.
4. Find the **Address** setting (it usually defaults to blank or `0.0.0.0`).
5. Change it to your Tailscale IP (e.g., `100.10.20.30`).
6. Restart Sunshine.

> [!WARNING]
> After this change, the Sunshine Web UI will *only* be accessible via `https://100.x.y.z:47990`.

## 2. Windows Firewall Lockdown

We must ensure that no unauthorized traffic can reach the machine.

1. Open **Windows Defender Firewall with Advanced Security**.
2. Go to **Inbound Rules**.
3. Locate the rules created for Sunshine.
4. Double-click each Sunshine rule and go to the **Scope** tab.
5. Under **Remote IP address**, select **These IP addresses**.
6. Add the Tailscale subnet: `100.64.0.0/10`.
7. This drops all packets destined for Sunshine unless they originated from within the Tailnet.

## 3. Data Encryption (BitLocker)

Physical security is just as important. If the HP OMEN is stolen from your home, the data must remain inaccessible.

1. Search for **Manage BitLocker** in the Windows Start menu.
2. Turn on BitLocker for the OS drive (`C:`).
3. Choose how to unlock the drive at startup.
   - *Note on remote reboots:* If you require a PIN at startup, a remote reboot will stall before Windows loads, preventing Tailscale and Sunshine from starting. For a headless remote workstation, rely on the **TPM** to unlock the drive automatically, and rely on strong Windows user passwords.
4. Save the recovery key to a secure, separate location (e.g., a password manager or printed in a safe).

## 4. Account Security & MFA

- **Local Accounts:** Avoid using Microsoft Accounts if you want to eliminate cloud dependencies. Use a strong, localized Administrator password.
- **Credential Guard:** Enable Windows Defender Credential Guard to protect NTLM password hashes and Kerberos Ticket Granting Tickets.
- **Tailscale MFA:** Ensure your Tailscale Identity Provider (Google, GitHub, etc.) enforces strict Multi-Factor Authentication (MFA) and hardware security keys (like YubiKey) if possible. Since Tailscale provides access to your internal network, securing the SSO provider is paramount.

---
[⬅️ Previous: Moonlight on macOS](./05-moonlight-on-macos.md) | [Next: AI Workstation Optimization ➡️](./07-ai-workstation-optimization.md)
