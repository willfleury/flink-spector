# Cursor Runtime Daemons

This directory contains the runtime daemon processes that power Cursor's remote execution environment.

## Overview

Cursor uses a two-tier daemon architecture for remote code execution:

1. **pod-daemon** (Rust/gRPC) - Low-level process lifecycle management
2. **exec-daemon** (Node.js/ConnectRPC) - High-level API and tool integration

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│         Cursor IDE Client (External)                        │
└──────────────────┬────────────────┬─────────────────────────┘
                   │                │
         gRPC/HTTP/2 (26500)   WebSocket/HTTP (26053)
                   │                │
┌──────────────────▼────────────────▼─────────────────────────┐
│   Container: Privileged Docker-in-Docker Environment        │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  PID 1: pod-daemon (Port 26500)                       │  │
│  │  • Process lifecycle management                        │  │
│  │  • CreateProcess / AttachProcess gRPC services        │  │
│  │  • Stream process events (stdout/stderr/exit)         │  │
│  └──────────────┬────────────────────────────────────────┘  │
│                 │ spawns                                     │
│                 ▼                                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  exec-daemon (Port 26053)                             │  │
│  │  • Shell command execution                             │  │
│  │  • Code search (ripgrep)                               │  │
│  │  • LSP coordination                                    │  │
│  │  • GitHub CLI integration                              │  │
│  └──────────────┬────────────────────────────────────────┘  │
│                 │ spawns                                     │
│                 ▼                                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  User Processes (bash, npm, language servers, etc.)   │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Components

### pod-daemon (Rust)
- **Binary**: 9.2 MB statically-linked Rust executable
- **Framework**: Tonic (gRPC), Axum (HTTP)
- **Role**: Container init process (PID 1), manages all child processes
- **Port**: 26500 (gRPC over HTTP/2)

**gRPC Services**:
```protobuf
service anyrun.v1.PodDaemonService {
  rpc CreateProcess(CreateProcessRequest) returns (stream ProcessEvent);
  rpc AttachProcess(AttachProcessRequest) returns (stream ProcessEvent);
}
```

**Features**:
- Graceful shutdown with 5-second timeout
- SIGTERM → SIGKILL escalation for process cleanup
- Stream buffering for process output
- Reconnectable streams via `last_event_id`
- Metrics collection

### exec-daemon (Node.js)
- **Runtime**: Node.js v22.21.1
- **Bundle**: 14 MB webpack bundle (295k lines)
- **Package**: `@anysphere/exec-daemon-runtime`
- **Role**: High-level API server, tool orchestration
- **Port**: 26053 (HTTP/WebSocket/ConnectRPC)

**Included Tools**:
- `node` (118 MB) - Custom Node.js build
- `gh` (53 MB) - GitHub CLI
- `rg` (6.2 MB) - ripgrep for fast code search
- Embedded assets (fonts, images)

**Key Features**:
- ConnectRPC/gRPC client communication
- WebSocket support for real-time updates
- LSP (Language Server Protocol) integration
- Protobuf serialization
- Bearer token authentication

**Environment Variables**:
- `PORT=26053`
- `AUTH_TOKEN` - SHA256 authentication token
- `EXEC_DAEMON_LSP_ENABLED=true`
- `AGENT_RG_PATH=/exec-daemon/rg`

## Security

### Authentication
- exec-daemon uses Bearer token authentication
- Token format: SHA256 hash (64 hex characters)
- All API requests require valid authorization header

### Network Isolation
- Private network: 172.30.0.0/24
- Containers communicate via internal network
- External access via authenticated endpoints only

### Privileged Container
The environment runs in a privileged Docker container with:
- All Linux capabilities granted
- Access to host devices
- Docker-in-Docker capability
- Ability to mount host filesystem

**Note**: This is designed for controlled development environments, not production deployment.

## Communication Protocols

### Client → exec-daemon (Port 26053)
- **Protocol**: HTTP/WebSocket/ConnectRPC
- **Format**: JSON-RPC, Protobuf
- **Auth**: Bearer token
- **Use Cases**: 
  - Shell command execution
  - Code search
  - File operations
  - LSP requests

### exec-daemon → pod-daemon (Port 26500)
- **Protocol**: gRPC over HTTP/2
- **Format**: Protobuf
- **Bidirectional**: Streaming for real-time updates
- **Use Cases**:
  - Process creation
  - Process attachment
  - Output streaming
  - Exit code reporting

## Process Lifecycle

### Creating a Process
1. Client sends request to exec-daemon
2. exec-daemon calls `pod-daemon.CreateProcess()`
3. pod-daemon spawns process, returns stream
4. Process events (stdout/stderr/exit) stream back to client

### Attaching to a Process
1. Client sends `AttachProcess` with PID and `last_event_id`
2. pod-daemon resumes stream from last event
3. Enables reconnection without losing output

### Graceful Shutdown
1. SIGTERM/SIGINT received by pod-daemon
2. All child processes receive SIGTERM
3. 5-second grace period
4. Remaining processes receive SIGKILL
5. Clean exit

## Technical Details

### exec-daemon
- **Build Date**: 2025-11-07T17:12:12.566Z
- **Git Commit**: unknown
- **Dependencies**:
  - @connectrpc/connect
  - @bufbuild/protobuf
  - Playwright (for browser automation)
  - OpenTelemetry (for metrics)

### pod-daemon
- **Rust Toolchain**: 1.82.0 (from cargo paths)
- **Tokio Runtime**: Async I/O
- **Signal Handling**: SIGTERM, SIGINT, SIGKILL
- **Logging**: Tracing subscriber
- **Build**: Static PIE for portability

## File Structure

```
cursor-runtime-daemons/
├── exec-daemon/
│   ├── node              # Node.js v22.21.1 runtime (118 MB)
│   ├── index.js          # Main webpack bundle (14 MB)
│   ├── exec-daemon       # Wrapper script
│   ├── package.json      # Package metadata
│   ├── gh                # GitHub CLI tool
│   ├── rg                # ripgrep binary
│   └── [assets]          # Fonts, images
├── pod-daemon/
│   └── pod-daemon        # Rust gRPC server (9.2 MB)
├── docs/
│   └── [analysis]        # Detailed analysis documents
└── README.md             # This file
```

## Environment Information

**Host System**:
- OS: Debian GNU/Linux 12 (bookworm)
- Kernel: Linux 6.1.147
- Hypervisor: KVM (full virtualization)
- CPU: Intel Xeon (4 vCPUs)
- Memory: 16 GB RAM
- Disk: 128 GB virtio

**Container**:
- OS: Ubuntu 24.04.3 LTS (inside Debian host)
- Privileged: Yes (all capabilities)
- Docker-in-Docker: Enabled
- Network: 172.30.0.2/24
- Hostname: cursor

## Usage Notes

These binaries are extracted from a running Cursor remote execution environment. They are:

1. **Compiled/Bundled**: Not source code, but production artifacts
2. **Environment-Specific**: Designed for Cursor's infrastructure
3. **Statically Linked**: pod-daemon is fully static for portability
4. **Large Binaries**: Node.js and gh are included as full builds

To analyze the JavaScript code, examine `exec-daemon/index.js` (note: it's a webpack bundle, so not original source).

To reverse-engineer the Rust code, use tools like `strings`, `objdump`, or decompilers on `pod-daemon/pod-daemon`.

## Discovery Date

Extracted on: 2025-11-10
From environment: Cursor IDE remote execution container

## Legal Note

These files are proprietary to Anysphere (Cursor IDE). This extraction is for educational and analysis purposes. The files are copyright their respective owners.
