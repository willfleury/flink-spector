# Host System Analysis

## Summary

The Cursor runtime environment uses a **Firecracker microVM** architecture, not standard Docker containers.

## Architecture Discovery

```
┌─────────────────────────────────────────────────────────────────┐
│  PHYSICAL HOST (Unknown - likely AWS EC2)                       │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  FIRECRACKER MICR

OVM (MicroVM Manager)                     │ │
│  │  • Launches lightweight VMs                                │ │
│  │  • KVM-based virtualization                                │ │
│  │  │                                                          │ │
│  │  └─────────────────────────────────────────────────────────┘ │
│  │                                                               │
│  │  ┌────────────────────────────────────────────────────────┐ │
│  │  │  GUEST OS (Debian 12) - Our "Host"                     │ │
│  │  │  Hostname: c9d7523bc008                                 │ │
│  │  │  Built: July 12, 2025                                   │ │
│  │  │  Uptime: 25+ days                                       │ │
│  │  │                                                          │ │
│  │  │  Services Running:                                      │ │
│  │  │  ├─ dockerd (Docker daemon)                             │ │
│  │  │  ├─ containerd                                          │ │
│  │  │  ├─ docker-socat (port 2375)                            │ │
│  │  │  └─ systemd                                             │ │
│  │  │                                                          │ │
│  │  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │  │  DOCKER CONTAINER (Ubuntu 24.04)                  │  │ │
│  │  │  │  ID: 1338014bb3222d11a6...                        │  │ │
│  │  │  │  Privileged: YES                                  │  │ │
│  │  │  │                                                    │  │ │
│  │  │  │  ├─ pod-daemon (PID 1)                            │  │ │
│  │  │  │  ├─ exec-daemon (PID 325)                         │  │ │
│  │  │  │  └─ User processes                                │  │ │
│  │  │  └──────────────────────────────────────────────────┘  │ │
│  │  └────────────────────────────────────────────────────────┘ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## Evidence

### 1. Firecracker microVM Kernel Parameters

```bash
console=ttyS0 
root=/dev/vda 
random.trust_cpu=on 
ip=172.30.0.2::172.30.0.1:255.255.255.0::eth0:off 
cgroup_enable=memory 
swapaccount=1 
systemd.unified_cgroup_hierarchy=0 
rc_cgroup_mode=hybrid 
reboot=k 
panic=1 
nomodule 
pci=off 
8250.nr_uarts=0 
i8042.noaux=1 
i8042.nomux=1 
i8042.dumbkbd=1 
clocksource=kvm-clock 
tsc=unstable 
virtio_mmio.device=4K@0xd0000000:5 
virtio_mmio.device=4K@0xd0001000:6 
virtio_mmio.device=4K@0xd0002000:7
```

**Key Indicators:**
- `virtio_mmio.device=` - Firecracker uses virtio-mmio instead of PCI
- `nomodule` - Kernel modules disabled (Firecracker security)
- `pci=off` - No PCI bus (Firecracker characteristic)
- `reboot=k panic=1` - Reboot on panic
- `clocksource=kvm-clock` - KVM virtualization

### 2. Guest OS (Debian 12 "Host")

**Installation Date**: July 12, 2025
**Purpose**: Minimal VM to run Docker
**Hostname**: `c9d7523bc008`

**Packages Installed** (from apt history):
```
Start-Date: 2025-07-12 00:17:06
Install: systemd, socat, iproute2, curl, ca-certificates, 
         gnupg, udev, iptables, iptables-persistent, kmod

Start-Date: 2025-07-12 00:17:22
Install: docker-ce, docker-ce-cli, containerd.io,
         docker-buildx-plugin, docker-compose-plugin
```

**Services Enabled at Boot:**
- `containerd.service`
- `docker.service`
- `docker-socat.service` - Exposes Docker socket on TCP 2375
- `netfilter-persistent.service`

### 3. Docker Socat Service

**Purpose**: Expose Docker socket over network for external management

**Service File**: `/etc/systemd/system/docker-socat.service`
```ini
[Unit]
Description=Expose Docker socket via TCP using socat
After=docker.service
Requires=docker.service
BindsTo=docker.service

[Service]
Type=simple
ExecStartPre=/bin/bash -c 'echo "[docker-socat] Waiting for Docker socket..." >&2; while [ ! -S /var/run/docker.sock ]; do sleep 0.1; done; echo "[docker-socat] Docker socket is ready" >&2'
ExecStart=/usr/bin/socat -d -d TCP-LISTEN:2375,reuseaddr,fork UNIX-CONNECT:/var/run/docker.sock
Restart=always
RestartSec=5
```

**Security Note**: This exposes the Docker socket without authentication on port 2375.

### 4. Container Orchestration

**How Containers Are Launched:**

From journal logs, we can see containers being created that download from S3:
```
Nov 10 11:22:59 c9d7523bc008 99620134d6c0[713]: 
  {"event":"range_probe","headers":"{\"x-amz-id-2\": \"...\", 
   \"x-amz-request-id\": \"QXQBMJMSDF92W8CJ\", ...}"}
