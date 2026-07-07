# Secure Remote Workstation Deployment Manual

Welcome to the **Secure Remote Workstation Deployment Manual**. This comprehensive guide provides step-by-step instructions for establishing a high-performance, secure, and resilient remote access environment. 

This architecture connects a lightweight client (e.g., MacBook Air M4) to a powerful host (e.g., HP OMEN with RTX GPU) securely over the internet.

## 🏗 Architecture Overview

```mermaid
graph TD
    subgraph Client ["Client Device (e.g., MacBook Air M4)"]
        A[Moonlight Client]
    end

    subgraph SecurityLayer ["Security & Routing (Tailscale)"]
        B{Tailscale / WireGuard VPN}
    end

    subgraph HostNetwork ["Home Network / Local LAN"]
        C[Wake on LAN Magic Packet]
    end

    subgraph Host ["Host Workstation (HP OMEN RTX GPU)"]
        D[Sunshine Server]
        E[Windows OS & BIOS]
    end

    A -->|1. Encrypted Connection| B
    B -->|2. Secure Tunnel| HostNetwork
    HostNetwork -->|3. WoL (if asleep)| E
    HostNetwork -->|4. Stream Data| D
    D -->|5. NVENC Video Stream| A

    style A fill:#e6f7ff,stroke:#1890ff,stroke-width:2px
    style B fill:#f6ffed,stroke:#52c41a,stroke-width:2px
    style C fill:#fffb8f,stroke:#faad14,stroke-width:2px
    style D fill:#fff0f6,stroke:#eb2f96,stroke-width:2px
    style E fill:#f0f5ff,stroke:#2f54eb,stroke-width:2px
```

## 🛠 Core Components

| Component | Purpose | Open Source | Description |
| :--- | :--- | :---: | :--- |
| **Sunshine** | Remote desktop host | ✅ Yes | Self-hosted game stream host for Moonlight. |
| **Moonlight** | Remote desktop client | ✅ Yes | Client allowing streaming from a Sunshine host. |
| **Tailscale** | Secure Mesh VPN | Partial* | Zero-config VPN using WireGuard. Client is OSS, control plane is proprietary (migratable to Headscale). |
| **WireGuard** | VPN protocol | ✅ Yes | Extremely fast and modern VPN protocol. |

> [!NOTE]
> *No desktop pixels or files pass through Tailscale servers. The service is strictly for peer-to-peer connection brokering.*

## 📚 Documentation Index

The deployment is split into 10 detailed phases. It is highly recommended to follow them in order.

1. [BIOS & Windows Preparation](./docs/01-bios-and-windows-preparation.md)
2. [Sunshine Installation & Hardening](./docs/02-sunshine-installation.md)
3. [Tailscale Deployment](./docs/03-tailscale-deployment.md)
4. [Wake on LAN](./docs/04-wake-on-lan.md)
5. [Moonlight on macOS](./docs/05-moonlight-on-macos.md)
6. [Security Hardening](./docs/06-security-hardening.md)
7. [AI Workstation Optimization](./docs/07-ai-workstation-optimization.md)
8. [Cybersecurity Lab Integration](./docs/08-cybersecurity-lab-integration.md)
9. [macOS Productivity](./docs/09-macos-productivity.md)
10. [Maintenance & Disaster Recovery](./docs/10-maintenance-and-disaster-recovery.md)

---
*Generated for a Professional Remote Engineering Environment.*
