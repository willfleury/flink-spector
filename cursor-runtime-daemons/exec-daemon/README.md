# exec-daemon Files

This directory contains the Cursor exec-daemon runtime files.

## Large Files Excluded

Due to GitHub's file size limits, the following large binaries are **not** included in this repository:

### node (118 MB) - EXCLUDED
- **Version**: v22.21.1
- **Type**: Custom Node.js build with debug symbols
- **Location in environment**: `/exec-daemon/node`
- **SHA256**: (calculate from running environment)

To obtain: Extract from a running Cursor environment using:
```bash
cp /exec-daemon/node ./node
```

### gh (53 MB) - EXCLUDED  
- **Description**: GitHub CLI tool
- **Location in environment**: `/exec-daemon/gh`
- **UID/GID**: 1001:1001

To obtain: Extract from a running Cursor environment using:
```bash
cp /exec-daemon/gh ./gh
```

## Files Included

### index.js (14 MB)
- **Description**: Main webpack bundle for exec-daemon
- **Lines**: 295,222
- **Format**: Bundled JavaScript with webpack
- **Package**: @anysphere/exec-daemon-runtime
- **Build**: 2025-11-07T17:12:12.566Z

### rg (6.2 MB)
- **Description**: ripgrep - fast code search tool
- **Version**: Latest
- **Purpose**: Code search integration

### exec-daemon
- **Description**: Wrapper script to launch the daemon
- **Type**: Bash script

### package.json
- **Description**: Package metadata
- **Contents**:
  ```json
  {
    "name": "@anysphere/exec-daemon-runtime",
    "private": true,
    "gitCommit": "unknown",
    "buildTimestamp": "2025-11-07T17:12:12.566Z"
  }
  ```

### Assets
- `4771f906084f1a2884b6.svg` - SVG asset
- `60972729cc660d163f25.png` - PNG image  
- `f6283f7ccaed1249d9eb.ttf` - Font file

## How to Use

If you have access to a Cursor remote environment, you can extract all files:

```bash
# Create local directory
mkdir -p cursor-daemons/exec-daemon

# Copy all files including large binaries
cp -r /exec-daemon/* cursor-daemons/exec-daemon/

# Verify
ls -lh cursor-daemons/exec-daemon/
```

## Running exec-daemon

The daemon requires:
1. Node.js v22.21.1 runtime (`./node`)
2. Main bundle (`./index.js`)
3. Environment variables:
   - `PORT=26053`
   - `AUTH_TOKEN=<token>`
   - `EXEC_DAEMON_LSP_ENABLED=true`
   - `AGENT_RG_PATH=/exec-daemon/rg`

To start:
```bash
./exec-daemon
# or
./node index.js
```

## Integration

exec-daemon integrates with:
- **pod-daemon** (gRPC) - Process management
- **Cursor IDE** (WebSocket/HTTP) - Client communication
- **LSP servers** (stdio) - Language intelligence
- **GitHub** (gh CLI) - Repository operations
- **ripgrep** (rg) - Code search

See parent README.md for full architecture details.
