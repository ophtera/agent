# Ophtera Clinic Local Agent (`ophtera-agent`)

Official binary releases of `ophtera-agent`, the on-premise bridge connecting ophthalmic diagnostic instruments (DICOM SCP/SCU & file exports) and clinic EMR/HIS systems (HL7v2 MLLP & FHIR R4) to [Ophtera](https://app.ophtera.com) over outbound-only HTTPS.

---

## Downloads

Download the latest signed binary for your platform from [Releases](https://github.com/ophtera/agent/releases/latest):

| Platform | Architecture | Asset |
|---|---|---|
| Linux (static `musl`) | x86_64 | `ophtera-agent-x86_64-unknown-linux-musl` |
| Linux (static `musl`) | ARM64 (`aarch64`) | `ophtera-agent-aarch64-unknown-linux-musl` |
| Windows | x86_64 | `ophtera-agent-x86_64-pc-windows-msvc.exe` |
| macOS | Apple Silicon (`arm64`) | `ophtera-agent-aarch64-apple-darwin` |
| macOS | Intel (`x86_64`) | `ophtera-agent-x86_64-apple-darwin` |

Each release also includes `SHA256SUMS.txt` and Ed25519 signatures in `release-manifest.json`. Windows binaries are Authenticode-signed (RSA-4096 via AWS KMS HSM with RFC-3161 timestamps) and macOS binaries are signed with Ophtera GmbH's Apple Developer ID Application certificate and notarized by Apple; public signing certificates are published in [`certs/`](certs/README.md).

### Docker Container Image (`linux/amd64` & `linux/arm64`)

Multi-architecture OCI container images are published to GitHub Container Registry and linked to this repository:

```sh
docker pull ghcr.io/ophtera/ophtera-agent:latest
```

---

## Quick Start (Docker)

1. In [Ophtera](https://app.ophtera.com), open **Organization → Local Agents**, click **Register Agent**, and copy the one-time `ophr_...` registration token.
2. Enroll the agent into a persistent `ophtera-agent` Docker volume:
   ```sh
   docker run --rm \
     -v ophtera-agent:/var/lib/ophtera-agent \
     ghcr.io/ophtera/ophtera-agent:latest register \
     --url https://api.ophtera.com \
     --token ophr_...
   ```
3. Start the container with [`docker-compose.yaml`](docker-compose.yaml) (set `TZ` to the clinic's local time zone so DICOM Modality Worklists use local dates/times):
   ```sh
   curl -fsSLO https://raw.githubusercontent.com/ophtera/agent/main/docker-compose.yaml
   TZ=Europe/Zurich docker compose up -d
   ```

---

## Quick Start (Native Binary)

### 1. Download & Install Binary

**Linux (`x86_64`):**
```sh
curl -fL -o /usr/local/bin/ophtera-agent \
  https://github.com/ophtera/agent/releases/latest/download/ophtera-agent-x86_64-unknown-linux-musl
chmod +x /usr/local/bin/ophtera-agent
ophtera-agent --selftest
```

**macOS (Apple Silicon):**
```sh
curl -fL -o /usr/local/bin/ophtera-agent \
  https://github.com/ophtera/agent/releases/latest/download/ophtera-agent-aarch64-apple-darwin
chmod +x /usr/local/bin/ophtera-agent
ophtera-agent --selftest
```

**Windows (Administrator PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "C:\Program Files\Ophtera" | Out-Null
Invoke-WebRequest -Uri "https://github.com/ophtera/agent/releases/latest/download/ophtera-agent-x86_64-pc-windows-msvc.exe" `
  -OutFile "C:\Program Files\Ophtera\ophtera-agent.exe"
& "C:\Program Files\Ophtera\ophtera-agent.exe" --selftest
```

### 2. Register with Ophtera

1. Open **Organization → Local Agents** in [Ophtera](https://app.ophtera.com).
2. Click **Register Agent** and copy the one-time `ophr_...` registration token.
3. Register the host:

```sh
# Linux / macOS
sudo ophtera-agent --state-dir /var/lib/ophtera-agent register \
  --url https://api.ophtera.com \
  --token ophr_...

# Windows (Administrator PowerShell)
& "C:\Program Files\Ophtera\ophtera-agent.exe" register `
  --url https://api.ophtera.com `
  --token ophr_...
```

### 3. Install & Start as an OS Service

```sh
# Linux (systemd) / macOS (launchd)
sudo ophtera-agent --state-dir /var/lib/ophtera-agent service install

# Windows (Service Control Manager — defaults state-dir to C:\ProgramData\Ophtera\Agent)
& "C:\Program Files\Ophtera\ophtera-agent.exe" service install
```

Check local status at any time:
```sh
ophtera-agent --state-dir /var/lib/ophtera-agent status
```

---

## Automatic Updates & Verification

Native binary installations verify every update against:
1. Published `size_bytes` and `SHA-256` digest,
2. Ophtera's compiled-in Ed25519 release signing key (`release-manifest.json`),
3. Pre-flight `--selftest` execution before atomic binary swap and post-boot health confirmation (with automatic rollback on failure).
