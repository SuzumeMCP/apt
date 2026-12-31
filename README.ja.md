<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# apt

<p align="center"><b>🎀 apt — APT リポジトリのメタデータ＆公開鍵（Debian / Ubuntu）</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a> ・
  <a href="https://github.com/SuzumeMCP/consoles">🖥️ Consoles</a>
</p>

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🎀 **SuzumeMCP の Debian / Ubuntu 系向け APT リポジトリのメタデータと公開鍵** を配信するリポジトリです。
>
> ✨ *MCP を、どの端末からでも。*

> 🚧 **SuzumeMCP はセルフホスト専用です。** 公式のクラウド版・ホスト版・SaaS 版は存在しません。下の「セルフホスト専用」の節と [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) の商標方針を見てね。

- 🌐 配信 URL: `https://suzumemcp.dttjp.com/apt/`（GitHub Pages を有効化し、`gh-pages` ブランチから配信）
- 📦 ここに置くもの: `dists/<suite>/...`（`Packages.gz`, `Release`, `InRelease` 等）と `gpg.key` のみ
- 🚫 **`.deb` 本体は置きません** — 実体は [`SuzumeMCP/suzumemcp` の Releases](https://github.com/SuzumeMCP/suzumemcp/releases) にアップロードし、Cloudflare Redirect Rule（302）で `/apt/pool/*` から `https://github.com/SuzumeMCP/suzumemcp/releases/download/<tag>/<file>` へ転送します

## 🍬 スイート構成

| スイート | 対応チャンネル |
| :--- | :--- |
| `stable` | 安定版（Stable） |
| `prerelease` | 準安定版（PreRelease） |

- `Packages` の `Filename:` は `pool/<tag>/<debファイル名>` の相対パスで出力します（Cloudflare 302 経由で GitHub Releases の実体を取得）
- `Release` / `InRelease` は GPG 署名します
- 🔑 公開鍵: `https://suzumemcp.dttjp.com/apt/gpg.key`

## 🐧 使い方

> ⚠️ **注意:** 公開鍵の URL は `https://suzumemcp.dttjp.com` に統一しています。公開鍵は初回リリース時に `gh-pages` へ配置されます（それまでは未配置で取得できません）。`apt` 本体（APT の User-Agent）は Cloudflare を通過しますが、ドメインへ素の `curl` / `wget` で取得すると Bot Fight Mode で 403 になるため、Cloudflare 側で `/apt/gpg.key`（と `/rpm/gpg.key`）を Skip 対象にします。

```bash
sudo install -d /usr/share/keyrings
curl -fsSL https://suzumemcp.dttjp.com/apt/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/suzumemcp.gpg

# 安定版
echo "deb [signed-by=/usr/share/keyrings/suzumemcp.gpg] https://suzumemcp.dttjp.com/apt stable main" | sudo tee /etc/apt/sources.list.d/suzumemcp.list

# 準安定版を使う場合
# echo "deb [signed-by=/usr/share/keyrings/suzumemcp.gpg] https://suzumemcp.dttjp.com/apt prerelease main" | sudo tee /etc/apt/sources.list.d/suzumemcp.list

sudo apt update
```

公開されているパッケージとバージョンは [`SuzumeMCP/suzumemcp` の Releases](https://github.com/SuzumeMCP/suzumemcp/releases) で確認できます。

## 🌿 ブランチ構成

| ブランチ | 内容 |
| :--- | :--- |
| `main` | README・LICENSE・NOTICE |
| `gh-pages` | GitHub Pages 配信内容（`.nojekyll`, `index.html`, `dists/`, `gpg.key`） |

## 🔗 関連リポジトリ

- 🏠 総括・仕様: [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp)
- 📚 アーキテクチャ確定仕様 §5・§7: [`SuzumeMCP/suzumemcp/docs/architecture.md`](https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md)
- 🍬 RPM リポジトリ: [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm)
---

## 🐦 SuzumeMCP について

**SuzumeMCP** は、*MCP を、どの端末からでも。* を掲げるオープンソース・セルフホストの MCP（Model Context Protocol）エコシステムです。1 つの **Server**、外向き接続だけで動く **Suzume Node Protocol**（`v0.2.0`）、管理用の **コンソール**、あらゆる端末やサービスを安全に Server へつなぐ **Nodes** で構成されます。

### 🏠 リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィールと全リポジトリ共通のコミュニティファイル（Issue / PR テンプレート・セキュリティポリシー・コントリビューションガイド） |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli` をまとめて紹介 |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 総合案内・リリース／配布アーキテクチャ・統合 Stable / PreRelease リリースの umbrella リポジトリ |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | ランディングページ・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

### 🌐 配信・ドキュメント

- 公式サイト: <https://suzumemcp.dttjp.com> ・ Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- 共通規約: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) ・ [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 コントリビューション

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) ・ [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) ・ [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) と [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。
