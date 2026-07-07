# Phase 1: BIOS & Windows Preparation

This phase ensures your HP OMEN workstation is configured at the hardware and operating system levels to allow seamless remote awakening, security, and sustained performance.

## 1. BIOS Configuration (HP OMEN)

Access your BIOS by pressing `F10` during startup.

### Essential Settings
- **Secure Boot**: Keep `Enabled` (Required for Windows 11 and modern security standards).
- **TPM (Trusted Platform Module)**: Ensure it is `Enabled`.
- **Power Management**:
  - **Wake on LAN (WoL)**: Set to `Enabled`. This is critical for waking the machine remotely.
  - **Modern Standby vs. S3 Sleep**: If available, test Modern Standby. S3 Sleep is traditional but often causes issues with some WoL configurations. Use S3 if Modern Standby fails to wake correctly.
  - **Fast Startup (BIOS/OS level)**: Some systems require Fast Startup to be disabled for WoL from an S5 (power off) state to work reliably.

### Verification Checkpoint
> [!IMPORTANT]
> Save changes and restart. Enter Windows to confirm the system boots normally with these settings.

---

## 2. Windows Power Settings

Windows power management must be tuned so the machine goes to sleep when idle but remains capable of waking up.

### Power Plan Tuning
1. Open **Control Panel > Hardware and Sound > Power Options**.
2. Select **High Performance** (or **Ultimate Performance**).
3. Click **Change plan settings**.
4. Set **Put the computer to sleep** to an appropriate time (e.g., `30 minutes` or `1 hour`).
5. Click **Change advanced power settings**:
   - **PCI Express > Link State Power Management**: Set to `Off` (prevents GPU/NIC from dropping connections unexpectedly).
   - **Hard disk > Turn off hard disk after**: Set to `0` (Never) for SSDs.
   - **Sleep > Allow hybrid sleep**: Set to `Off`.
   - **Sleep > Allow wake timers**: Set to `Enable`.

### Disabling Windows Fast Startup
1. In Power Options, click **Choose what the power buttons do**.
2. Click **Change settings that are currently unavailable**.
3. Uncheck **Turn on fast startup (recommended)**.
4. Save changes.

---

## 3. Network Configuration

You need a static or reserved IP for your HP OMEN on your local network to reliably route Magic Packets (WoL) and internal traffic before Tailscale takes over.

### DHCP IP Planning
- Log into your home router.
- Locate the **DHCP Reservation** or **Static IP** section.
- Assign a static IP (e.g., `192.168.1.50`) to the HP OMEN's MAC address (Ethernet is strongly recommended over Wi-Fi for streaming).

---

## 4. NVIDIA Driver Setup

Optimal streaming relies heavily on the RTX GPU's NVENC encoder.

1. Download the latest **NVIDIA Studio Drivers** (recommended for stability) or **Game Ready Drivers** from the official NVIDIA website.
2. Perform a Custom Installation.
3. Check **Perform a clean installation**.
4. (Optional) If you don't use GeForce Experience, you can uncheck it to minimize background overhead.

> [!TIP]
> Ensure the monitor connected to your HP OMEN is turned on or use a dummy HDMI/DisplayPort plug. Sunshine requires an active display output to capture the screen effectively.

---
[⬅️ Back to Main Menu](../README.md) | [Next: Sunshine Installation & Hardening ➡️](./02-sunshine-installation.md)
