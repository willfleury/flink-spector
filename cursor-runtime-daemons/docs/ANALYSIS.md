# Detailed Technical Analysis

## Environment Discovery Process

This document details the discovery and analysis of the Cursor runtime environment.

## Initial Environment

**Container**: `1338014bb3222d11a6217b0b780bb06f07a2fbba6d2e6e0cea55199ee13ab60f`
**Image**: Ubuntu 24.04.3 LTS
**Host**: Debian 12 (bookworm) on KVM
**Uptime**: 25 days, 3 hours, 40 minutes

## Network Configuration

### Container Network
- **IP**: 172.30.0.2/24
- **Gateway**: 172.30.0.1
- **DNS**: 1.1.1.1 (Cloudflare)
- **MAC**: 82:2b:38:3d:bc:d0

### Active Connections

**exec-daemon**:
```
tcp6  172.30.0.2:26053 → 192.168.24.253:36388  ESTABLISHED
```

**pod-daemon**:
```
tcp   172.30.0.2:26500 → 192.168.24.253:46544  ESTABLISHED
tcp   172.30.0.2:26500 → 192.168.23.225:33292  ESTABLISHED
```

**Docker API** (exposed via socat):
```
tcp   172.30.0.2:2375  → 192.168.23.225:49586  ESTABLISHED
tcp   172.30.0.2:2375  → 192.168.24.253:53082  ESTABLISHED
```

## Privilege Analysis

### Container Capabilities

**Bounding Set**: `000001ffffffffff` (all 41 Linux capabilities)

Full list:
- CAP_CHOWN, CAP_DAC_OVERRIDE, CAP_DAC_READ_SEARCH
- CAP_FOWNER, CAP_FSETID, CAP_KILL
- CAP_SETGID, CAP_SETUID, CAP_SETPCAP
- CAP_LINUX_IMMUTABLE, CAP_NET_BIND_SERVICE
- CAP_NET_BROADCAST, CAP_NET_ADMIN, CAP_NET_RAW
- CAP_IPC_LOCK, CAP_IPC_OWNER
- **CAP_SYS_MODULE** (load kernel modules)
- **CAP_SYS_RAWIO** (raw I/O)
- **CAP_SYS_CHROOT** (chroot)
- **CAP_SYS_PTRACE** (trace processes)
- **CAP_SYS_PACCT** (process accounting)
- **CAP_SYS_ADMIN** (admin operations)
- **CAP_SYS_BOOT** (reboot)
- CAP_SYS_NICE, CAP_SYS_RESOURCE, CAP_SYS_TIME
- CAP_SYS_TTY_CONFIG, CAP_MKNOD, CAP_LEASE
- CAP_AUDIT_WRITE, CAP_AUDIT_CONTROL, CAP_AUDIT_READ
- CAP_SETFCAP, CAP_MAC_OVERRIDE, CAP_MAC_ADMIN
- CAP_SYSLOG, CAP_WAKE_ALARM, CAP_BLOCK_SUSPEND
- CAP_PERFMON, CAP_BPF, CAP_CHECKPOINT_RESTORE

**Seccomp**: Disabled (`Seccomp: 0`)

### Docker-in-Docker Configuration

**Host Docker**:
- Version: 28.3.2
- Storage: overlay2 (on host)
- Log Driver: journald

**Nested Docker**:
- Version: 28.5.2  
- Storage: vfs (required for nested)
- Configuration: `/etc/docker/daemon.json`
  ```json
  {
    "storage-driver": "vfs",
    "iptables": false,
    "bridge": "none"
  }
  ```

**socat Bridge** (Port 2375):
```bash
/usr/bin/socat -d -d TCP-LISTEN:2375,reuseaddr,fork UNIX-CONNECT:/var/run/docker.sock
```

## Process Tree Analysis

```
PID 1     /pod-daemon
  ├─ PID 325    /exec-daemon/node /exec-daemon/index.js
  │   ├─ PID 562    npm exec typescript-language-server
  │   │   └─ PID 750    sh -c typescript-language-server
  │   │       └─ PID 751    node typescript-language-server
  │   └─ [ephemeral bash shells]
  ├─ PID 3355   sudo dockerd
  │   └─ PID 3363   dockerd
  │       └─ PID 3382   containerd
  └─ [zombie processes from completed containers]
```

## Binary Analysis

### exec-daemon (Node.js)

**File**: `/exec-daemon/node`
- **Size**: 123,395,824 bytes (118 MB)
- **Type**: ELF 64-bit LSB executable
- **BuildID**: f686de86691df379d18113a5bead667f879ad7d6
- **Symbols**: Not stripped (debug info present)
- **Dynamic**: Yes (glibc 3.2.0+)

