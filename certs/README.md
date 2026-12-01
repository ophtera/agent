# Public Code-Signing Certificates for `ophtera-agent`

This directory holds the **public** X.509 certificates used to sign official `ophtera-agent` native binaries for Windows and macOS. Private keys are never stored in this repository.

Alongside OS-level code signing (Windows Authenticode and macOS Developer ID + Apple Notarization), every release artifact is also signed with Ophtera's offline Ed25519 release key in `release-manifest.json` for cryptographic verification during in-place self-updates.

---

## Certificates

### `windows-authenticode.pem`

Full PEM certificate chain (leaf code-signing certificate + issuing CA intermediate(s)) issued for Ophtera's HSM-backed RSA-4096 key in **AWS KMS** (`alias/ophtera-agent-windows-signing-*`) and used to Authenticode-sign `ophtera-agent-x86_64-pc-windows-msvc.exe`.

### `apple-developer-id.cer`

Public **Developer ID Application** certificate issued by Apple and used to sign and notarize `ophtera-agent-aarch64-apple-darwin` and `ophtera-agent-x86_64-apple-darwin`.

---

## Windows Authenticode Signing Architecture (AWS KMS + Jsign)

CA/Browser Forum Code Signing Baseline Requirements mandate that Windows OV/EV code-signing private keys reside inside a FIPS 140-2 Level 2+ (or FIPS 140-3) Hardware Security Module.

Ophtera stores the asymmetric **RSA-4096** private key in **AWS KMS** (backed by FIPS 140-3 Level 3 HSMs in `eu-central-2`), provisioned by `GithubOidcStack` (`eyeanalyzer/infra/stacks/github_oidc_stack.py`). Unlike legacy PKCS#11 setups, [`jsign`](https://ebourg.github.io/jsign/) calls the AWS KMS `Sign` API directly over HTTPS using short-lived GitHub OIDC credentials—the private key never leaves the AWS KMS HSM and no native PKCS#11 bridge is needed:

```mermaid
sequenceDiagram
    participant CI as GitHub Actions (agent-release.yml)
    participant OIDC as GitHub OIDC Provider
    participant STS as AWS STS / IAM (eu-central-2)
    participant KMS as AWS KMS HSM (RSA-4096)
    participant TSA as RFC-3161 Timestamp Server
    participant EXE as ophtera-agent.exe

    CI->>OIDC: Request OIDC JWT (release tag ref)
    OIDC-->>CI: Signed JWT

    CI->>STS: AssumeRoleWithWebIdentity<br/>(github-actions-agent-signing-role)
    STS-->>CI: Temporary AWS credentials (1h, scoped to KMS key)

    CI->>EXE: cargo build --release (bakes OPHTERA_RELEASE_PUBLIC_KEY)
    CI->>KMS: jsign --storetype AWS (kms:Sign SHA-256 Authenticode digest)
    KMS-->>CI: RSA-4096 PKCS#1 v1.5 signature (key never leaves HSM)
    CI->>TSA: Request RFC-3161 trusted timestamp
    TSA-->>CI: Signed timestamp token
    CI->>EXE: Embed Authenticode signature + certificate chain + timestamp
    CI->>EXE: jsign verify & ophtera-agent.exe --selftest
```

### Security Isolation

`GithubOidcStack` provisions a dedicated least-privilege role (`github-actions-agent-signing-role-<env>`) separate from the deployment role:
- **OIDC Subject Restriction**: Only `refs/tags/v*`, `refs/heads/main`, and `staging`/`prod` deployment environments can assume the role—pull requests and feature branches cannot sign executables.
- **IAM Scope**: Limited strictly to `kms:Sign`, `kms:DescribeKey`, and `kms:GetPublicKey` on the single signing key ARN (plus read-only `kms:ListKeys` / `kms:ListAliases` required by Jsign alias resolution).
- **Retention**: The KMS key has `RemovalPolicy.RETAIN` so stack updates can never destroy a certified key.

---

## macOS Signing & Notarization Architecture

macOS binaries (`aarch64-apple-darwin` and `x86_64-apple-darwin`) are signed natively on the `macos-15` GitHub Actions runner via `agent/scripts/sign-macos-binary.sh`:

