# Phase 4: Wake on LAN (WoL)

Wake on LAN allows you to remotely power on your HP OMEN from a sleep or powered-off state. Combining WoL with Tailscale allows you to wake your machine from anywhere in the world.

## 1. Windows NIC Settings

The Network Interface Card (NIC) must be allowed to wake the computer.

1. Press `Win + X` and select **Device Manager**.
2. Expand **Network adapters** and double-click your primary Ethernet adapter (e.g., Realtek PCIe GbE Family Controller).
3. Go to the **Power Management** tab:
   - Check **Allow this device to wake the computer**.
   - Check **Only allow a magic packet to wake the computer**.
4. Go to the **Advanced** tab:
   - Look for properties like **Wake on Magic Packet** and ensure it is set to `Enabled`.
   - Ensure **Energy Efficient Ethernet (EEE)** or **Green Ethernet** is `Disabled` (these often interfere with WoL).

## 2. Testing WoL Locally

Before testing remotely over Tailscale, ensure WoL works on your local network.

1. Put the HP OMEN to sleep.
2. From another device on the *same local network* (e.g., your MacBook connected to home Wi-Fi), use a WoL tool to send a magic packet to the OMEN's MAC address.
   - On macOS, you can use `brew install wakeonlan` and run `wakeonlan <MAC_ADDRESS>`.
3. Verify the OMEN wakes up.

## 3. WoL over Tailscale

Tailscale has a built-in feature to forward WoL packets. However, a sleeping machine is disconnected from Tailscale. Therefore, another active Tailscale node on the *same physical local network* as the OMEN must act as an intermediary to blast the local WoL packet.

### Setting up a Subnet Router (Optional but highly recommended)
If you have an Apple TV, a Raspberry Pi, or a NAS that is always on at home:
1. Install Tailscale on the always-on device.
2. Advertise the local subnet (e.g., `192.168.1.0/24`).
3. Approve the subnet route in the Tailscale Admin Console.

Now, you can use the Tailscale CLI or API from your MacBook to trigger the wake command. Tailscale will route the request to the subnet router, which translates it into a physical LAN broadcast.

*Alternative*: If no always-on device is available, you may have to rely on your router's built-in WoL features (if it supports remote access) or leave the OMEN running constantly.

## 4. Troubleshooting Sleep vs. Hibernate

If the machine refuses to wake up after a long period:
- Windows may have transitioned from Sleep to Hibernate.
- WoL often fails from Hibernate (`S4`) or soft-off (`S5`) depending on motherboard firmware.
- To prevent hibernation, open an elevated Command Prompt and run: `powercfg.exe /hibernate off`.

---
[⬅️ Previous: Tailscale Deployment](./03-tailscale-deployment.md) | [Next: Moonlight on macOS ➡️](./05-moonlight-on-macos.md)
