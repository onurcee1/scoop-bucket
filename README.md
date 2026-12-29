# onurcee1's Scoop Bucket

Personal [Scoop](https://scoop.sh) bucket for lightweight, offline-first Rust tools by [@onurcee1](https://github.com/onurcee1).

## Quick Install

```powershell
scoop bucket add onurcee1 https://github.com/onurcee1/scoop-bucket

# Install ClipDeck (local clipboard manager + secret shield)
scoop install onurcee1/clipdeck

# Install EnvGuard (GUI + envguard-cli .env auditor & encrypted vault)
scoop install onurcee1/envguard
```

### Update / Uninstall

```powershell
scoop update clipdeck envguard
scoop uninstall clipdeck
scoop uninstall envguard
```

## Available Apps

| App | Description | Latest |
| --- | --- | --- |
| [`clipdeck`](https://github.com/onurcee1/ClipDeck) | 100% offline native Rust clipboard manager with secret/PII masking, password-manager blacklist, Win+V privacy flags, auto-paste & local Windows OCR | `v0.3.0` |
| [`envguard`](https://github.com/onurcee1/EnvGuard) | 100% offline Rust `.env` auditor, Git leak detector, `.env.example` generator & AES-256-GCM encrypted vault (GUI + CLI) | `v0.1.0` |

Manifests are checked and updated automatically via GitHub Actions every 6 hours.
