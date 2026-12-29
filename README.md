<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🎀 apt — APT repository metadata &amp; public key (Debian / Ubuntu)</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a>
</p>

<p align="center">
  <b>English</b> ・ <a href="README.ja.md">日本語</a>
</p>

> 🎀 This repository serves **only the metadata and public key of SuzumeMCP's APT repository for Debian / Ubuntu systems**.
>
> ✨ *MCP, from any device.*

> 🚧 **SuzumeMCP is self-hosted only.** There is NO official cloud, hosted, or SaaS edition. See the "Self-hosted only" section below and [NOTICE](NOTICE) for the trademark terms.

- 🌐 Distribution URL (planned): `https://suzumemcp.dttjp.com/apt/` (GitHub Pages enabled, served from the `gh-pages` branch)
- 📦 What is stored here: only `dists/<suite>/...` (`Packages.gz`, `Release`, `InRelease`, etc.) and `gpg.key`
- 🚫 **No `.deb` packages are stored here** — the actual files are uploaded to [`SuzumeMCP/suzumemcp` Releases](https://github.com/SuzumeMCP/suzumemcp/releases) and requests to `/apt/pool/*` are redirected to `https://github.com/SuzumeMCP/suzumemcp/releases/download/<tag>/<file>` by a Cloudflare Redirect Rule (302)

## 🍬 Suite layout

| Suite | Channel |
| :--- | :--- |
| `stable` | Stable |
| `prerelease` | PreRelease |

- The `Filename:` field in `Packages` is emitted as the relative path `pool/<tag>/<deb filename>` (the real file is fetched from GitHub Releases through the Cloudflare 302)
- `Release` / `InRelease` are GPG-signed
- 🔑 Public key (published at the first release): `https://suzumemcp.dttjp.com/apt/gpg.key` (GitHub direct link for `curl`: `https://raw.githubusercontent.com/SuzumeMCP/apt/gh-pages/gpg.key`)

> 🔑 **Public key status:** `gpg.key` and the `dists/` metadata are placed on the `gh-pages` branch when the first release is published. As of 2026-12-29 they have not been placed yet, so the public key URLs above (both `suzumemcp.dttjp.com/apt/gpg.key` and the GitHub direct link) cannot be fetched yet. The commands below become usable once the first release is out.

## 🐧 Usage (planned — no packages published yet)

> ⚠️ **Note:** The public key is fetched from the `raw.githubusercontent.com` direct link because Cloudflare's free-plan Bot Fight Mode returns HTTP 403 when a plain `curl` requests it from `suzumemcp.dttjp.com`.

```bash
sudo install -d /usr/share/keyrings
curl -fsSL https://raw.githubusercontent.com/SuzumeMCP/apt/gh-pages/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/suzumemcp.gpg

# Stable
echo "deb [signed-by=/usr/share/keyrings/suzumemcp.gpg] https://suzumemcp.dttjp.com/apt stable main" | sudo tee /etc/apt/sources.list.d/suzumemcp.list

# PreRelease
# echo "deb [signed-by=/usr/share/keyrings/suzumemcp.gpg] https://suzumemcp.dttjp.com/apt prerelease main" | sudo tee /etc/apt/sources.list.d/suzumemcp.list

sudo apt update
```

## 🌿 Branch layout

| Branch | Contents |
| :--- | :--- |
| `main` | README, LICENSE, NOTICE |
| `gh-pages` | GitHub Pages content (`.nojekyll`, `index.html`, and future metadata / public key) |

## 🔗 Related links

- 🏠 Overview & specs: <https://github.com/SuzumeMCP/suzumemcp>
- 📚 Confirmed architecture spec §5 · §7: <https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md>
- 🍬 RPM repository: <https://github.com/SuzumeMCP/rpm>
- [Contributing guide](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md)

## 🐤 Self-hosted only

SuzumeMCP is **self-hosted software**. There is **no official cloud, hosted, or managed SaaS edition** of SuzumeMCP, and the SuzumeMCP Organization does not operate or endorse any third-party hosted service that uses the SuzumeMCP name.

- ✅ Running SuzumeMCP on your own servers, modifying it, embedding it in your own products, or offering it to your own customers or employees is welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [NOTICE](NOTICE).

## 📜 License

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