```

This suggests:
1. **External orchestrator** connects to Docker API on port 2375
2. **Container images** stored in Amazon S3 (not Docker Hub)
3. **Custom image format** - 1.6 GB image downloaded
4. Orchestrator likely runs on the physical host (outside the microVM)

### 5. Network Configuration

**Guest OS (Debian "host")**:
- No external IP visible
- Private network only
- Docker socket exposed on 2375

**Container** (Ubuntu):
- IP: 172.30.0.2/24
- Gateway: 172.30.0.1
- DNS: 1.1.1.1 (Cloudflare)

**External Connections Observed:**
```
172.30.0.2:26053 → 192.168.24.253:36388 (exec-daemon client)
172.30.0.2:26500 → 192.168.24.253:46544 (pod-daemon client)
172.30.0.2:2375  → 192.168.23.225:49586 (Docker API client)
```

These 192.168.x.x addresses are likely:
- **Control plane** network managed by Firecracker orchestrator
- **Not** the container's local network
- Routed through the microVM network layer

## Orchestration System

### Most Likely: Custom Cursor Infrastructure

**Components:**
1. **Firecracker VMM** - MicroVM hypervisor
2. **Custom Orchestrator** - Manages lifecycle of microVMs
3. **S3 Storage** - Container images stored in S3
4. **Control Plane** - Connects to port 2375 to launch containers

**Similar To:**
- AWS Lambda (uses Firecracker)
- Fly.io (uses Firecracker)  
- GitHub Actions (uses custom orchestration)

### Why Firecracker?

**Advantages for Cursor:**
- **Fast startup** - Boots in milliseconds
- **Security** - Strong isolation (KVM + minimal kernel)
- **Density** - Many microVMs per host
- **Resource control** - CPU/memory limits
- **Snapshot/restore** - Fast environment replication

## What Launches the Container?

### Process Flow

```
1. User opens Cursor IDE
2. Cursor backend requests a workspace
3. Orchestrator launches Firecracker microVM
4. microVM boots Debian 12 with Docker
5. Orchestrator connects to :2375 (Docker API)
6. Orchestrator runs: docker run --privileged -v /workspace:/workspace ...
7. Container starts with pod-daemon as PID 1
8. pod-daemon spawns exec-daemon
9. Cursor IDE connects to ports 26500 & 26053
```

### The "Launcher"

The actual container launcher is **NOT visible from inside the microVM**. It's running on the physical host and communicates via:
- Docker API on port 2375 (socat bridge)
- Network bridge for 192.168.x.x connectivity

## Hardware Details

### MicroVM Configuration
- **CPU**: Intel Xeon, 4 vCPUs
- **Memory**: 16 GB RAM
- **Disk**: 128 GB virtio block device (/dev/vda)
- **Network**: virtio-mmio network adapter
- **Hypervisor**: KVM
- **Kernel**: 6.1.147 (custom build for Firecracker)

### Kernel Build Info
```
Linux version 6.1.147 (ubuntu@ip-10-0-0-10) 
(gcc (Ubuntu 11.4.0-1ubuntu1~22.04) 11.4.0, 
GNU ld (GNU Binutils for Ubuntu) 2.38) 
#1 SMP PREEMPT_DYNAMIC Tue Aug 5 21:01:56 UTC 2025
```

Built by: `ubuntu@ip-10-0-0-10` (likely AWS EC2 build host)

## Security Model

### Layer 1: Physical Host
- Unknown OS/configuration
- Runs Firecracker VMM
- Manages orchestration

### Layer 2: Firecracker microVM (Debian 12)
- **Isolated kernel** - No access to host kernel
- **Minimal attack surface** - No modules, no PCI
- **Controlled resources** - CPU/memory limits
- **Network isolation** - NAT/bridge only

### Layer 3: Docker Container (Ubuntu 24.04)
- **Privileged mode** - Can see microVM internals
- **Cannot escape** microVM to physical host
- **Can mount** microVM filesystems
- **Can run** Docker-in-Docker

### Security Boundaries

```
[Physical Host]
   ↕ KVM isolation (strong)
[Firecracker microVM]
   ↕ Docker namespace/cgroup (weak - privileged)
[Container] ← We are here
```

**Assessment**:
- ✅ Strong isolation from physical host
- ⚠️ Weak isolation from microVM (by design)
- ✅ Good for multi-tenant dev environments

## Comparison: Standard Docker vs This Setup

| Feature | Standard Docker | Firecracker + Docker |
|---------|----------------|---------------------|
| Isolation | Namespaces/cgroups | KVM hypervisor |
| Startup | ~seconds | ~milliseconds |
| Kernel | Shared host kernel | Dedicated guest kernel |
| Security | Process isolation | VM isolation |
| Overhead | Low | Very low |
| Use Case | Local dev | Multi-tenant cloud |

## Conclusions

### What We Found

1. **NOT** running on bare metal
2. **NOT** standard Docker container
3. **IS** Firecracker microVM running Docker
4. **Orchestrator** is external, connects via Docker API
5. **Container images** stored in Amazon S3
6. **Purpose-built** for Cursor's cloud IDE infrastructure

### Why This Architecture?

Cursor chose Firecracker + Docker because:
- ✅ **Fast** - Sub-second VM boot times
- ✅ **Secure** - Strong VM isolation
- ✅ **Scalable** - Thousands of VMs per host
- ✅ **Flexible** - Docker compatibility
- ✅ **Cost-effective** - High density

This is a **production-grade cloud development environment** similar to AWS Lambda, GitHub Codespaces, or GitPod.

## Open Questions

1. **What is the orchestrator?**
   - Custom Cursor system
   - Modified containerd/firecracker
   - Open source project?

2. **Where is the physical host?**
   - AWS (likely, based on S3 usage)
   - On-premise datacenter
   - Other cloud provider

3. **How are images built?**
   - Custom pipeline
   - Stored in S3 as tarballs
   - 1.6+ GB custom images

4. **What manages lifecycle?**
   - Custom control plane
   - Kubernetes-like orchestrator
   - Proprietary Cursor infrastructure

These details are not visible from inside the microVM.
