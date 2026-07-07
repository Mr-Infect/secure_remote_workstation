# Phase 8: Cybersecurity Lab Integration

The HP OMEN can act as a powerful host for a nested cybersecurity lab, allowing you to run vulnerable VMs, Kali Linux, and analysis tools securely.

## 1. Hypervisor Selection

For running security VMs alongside WSL2 and Docker, **Hyper-V** (native to Windows Pro) or **VMware Workstation Pro** (now free for personal use) are the best choices. VirtualBox is an alternative but can conflict with WSL2's use of Hyper-V.

## 2. Networking and Isolation

The most critical part of a security lab is preventing malware from escaping into your home network or Tailnet.

### Hyper-V Virtual Switches
1. Open **Hyper-V Manager**.
2. Open **Virtual Switch Manager**.
3. Create a **Private Virtual Switch**. This switch allows VMs to communicate with each other but *not* with the host OS or the physical network.
4. Use this switch for Malware Analysis (REMnux, FlareVM) or vulnerable targets (Metasploitable, Windows Server trials).

### Routing Kali through Tailscale
If you want to run pentests from Kali against external targets while masking your home IP, or if you want to SSH into Kali directly from your MacBook:
1. Create an **Internal Virtual Switch** (allowing host-to-VM communication).
2. Install Tailscale *inside* the Kali Linux VM.
3. Authenticate the VM. You can now SSH directly to `kali.tailnet-name.ts.net` from your MacBook, completely bypassing the Windows GUI.

## 3. Windows Sandbox

For quick, disposable analysis of suspicious files downloaded remotely:
1. Enable **Windows Sandbox** via "Turn Windows features on or off".
2. It spins up an isolated, ephemeral Windows environment in seconds.
3. Once closed, all data is permanently destroyed.

## 4. Packet Capture and Promiscuous Mode

If you run Wireshark on the host to capture traffic passing through the Tailnet interface:
1. Ensure Npcap (installed with Wireshark) is configured to support loopback traffic and 802.11 monitor mode if required.
2. Note that Tailscale traffic is fully encrypted (WireGuard). You will only see encrypted UDP packets on port 41641 unless you capture on the virtual Tailscale interface itself (which shows the decrypted internal traffic).

> [!CAUTION]
> Never bridge a vulnerable VM directly to your physical network adapter. Always use NAT or Private/Host-only networks.

---
[⬅️ Previous: AI Workstation Optimization](./07-ai-workstation-optimization.md) | [Next: macOS Productivity ➡️](./09-macos-productivity.md)