1. Creates an ephemeral Keychain in `$RUNNER_TEMP` with a random one-time password (always destroyed via `trap` on exit).
2. Imports the **Developer ID Application** `.p12` certificate from GitHub Actions Secrets (`APPLE_DEVELOPER_ID_P12_BASE64`, `APPLE_DEVELOPER_ID_P12_PASSWORD`).
3. Signs the Mach-O executable with Hardened Runtime and Apple's timestamp authority (`codesign --force --options runtime --timestamp`) and verifies with `codesign --verify --deep --strict`.
4. Submits a `.zip` archive of the signed binary to Apple's notarization service (`xcrun notarytool submit --wait`) using an App Store Connect API key (`APPLE_NOTARY_KEY_P8_BASE64`, `APPLE_NOTARY_KEY_ID`, `APPLE_NOTARY_ISSUER_ID`), registering the binary's `cdhash` with Apple Gatekeeper.

---

## Pipeline Signing Order

Because both Windows Authenticode and macOS `codesign` modify the compiled executable bytes, `agent-release.yml` always runs steps in this exact order:

1. **Compile** release binary with `OPHTERA_VERSION` and `OPHTERA_RELEASE_PUBLIC_KEY`.
2. **OS-sign** (Windows Authenticode via AWS KMS / macOS Developer ID + Notarization).
3. **Self-test** (`--selftest`) on the signed binary to confirm the OS loader accepts and executes it.
4. **Manifest-sign** (`agent/scripts/release_manifest.py sign` + `SHA256SUMS.txt`) over the final OS-signed binaries so self-updating agents verify the exact signed bytes.

---

## Provisioning & Certificate Renewal Guide

### 1. Provision AWS KMS Key & OIDC Role

Deploy `GithubOidcStack`:

```sh
cd eyeanalyzer/infra
./deploy_oidc.sh 0.1.0 staging
```

### 2. Generate the Windows Code-Signing CSR from AWS KMS

Generate a PKCS#10 CSR signed directly by the HSM-backed AWS KMS key (without exporting any private key):

```sh
uv run --directory eyeanalyzer python ../agent/scripts/windows_kms_csr.py \
  --profile ophtera-staging \
  --region eu-central-2 \
  --key-id alias/ophtera-agent-windows-signing-staging \
  --common-name "Ophtera GmbH" \
  --organization "Ophtera GmbH" \
  --locality "Zurich" \
  --state "Zurich" \
  --country "CH" \
  --output ../agent/certs/ophtera-windows-signing.csr
```

Submit `ophtera-windows-signing.csr` to your Certificate Authority (e.g. SSL.com or DigiCert OV Code Signing), download the issued PEM certificate chain (leaf + intermediate CA certificates), and commit it as `agent/certs/windows-authenticode.pem` (remove the temporary `.csr` afterwards).

### 3. Configure macOS Secrets in GitHub Actions

Configure the following repository secrets in GitHub (`Settings → Secrets and variables → Actions`):

| Secret | Description |
|---|---|
| `APPLE_DEVELOPER_ID_P12_BASE64` | Base64-encoded `.p12` bundle (`base64 -i DeveloperID.p12 \| pbcopy`) |
| `APPLE_DEVELOPER_ID_P12_PASSWORD` | Export password for the `.p12` bundle |
| `APPLE_DEVELOPER_ID_IDENTITY` | Optional explicit identity string (e.g. `Developer ID Application: Ophtera GmbH (TEAMID)`); auto-detected from the temporary keychain when omitted |
| `APPLE_NOTARY_KEY_P8_BASE64` | Base64-encoded App Store Connect API `.p8` key (`AuthKey_<KEYID>.p8`) |
| `APPLE_NOTARY_KEY_ID` | App Store Connect Key ID (e.g. `ABC1234567`) |
| `APPLE_NOTARY_ISSUER_ID` | App Store Connect Issuer UUID |

Optionally commit the public `apple-developer-id.cer` certificate into `agent/certs/apple-developer-id.cer` for public verification reference.
