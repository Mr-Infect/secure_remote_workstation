# Phase 9: macOS Productivity Integration

While Moonlight provides a full desktop experience, sometimes you only need to interact with files, code, or terminal sessions on the HP OMEN without streaming the entire GUI.

## 1. VS Code Remote Development

The most efficient way to code on the HP OMEN from your MacBook Air is using the VS Code Remote - SSH extension.

1. **On Windows (OMEN)**: Install the OpenSSH Server via "Optional Features" in Windows Settings.
2. Start the `sshd` service and set it to Automatic.
3. Allow port `22` in the Windows Firewall *only* for the Tailscale subnet (`100.64.0.0/10`).
4. **On macOS (MacBook)**: Open VS Code, install the **Remote - SSH** extension.
5. Connect to the host using `ssh username@omen.tailnet-name.ts.net`.
6. You can now edit code, run terminals, and use the RTX GPU for compilation/execution entirely within the native macOS VS Code window.

## 2. Windows Terminal via SSH

For pure command-line tasks, open the native macOS Terminal or iTerm2 and run:
```bash
ssh username@omen
```
This drops you straight into PowerShell or CMD on the Windows machine. You can use this to manage Docker containers, start/stop services, or check system health without launching Moonlight.

## 3. File Synchronization & SMB Shares

To access files directly from the macOS Finder:

1. **On Windows (OMEN)**: Right-click a folder you want to share, select **Properties > Sharing > Advanced Sharing**. Check **Share this folder**.
2. Click **Permissions** and ensure your Windows user has Full Control.
3. In Windows Firewall, ensure File and Printer Sharing (SMB-In) is allowed for the Tailscale subnet.
4. **On macOS (MacBook)**: Open Finder. Press `Cmd + K` (Connect to Server).
5. Enter `smb://omen/ShareName`.
6. Authenticate with your Windows credentials.
7. The remote folder will mount as a local drive on your MacBook.

## 4. Clipboard Sharing

- **Inside Moonlight**: Text clipboard sharing works natively. You can copy text on macOS and paste it into the Windows desktop, and vice versa.
- **Outside Moonlight**: Tools like [Barrier](https://github.com/debauchee/barrier) or [Synergy](https://symless.com/synergy) can be routed over Tailscale if you have both laptops physically next to each other on a desk, allowing seamless mouse and clipboard sharing across the network.

---
[⬅️ Previous: Cybersecurity Lab Integration](./08-cybersecurity-lab-integration.md) | [Next: Maintenance & Disaster Recovery ➡️](./10-maintenance-and-disaster-recovery.md)
