# MicroVM Unique Identifiers

## Primary Identifier

**MicroVM Machine ID:**
```
6e36bc5dc1e547beae093c26891eed0f
```

**MicroVM Hostname:**
```
c9d7523bc008
```

## All Available Identifiers

| Identifier | Value | Persistence | Location |
|-----------|-------|-------------|----------|
| **Machine ID** | `6e36bc5dc1e547beae093c26891eed0f` | Permanent | Debian layer |
| **Hostname** | `c9d7523bc008` | Permanent | Debian layer |
| **Boot ID** | `bdbf54cd-7da5-489d-b46c-5a85d670b845` | Per-boot | Changes on reboot |
| **Container ID** | `1338014bb3222d11a6217b0b780bb06f07a2fbba6d2e6e0cea55199ee13ab60f` | Per-session | Our workspace |
| **MAC Address** | `82:2b:38:3d:bc:d0` | Session | Network adapter |
| **IP Address** | `172.30.0.2/24` | Session | Assigned by orchestrator |

## Container Discovery on MicroVM

### Findings

**Containers visible to Debian microVM's Docker daemon: 3**

These are Docker-in-Docker containers we created for testing:

1. **7c353d4acfde073a93fdde5c4dedfbdf219630079931ff33d879dc09a1c27648**
   - Image: hello-world
   - Status: Exited (0)
   - Created: 2025-11-10T11:27:48Z
   - Name: trusting_solomon

2. **da1430841063be31d3236512e576fe57fe169382095380203094a961691fafe5**
   - Image: hello-world
   - Status: Exited (0)
   - Created: 2025-11-10T11:27:01Z
   - Name: clever_khayyam

3. **96bb2baebca213e60bf8045514ed1db00647915b7e96fa8def7c5c6478329739**
   - Image: hello-world
   - Status: Exited (0)
   - Created: 2025-11-10T11:25:57Z
   - Name: cool_pare

## Critical Discovery: The Nested Mystery

### The Problem

Our container's root filesystem uses overlay2 storage:
```
overlay on / 
lowerdir=/var/lib/docker/overlay2/l/5CMZVQXZW26Q7FRJ6GD3VX4CGH
upperdir=/var/lib/docker/overlay2/860495a76329c55375c480ba34caf84515691dee1ebdf6c4f1cffcf8c4d9227e/diff
```

**BUT**: This path `/var/lib/docker/overlay2/` does NOT exist on the Debian 12 "microVM" we can access!

### What We Checked

✅ Mounted /dev/vda (the Debian "microVM" root filesystem)
✅ Checked `/mnt/host/var/lib/docker/` - EXISTS but mostly empty
✅ Checked `/mnt/host/var/lib/docker/overlay2/` - DOESN'T EXIST
✅ Checked `/mnt/host/var/lib/docker/containers/` - DOESN'T EXIST

### The Conclusion

There are **THREE layers**, not two:

```
┌──────────────────────────────────────────────────────┐
│  Layer 1: REAL Physical Host (Unknown OS)           │
│  • Runs Docker with overlay2 storage                 │
│  • Storage: /var/lib/docker/overlay2/...             │
│  • This is where our container metadata lives        │
│  • We CANNOT access this layer                       │
│  │                                                    │
│  │  ┌─────────────────────────────────────────────┐  │
│  │  │  Layer 2: Firecracker "MicroVM" / Container │  │
│  │  │  • OS: Debian 12 (c9d7523bc008)             │  │
│  │  │  • Machine ID: 6e36bc5dc1e547be...          │  │
│  │  │  • Runs Docker daemon (for nested)          │  │
│  │  │  • /var/lib/docker is empty                 │  │
│  │  │  • Mounted from /dev/vda                    │  │
│  │  │  • We CAN access via mount                  │  │
│  │  │  │                                           │  │
│  │  │  │  ┌────────────────────────────────────┐  │  │
│  │  │  │  │ Layer 3: Our Workspace Container  │  │  │
│  │  │  │  │ • Ubuntu 24.04                     │  │  │
│  │  │  │  │ • Container ID: 1338014bb3222...   │  │  │
│  │  │  │  │ • pod-daemon + exec-daemon         │  │  │
│  │  │  │  │ • Privileged mode                  │  │  │
│  │  │  │  │ • We ARE here                      │  │  │
│  │  │  └──┴────────────────────────────────────┘  │  │
│  │  └─────────────────────────────────────────────┘  │
│  └────────────────────────────────────────────────────┘
└──────────────────────────────────────────────────────────┘
```

## Why We Can't See Host Containers

The containers are managed by Docker on **Layer 1** (the real physical host), not the Debian system in **Layer 2**.

When we mount `/dev/vda`, we're seeing Layer 2 (Debian), which:
- Has Docker installed but not managing our container
- Is likely ALSO a container or virtualized environment
- Only manages the 3 hello-world containers we created

## Where Our Container Really Lives

Our container `1338014bb3222d11a6...` is managed by:
- Docker daemon on the **REAL physical host** (Layer 1)
- Uses **overlay2** storage driver
- The Debian "microVM" (Layer 2) is given to us as a virtual block device (`/dev/vda`)
- Our container metadata exists on Layer 1, outside our reach

## Summary

**Containers visible on Debian microVM Docker: 3** (all our hello-world tests)

**Our actual container: NOT visible** because it's managed by a Docker daemon running at a higher layer that we cannot access, even with privileged mode.

The architecture is more complex than initially thought - there are at least 3 nested layers of virtualization/containerization!
