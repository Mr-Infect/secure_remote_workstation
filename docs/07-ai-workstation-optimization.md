# Phase 7: AI Workstation Optimization

With an RTX GPU, your HP OMEN is highly capable of running local Large Language Models (LLMs), machine learning workloads, and AI development environments.

## 1. WSL2 (Windows Subsystem for Linux)

WSL2 is the foundation for most modern AI development on Windows.

1. Open an elevated PowerShell prompt.
2. Run `wsl --install`.
3. Reboot if required. This installs the default Ubuntu distribution.
4. The Windows NVIDIA drivers automatically pass through CUDA support to the WSL2 kernel. *Do not install a separate Linux NVIDIA driver inside WSL.*

## 2. CUDA Toolkit

For direct Windows AI development outside of WSL2:
1. Download the **CUDA Toolkit** from NVIDIA's developer site.
2. Follow the standard installation.
3. Add the CUDA binaries to your System `PATH` variable.

## 3. Docker Desktop

Docker is essential for containerized AI workflows.

1. Install **Docker Desktop** for Windows.
2. In Docker Desktop settings, ensure **Use the WSL 2 based engine** is checked.
3. This allows containers running in Docker to access the host's GPU seamlessly.

## 4. Running Local LLMs (Ollama)

Ollama is the easiest way to run models like Llama 3 or Mistral locally.

1. Download **Ollama** for Windows.
2. Open PowerShell and run: `ollama run llama3`.
3. Ollama will automatically utilize the RTX GPU.

### Headless AI Services
To expose Ollama to your Tailnet so you can query the API directly from your MacBook without streaming the desktop:
1. Edit the Windows Environment Variables. Add `OLLAMA_HOST=0.0.0.0` to bind to all interfaces.
2. In Windows Firewall, allow inbound TCP port `11434` *only* from the Tailscale subnet (`100.64.0.0/10`).
3. Now, your MacBook can send API requests to `http://omen:11434/api/generate` securely over the VPN.

## 5. GPU Scheduling and Memory Tuning

- **Hardware-Accelerated GPU Scheduling**: Ensure this is turned `On` in Windows Settings (System > Display > Graphics > Change default graphics settings). It reduces latency and improves performance for both streaming and compute.
- **Large Model Workflows**: If you run out of VRAM (Video RAM), Windows can use system RAM as shared memory. While slower, it prevents crashes. Ensure your HP OMEN has at least 32GB (preferably 64GB) of fast system RAM to support offloading from the GPU.

---
[⬅️ Previous: Security Hardening](./06-security-hardening.md) | [Next: Cybersecurity Lab Integration ➡️](./08-cybersecurity-lab-integration.md)