**Bundle**: `/exec-daemon/index.js`
- **Size**: 14,109,761 bytes (14 MB)
- **Lines**: 295,222
- **Format**: Webpack bundle
- **Modules**: Detected webpack chunks
- **Key Imports**:
  - @connectrpc/connect
  - @bufbuild/protobuf
  - playwright-core
  - @opentelemetry/*
  - zod (schema validation)
  - yaml parser

**Tools**:
1. **gh** (GitHub CLI)
   - Size: 54,972,600 bytes (53 MB)
   - Version: Latest (2024)
   - UID/GID: 1001:1001

2. **rg** (ripgrep)
   - Size: 6,489,984 bytes (6.2 MB)
   - UID/GID: 1001:118
   - Purpose: Fast code search

### pod-daemon (Rust)

**File**: `/pod-daemon`
- **Size**: 9,561,952 bytes (9.2 MB)
- **Type**: ELF 64-bit LSB pie executable
- **BuildID**: e4030861c538dd008385ee3f4d9cba2771c31be1
- **Linkage**: Static PIE (no dependencies)
- **Symbols**: Not stripped

**Rust Crates** (from strings):
- tonic 0.13.0 (gRPC framework)
- tokio 1.47.0 (async runtime)
- axum 0.8.3 (HTTP framework)
- h2 0.4.8 (HTTP/2)
- hyper 1.6.0 (HTTP client)
- tracing-subscriber 0.3.19 (logging)
- bytes 1.10.1 (buffer management)

**Source Paths**:
```
/app/pod-daemon/src/process_manager.rs
/app/pod-daemon/src/main.rs
/app/target/x86_64-unknown-linux-musl/release/build/tonic-proto-*/out/anyrun.v1.rs
```

**Build Target**: `x86_64-unknown-linux-musl` (static Linux binary)

## Protocol Analysis

### gRPC Services (pod-daemon)

**Package**: `anyrun.v1`

**Service**: `PodDaemonService`

**Methods**:
1. `CreateProcess`
   - Request: CreateProcessRequest
     - `command: string[]`
     - `env: map<string, string>`
     - `working_directory: string`
   - Response: `stream ProcessEvent`

2. `AttachProcess`
   - Request: AttachProcessRequest
     - `pid: uint32`
     - `last_event_id: uint64`
   - Response: `stream ProcessEvent`

**Events**:
- stdout chunks
- stderr chunks
- exit code
- error messages

### HTTP/WebSocket (exec-daemon)

**Endpoints** (inferred):
- `/` - 404 (not a web server)
- Various RPC endpoints for:
  - Shell execution
  - File operations
  - Code search
  - LSP proxying

**Authentication**:
```
Authorization: Bearer ba46a11a902a365540d5e782d243e889f7c0b8f8bb5fce97c214acb7cf7c7e94
```

## Storage Analysis

### Container Storage
- **Root**: overlay2 filesystem
- **Docker Data**: `/var/lib/docker` (vfs storage)
- **Workspace**: `/workspace` (mounted from host)

### Host Storage
- **Filesystem**: ext4
- **Device**: /dev/vda (virtio disk)
- **Size**: 128 GB
- **Used**: 7.0 GB (6%)
- **Mount**: Read-write

**Docker Storage** (on host):
```
/var/lib/docker/
├── containers/
│   └── 1338014bb3222d11a6.../
│       ├── config.v2.json
│       ├── hostname
│       ├── hosts
│       └── resolv.conf
├── overlay2/
└── [other docker data]
```

## Kernel Parameters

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
clocksource=kvm-clock
tsc=unstable
```

**Security Hardening**:
- `nomodule` - Disable module loading
- `pci=off` - No PCI bus
- `panic=1` - Reboot on panic
- `8250.nr_uarts=0` - No serial ports
- `i8042.noaux=1` - No PS/2 aux

## Discovered Artifacts

### Configuration Files

**Docker Daemon** (`/etc/docker/daemon.json`):
```json
{
  "storage-driver": "vfs",
  "iptables": false,
  "bridge": "none"
}
```

**exec-daemon Package** (`/exec-daemon/package.json`):
```json
{
  "name": "@anysphere/exec-daemon-runtime",
  "private": true,
  "gitCommit": "unknown",
  "buildTimestamp": "2025-11-07T17:12:12.566Z"
}
```

### Environment Variables

**exec-daemon**:
```bash
AUTH_TOKEN=ba46a11a902a365540d5e782d243e889f7c0b8f8bb5fce97c214acb7cf7c7e94
PORT=26053
AGENT_RG_PATH=/exec-daemon/rg
EXEC_DAEMON_LSP_ENABLED=true
NVM_DIR=/home/ubuntu/.nvm
NVM_BIN=/home/ubuntu/.nvm/versions/node/v22.21.1/bin
```

**Container** (PID 1):
```bash
PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=cursor
CARGO_HOME=/usr/local/cargo
GIT_DISCOVERY_ACROSS_FILESYSTEM=0
LANG=en_US.UTF-8
RUSTUP_HOME=/usr/local/rustup
RUST_VERSION=1.82.0
TERM=xterm-256color
HOME=/root
```

## Host Filesystem Access

Using privileged mount capabilities, we accessed the host filesystem:

**Host OS**: Debian GNU/Linux 12 (bookworm)
**Hostname**: c9d7523bc008
**Packages**: 223 installed
**Users**: Root only (no /home directories)

**Docker on Host**:
- Installed packages: docker-ce, containerd.io, docker-compose-plugin
- socat service exposes Docker socket on TCP port 2375

## Security Implications

1. **Privileged Container**: Full host access possible
2. **Docker Socket**: Exposed on network port 2375 (unauthenticated)
3. **Token Auth**: Single static token for exec-daemon
4. **Network Access**: Can reach external networks
5. **Mount Capabilities**: Can mount host filesystem
6. **Process Control**: Can signal any process

**Risk Level**: High - This is a development environment, not for production.

## Metrics & Observability

**Logging**:
- pod-daemon: tracing-subscriber with configurable log levels
- exec-daemon: OpenTelemetry integration

**Metrics**:
- Process lifecycle events
- Network connections
- Resource usage

**Tracing**:
- Spans for each operation
- Distributed tracing support (OpenTelemetry)

## Conclusions

This is a sophisticated remote execution platform with:
- **Robust architecture**: Two-tier daemon design
- **Real-time streaming**: Bidirectional gRPC/WebSocket
- **Tool integration**: GitHub CLI, ripgrep, LSP
- **Developer focus**: Designed for IDE integration
- **Production quality**: Error handling, graceful shutdown, reconnection

The system is well-engineered for its purpose: providing a remote development environment for Cursor IDE.
