# OmniSASE Agents

> **Moved.** OmniSASE is now **RustySASE**. New releases are published at
> [RustyRmm/RustySASE-Agents](https://github.com/RustyRmm/RustySASE-Agents/releases). The update channel here offers
> 0.3.0 as its last release; agents that install it check the new repository from then on. Nothing new will be
> published here.

Installable releases of the OmniSASE endpoint agents. This repository holds **binaries only**: no source code.
Downloads are attached to each [release](../../releases).

OmniSASE is a self-hosted Zero Trust Network Access platform. An endpoint agent enrolls a device with your
organization's OmniSASE control plane and connects it to your private resources through WireGuard gateways.
Your administrator provides the control plane URL and an enrollment token.

> **Pre-release software.** Not independently security reviewed. Read each platform's status before deploying.

## Downloads

| Platform | File | Status |
|---|---|---|
| **Linux** x86_64 | `omnisase-agent-<version>-linux-x86_64.tar.gz` | Validated, including real-network end-to-end tests. |
| **Windows** 10/11 x64 | `OmniSASE-<version>-x64.msi` | Service, tunnel and tray app validated on Windows 10; installer **unsigned** (SmartScreen will warn). Full kill switch not yet validated. |
| **macOS** 13+ (Apple Silicon and Intel) | `OmniSASE-<version>.dmg` | Developer ID signed and notarized. Extension install and enrollment validated; tunnel traffic not yet validated. |

## Verify your download

Each release includes `SHA256SUMS`. Check a file before installing:

```sh
# Linux / macOS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

```powershell
# Windows (compare with the value in SHA256SUMS)
Get-FileHash .\OmniSASE-<version>-x64.msi -Algorithm SHA256
```

On macOS you can also confirm the Apple notarization:

```sh
spctl -a -t open --context context:primary-signature -v OmniSASE-<version>.dmg
# expected: accepted, source=Notarized Developer ID
```

## Install

### Linux

Requires a kernel with WireGuard (5.6+), nftables, and systemd. Split DNS uses systemd-resolved.

```sh
tar -xzf omnisase-agent-<version>-linux-x86_64.tar.gz
cd omnisase-agent-<version>-linux-x86_64
sudo install -m 755 omni-agentd omnictl /usr/local/bin/
sudo install -m 644 omni-agentd.service /etc/systemd/system/
sudo groupadd --system omnisase && sudo usermod -aG omnisase "$USER"   # users allowed to control the agent
sudo systemctl daemon-reload && sudo systemctl enable --now omni-agentd

read -rs TOKEN   # paste the enrollment token
sudo OMNI_ENROLL_TOKEN="$TOKEN" omnictl enroll --server https://omnisase.example.com; unset TOKEN
omnictl connect
omnictl status
omnictl login     # sign in, if your organization requires it
```

### Windows

Interactive install: run the MSI and follow the prompts.

Silent install with enrollment (Intune, Group Policy, RMM):

```powershell
msiexec /i OmniSASE-<version>-x64.msi /qn SERVER_URL=https://omnisase.example.com ENROLL_TOKEN=<token> AUTO_CONNECT=1
```

The service deletes the stored token after it enrolls. Requires Windows 10 version 2004 (build 19041) or later.

### macOS

1. Open the DMG and drag **OmniSASE** to **Applications**, then open it. A shield appears in the menu bar.
2. Click the shield → **Install network extension…**, then approve OmniSASE in
   **System Settings › General › Login Items & Extensions › Network Extensions** and allow the VPN configuration.
3. Expand **Administration**, enter the server URL and token, click **Enroll** and approve the administrator prompt.
4. Click **Connect**.

Managed rollouts can pre-approve the extension and enroll through an MDM configuration profile. See your control
plane's documentation (`/docs` on your OmniSASE server) under **Devices › macOS app**.

## Documentation

Full documentation, including enrollment, policies and troubleshooting, is served by your OmniSASE control plane at
`https://<your-server>/docs/`.

## Third-party components

- **WireGuardNT** (`wireguard.dll`, Windows): redistributed unmodified under the WireGuard LLC "Prebuilt Binaries
  License"; the license text is installed alongside it. WireGuard is a registered trademark of Jason A. Donenfeld.
- **BoringTun** (macOS data path): BSD-3-Clause, Cloudflare, Inc.
- Linux uses the kernel's built-in WireGuard; no WireGuard code is bundled.

## Reporting security issues

Please report vulnerabilities privately through this repository's **Security › Report a vulnerability** tab rather
than opening a public issue.
