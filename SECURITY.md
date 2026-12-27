# セキュリティポリシー / Security Policy

[日本語](#日本語) | [English](#english)

---

## 日本語

### サポート対象バージョン

セキュリティ修正は、**最新リリース**と **`main` ブランチ**にのみ提供します。古いリリースには修正を戻しません。問題が見つかった場合は、最新リリースへ更新してください。

| バージョン | サポート |
| --- | --- |
| 最新リリース（[Releases](https://github.com/h-sugah/video-scripter/releases) を参照） | ✅ |
| `main` ブランチ | ✅ |
| それより古いリリース | ❌ |

### 脆弱性の報告方法

**脆弱性は、公開の Issue・Pull Request・Discussions には書かないでください。**

GitHub の非公開脆弱性報告（Private vulnerability reporting）から報告してください。

👉 **[脆弱性を非公開で報告する](https://github.com/h-sugah/video-scripter/security/advisories/new)**

（リポジトリの **Security** タブ → **Report a vulnerability** からも開けます）

報告には、分かる範囲で次の情報を含めてください。

- 脆弱性の種類と、想定される影響
- 対象のバージョン（リリースのタグ、またはコミット）
- 再現手順（設定、実行したコマンド、送信したリクエストなど）
- 動作環境（OS、Node.js のバージョン、LAN 公開モードの有無など）
- 概念実証（PoC）のコードやログ（あれば）

### 報告後の流れ

本プロジェクトは個人で開発しているため、以下は**努力目標**です。

1. **受付の返信**: 報告から **7 日以内** を目安に返信します。
2. **調査**: 内容を確認し、脆弱性かどうか、影響の大きさを判断して、結果をお伝えします。
3. **修正と公開**: 修正版をリリースした後、GitHub Security Advisory として内容を公開します。希望があれば、報告者のお名前（またはアカウント）を謝辞として記載します。

修正が公開されるまでは、脆弱性の詳細を公開しないようご協力をお願いします。

### 対象範囲

本アプリは、**ユーザー自身の PC 上で動かすことを前提**としたツールです。デフォルトでは `127.0.0.1`（localhost）でのみ待ち受け、`HOST` を指定した場合のみ同一 LAN 内に公開されます（LAN 公開モード）。

**対象となるもの（例）**

- 本リポジトリのコード（サーバー `server/`、フロントエンド `src/`）の脆弱性
- localhost 限定の制限や、LAN 公開モードの認証・CSRF 対策の回避
- 保存された API キーなどの秘密情報が漏えいする問題
- 細工した動画ファイルやリクエストによる、任意のファイル操作・コマンド実行
- 本アプリが依存するパッケージの脆弱性のうち、本アプリで実際に悪用できるもの

**対象外となるもの**

- README に既知の制限として記載している事項
  - LAN 公開モードが平文の HTTP 通信であること
  - リバースプロキシを手前に置いた場合に、本アプリの認証が素通りすること
- 端末そのものへのアクセス権（ログイン済みの PC、`data/` ディレクトリの読み書き権限など）を前提とする攻撃
- 外部の AI サービス（OpenAI、Anthropic、Google、LM Studio）側の脆弱性や挙動
- 本アプリで悪用できる経路のない、依存パッケージの脆弱性の指摘のみのもの
- ソーシャルエンジニアリングや、物理的なアクセスを必要とする攻撃

---

## English

### Supported Versions

Security fixes are provided only for the **latest release** and the **`main` branch**. Fixes are not backported to older releases, so please upgrade to the latest release.

| Version | Supported |
| --- | --- |
| Latest release (see [Releases](https://github.com/h-sugah/video-scripter/releases)) | ✅ |
| `main` branch | ✅ |
| Older releases | ❌ |

### Reporting a Vulnerability

**Please do not report security vulnerabilities through public issues, pull requests, or discussions.**

Report them privately through GitHub's Private vulnerability reporting:

👉 **[Report a vulnerability privately](https://github.com/h-sugah/video-scripter/security/advisories/new)**

(You can also open it from the repository's **Security** tab → **Report a vulnerability**.)

Please include as much of the following as you can:

- The type of vulnerability and its potential impact
- The affected version (release tag or commit)
- Steps to reproduce (configuration, commands, requests sent, etc.)
- Your environment (OS, Node.js version, whether LAN mode is enabled, etc.)
- Proof-of-concept code or logs, if available

### What to Expect

This is a personal project, so the following are **best-effort targets**:

1. **Acknowledgement**: We aim to respond **within 7 days** of your report.
2. **Assessment**: We will investigate, determine whether the issue is a vulnerability and how severe it is, and share the outcome with you.
3. **Fix and disclosure**: After a fixed version is released, we will publish a GitHub Security Advisory. If you wish, we will credit you by name or account.

Please do not disclose the details publicly until a fix has been released.

### Scope

This application is designed to **run on the user's own computer**. By default it listens only on `127.0.0.1` (localhost); it is exposed to the local network only when `HOST` is set (LAN mode).

**In scope (examples)**

- Vulnerabilities in this repository's code (server `server/`, frontend `src/`)
- Bypassing the localhost-only restriction, or the authentication / CSRF protection of LAN mode
- Leakage of stored secrets such as API keys
- Arbitrary file access or command execution via crafted video files or requests
- Vulnerabilities in dependencies that are actually exploitable through this application

**Out of scope**

- Limitations already documented in the README
  - LAN mode uses plain HTTP
  - Placing a reverse proxy in front of the app causes its authentication to be bypassed
- Attacks that require access to the machine itself (a logged-in computer, read/write access to the `data/` directory, etc.)
- Vulnerabilities or behavior of external AI services (OpenAI, Anthropic, Google, LM Studio)
- Reports that only flag a dependency vulnerability with no exploitable path in this application
- Social engineering or attacks requiring physical access
