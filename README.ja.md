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

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🎀 **SuzumeMCP の Debian / Ubuntu 系向け APT リポジトリのメタデータと公開鍵のみ** を配信するリポジトリです。
>
> ✨ *MCP を、どの端末からでも。*

> 🚧 **SuzumeMCP はセルフホスト専用です。** 公式のクラウド版・ホスト版・SaaS 版は存在しません。下の「セルフホスト専用」の節と [NOTICE](NOTICE) の商標条項を見てね。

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
- 🔑 公開鍵（初回リリース時に配置）: `https://suzumemcp.dttjp.com/apt/gpg.key`（`curl` で取得する場合は GitHub 直リンク: `https://raw.githubusercontent.com/SuzumeMCP/apt/gh-pages/gpg.key`）

> 🔑 **公開鍵の状態:** `gpg.key` と `dists/` のメタデータは初回リリース公開時に `gh-pages` ブランチへ配置します。2026-12-29 時点ではまだ配置していないため、上の公開鍵 URL（`suzumemcp.dttjp.com/apt/gpg.key` と GitHub 直リンクの両方）は取得できません。下の使い方コマンドは初回リリース後に利用できます。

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
| `main` | README・LICENSE・NOTICE |
| `gh-pages` | GitHub Pages 配信内容（`.nojekyll`, `index.html`、および将来のメタデータ／公開鍵） |

## 🔗 関連リンク

- 🏠 総括・仕様: <https://github.com/SuzumeMCP/suzumemcp>
- 📚 アーキテクチャ確定仕様 §5・§7: <https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md>
- 🍬 RPM リポジトリ: <https://github.com/SuzumeMCP/rpm>
- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) · [セキュリティ](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。
