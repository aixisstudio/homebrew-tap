# aiXis Studio Homebrew Tap

Homebrew packages for [Wiretap](https://github.com/aixisstudio/Wiretap), the open-source firewall that knows whether you were there when data left your machine.

## Install

```bash
brew tap aixisstudio/tap
brew install --cask wiretap     # desktop app (Apple Silicon)
brew install wiretap            # headless backend daemon (wiretapd)
```

## Packages

| Package | Type | What you get | Platform |
|---------|------|--------------|----------|
| `wiretap` | cask | the full desktop app with live globe and dashboard | macOS, Apple Silicon |
| `wiretap` | formula | `wiretapd`, the Python backend as a background service | macOS and Linux with Homebrew |

## Good to know

- **Not notarized.** Wiretap is ad-hoc signed (no paid Apple Developer ID). Homebrew 7 removed `--no-quarantine`, so the cask strips the quarantine attribute itself after install. Installing from this tap is your explicit consent to that.
- **Admin password on first launch.** Packet capture needs elevated rights, exactly like tcpdump or Wireshark. Asked once.
- **Backend as a service:** `brew services start wiretap` runs `wiretapd` on `127.0.0.1:8000` (loopback only, token-protected API). Data lives in `$(brew --prefix)/var/wiretap`.
- **Why `wiretapd` and not `wiretap`:** another project already owns the bare `wiretap` CLI name among packagers.

## Verify before you trust

```bash
brew audit --cask --strict aixisstudio/tap/wiretap
shasum -a 256 "$(brew --cache --cask wiretap)"   # compare with the cask sha256
```

## Update policy

Versions track the latest GitHub release. Every bump uses the sha256 computed from the real release asset. Issues and PRs welcome.
