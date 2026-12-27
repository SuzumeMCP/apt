<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🎀 apt — APT リポジトリのメタデータ＆公開鍵（Debian / Ubuntu）</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a>
</p>

> 🎀 **SuzumeMCP の Debian / Ubuntu 系向け APT リポジトリのメタデータと公開鍵のみ** を配信するリポジトリです。
>
> ✨ *MCP を、どの端末からでも。*

- 🌐 配信 URL（予定）: `https://suzumemcp.dttjp.com/apt/`（GitHub Pages を有効化し、`gh-pages` ブランチから配信）
- 📦 ここに置くもの: `dists/<suite>/...`（`Packages.gz`, `Release`, `InRelease` 等）と `gpg.key` のみ
- 🚫 **`.deb` 本体は置きません** — 実体は [`SuzumeMCP/suzumemcp` の Releases](https://github.com/SuzumeMCP/suzumemcp/releases) にアップロードし、Cloudflare Redirect Rule（302）で `/apt/pool/*` から `https://github.com/SuzumeMCP/suzumemcp/releases/download/<tag>/<file>` へ転送します

## 🍬 スイート構成

| スイート | 対応チャンネル |
| :--- | :--- |
| `stable` | 安定版（Stable） |
| `prerelease` | 準安定版（PreRelease） |

- `Packages` の `Filename:` は `pool/<tag>/<debファイル名>` の相対パスで出力します（Cloudflare 302 経由で GitHub Releases の実体を取得）
- `Release` / `InRelease` は GPG 署名します
- 🔑 公開鍵: `https://suzumemcp.dttjp.com/apt/gpg.key`（`curl` で取得する場合は GitHub 直リンク: `https://raw.githubusercontent.com/SuzumeMCP/apt/gh-pages/gpg.key`）

## 🐧 使い方（予定・パッケージ未公開）

> ⚠️ **注意:** 公開鍵を `raw.githubusercontent.com` の GitHub 直リンクから取得しているのは、`suzumemcp.dttjp.com` から素の `curl` で取得したときに Cloudflare 無料プランの Bot Fight Mode が返す HTTP 403 を回避するためです。

```bash
sudo install -d /usr/share/keyrings
curl -fsSL https://raw.githubusercontent.com/SuzumeMCP/apt/gh-pages/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/suzumemcp.gpg

# 安定版
echo "deb [signed-by=/usr/share/keyrings/suzumemcp.gpg] https://suzumemcp.dttjp.com/apt stable main" | sudo tee /etc/apt/sources.list.d/suzumemcp.list

# 準安定版を使う場合
# echo "deb [signed-by=/usr/share/keyrings/suzumemcp.gpg] https://suzumemcp.dttjp.com/apt prerelease main" | sudo tee /etc/apt/sources.list.d/suzumemcp.list

sudo apt update
```

## 🌿 ブランチ構成

| ブランチ | 内容 |
| :--- | :--- |
| `main` | README・LICENSE |
| `gh-pages` | GitHub Pages 配信内容（`.nojekyll`, `index.html`、および将来のメタデータ／公開鍵） |

## 🔗 関連リンク

- 🏠 総括・仕様: <https://github.com/SuzumeMCP/suzumemcp>
- 📚 アーキテクチャ確定仕様 §5・§7: <https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md>
- 🍬 RPM リポジトリ: <https://github.com/SuzumeMCP/rpm>
- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) · [セキュリティ](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md)

## 📜 ライセンス

MIT — Copyright (c) 2026 SuzumeMCP Contributors
