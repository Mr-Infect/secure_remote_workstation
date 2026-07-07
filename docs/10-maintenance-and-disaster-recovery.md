# Phase 10: Maintenance & Disaster Recovery

A remote workstation is useless if it crashes while you are hundreds of miles away and cannot be recovered. Robust maintenance and recovery strategies are essential.

## 1. Automated Backups

1. **File History/OneDrive**: Use Windows File History to back up critical documents and configurations to an external drive, or sync them to OneDrive/Google Drive.
2. **System Image**: Use a tool like Macrium Reflect or Veeam Agent for Microsoft Windows (Free) to take regular, automated image-based backups of the OS drive. If an update breaks the system, you can restore it completely.

## 2. Remote Reboot & Recovery

- If Windows freezes but the kernel is still somewhat responsive, you can try SSHing into the machine and running:
  ```powershell
  Restart-Computer -Force
  ```
- If the machine completely blue-screens (BSOD), Windows is usually configured to reboot automatically. Ensure this is enabled in **Advanced System Settings > Startup and Recovery**.
- **Hardware Level**: For true enterprise reliability, a PiKVM (Raspberry Pi KVM) or a smart plug (to force a hard power cycle followed by BIOS "Power On after AC Loss") is the ultimate fallback if WoL and software reboots fail.

## 3. Update Management

- **Windows Updates**: Schedule these to run automatically at night. Note that major feature updates might reset some power settings (like Fast Startup), breaking WoL. Always verify WoL locally before a major trip.
- **Sunshine Updates**: Check the GitHub releases periodically. Updating Sunshine usually requires a brief interruption of service.
- **Tailscale Updates**: Tailscale can be set to auto-update in its preferences. This is highly recommended to receive the latest security patches.

## 4. Performance Monitoring

To ensure your machine isn't overheating while running unsupervised:
- Install a tool like HWiNFO64 or MSI Afterburner.
- Set up alerts for GPU/CPU temperatures if you are running long, unattended AI training jobs or rendering tasks.
- You can check Task Manager over SSH (via PowerShell's `Get-Process`) or by opening a quick Moonlight session.

---

> [!TIP]
> **Final Checklist Before Traveling:**
> 1. Test Wake on LAN via Tailscale using a cellular hotspot (disconnected from home Wi-Fi).
> 2. Test Moonlight connection.
> 3. Verify Tailscale is set to "Run Unattended".
> 4. Ensure no physical media (USB drives) is required to boot.

---
[⬅️ Previous: macOS Productivity](./09-macos-productivity.md) | [Return to Main Menu 🏠](../README.md)
