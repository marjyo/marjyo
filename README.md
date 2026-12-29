# Marjyo

[English](#english)

Marjyo は、受託開発・SI のための仕様書エディタです。仕様書の編集、レビュー、版数管理、Excel・Word への出力を 1 つのデスクトップアプリで行えます。

このリポジトリでは、アプリの配布と、不具合・要望の受け付けを行います。

> 本リポジトリはソースコードを含みません。利用は[利用規約](https://marjyo.com/legal/terms.html)に従います。

## 主な機能

- **編集**：本文と表を章・項目ごとに編集し、出力時のレイアウトを確認できます。ID は自動で採番され、参照も追従します。
- **AI の提案**：ヒアリングメモや議事録から要件定義書のたたき台を作成したり、選んだ章を書き直したりできます。変更は差分で表示され、採用したものだけが反映されます。
- **レビュー**：表のセルや本文の行に指摘を登録し、対応状況を一覧で管理できます。
- **版数の比較**：任意の 2 版を、本文と表の行・セル単位で比較できます。
- **出力**：Excel 方眼紙と Word で出力できます。お客様の Excel 様式への差し込みにも対応しています。

テンプレートは、要件定義書、基本設計書、詳細設計書、画面設計書、テーブル定義書、API 設計書、テスト仕様書の 7 種類です。

## 動作環境

| 項目 | 内容 |
|---|---|
| OS | macOS（Apple Silicon / Intel）、Windows（64bit） |
| ネットワーク | 初回サインイン、購入、AI の利用時に必要です |
| アカウント | メールアドレスと確認コードでサインインします |
| AI（任意） | ご自身の API キー（OpenAI、Anthropic、Gemini、Azure OpenAI、OpenAI 互換サービス）、または Claude Code |

AI を使わなくても、編集・レビュー・出力の機能を利用できます。

## ダウンロード

正式版は [Releases](https://github.com/marjyo/marjyo/releases) で公開します。変更内容は [CHANGELOG](CHANGELOG.md) に記載します。

## 料金

| 項目 | 内容 |
|---|---|
| 無料トライアル | 初回サインインの日を含む 30 日間、全機能を利用できます |
| 料金 | 990円（税込）の買い切り。利用期限はありません |
| 使える台数 | 1 ライセンスで PC 2 台まで |
| AI の利用料 | 料金には含まれません。各 AI サービスとの契約に従います |

トライアルが終わっても、自動で課金されることはありません。PC 上のファイルもそのまま残ります。

## データの保存先

仕様書は、プロジェクトフォルダの `.spec/` に YAML と Markdown で保存されます。仕様書の本文とファイル名が Marjyo のサーバーに送信されることはありません。AI を使うときは、選んだ範囲がお使いの PC から AI サービスに直接送信されます。

## お問い合わせ

| 内容 | 窓口 |
|---|---|
| 不具合の報告・機能の要望 | [Issues](https://github.com/marjyo/marjyo/issues/new/choose) |
| 脆弱性の報告 | [セキュリティポリシー](SECURITY.md)をご覧ください。Issue には書き込まないでください |
| 購入、ライセンス、そのほかのご質問 | [support@marjyo.com](mailto:support@marjyo.com) |

Issue は誰でも閲覧できます。API キー、確認コード、メールアドレス、お客様の機密情報は書き込まないでください。

## ライセンス

Marjyo はプロプライエタリソフトウェアです。詳しくは [LICENSE](LICENSE.md) をご覧ください。Marjyo は Code - OSS をもとに開発しています。第三者ソフトウェアについては [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES.md) に記載しています。

---

## English

Marjyo is a specification editor for contract development and system integration teams. It brings editing, review, version comparison, and Excel and Word output together in one desktop app.

This repository is used to distribute the app and to receive bug reports and feature requests.

> This repository does not contain source code. Use of Marjyo is subject to the [Terms of Service (Japanese)](https://marjyo.com/legal/terms.html).

### Features

- **Editing**: Edit text and tables by section and item while checking the output layout. IDs are numbered automatically, and references follow when an ID changes.
- **AI suggestions**: Draft a requirements document from interview notes or meeting minutes, or rewrite a selected section. Changes appear as diffs, and only the ones you accept are applied.
- **Review**: Attach comments to table cells or lines of text and track their status in a list.
- **Version comparison**: Compare any two versions, down to individual lines, table rows and cells.
- **Output**: Export to grid-style Excel sheets and Word. You can also fill in your client's own Excel format.

Seven templates are included: requirements, basic design, detailed design, screen design, table definition, API design and test specification.

### System requirements

| Item | Details |
|---|---|
| OS | macOS (Apple Silicon / Intel), Windows (64-bit) |
| Network | Required for first sign-in, purchase and AI features |
| Account | Sign in with an email address and a confirmation code |
| AI (optional) | Your own API key (OpenAI, Anthropic, Gemini, Azure OpenAI or an OpenAI-compatible service), or Claude Code |

Editing, review and output all work without AI.

### Download

Official versions are published on [Releases](https://github.com/marjyo/marjyo/releases). Changes are listed in the [CHANGELOG](CHANGELOG.md).

### Pricing

| Item | Details |
|---|---|
| Free trial | All features for 30 days, including the day you first sign in |
| Price | One-time purchase of ¥990 (tax included), with no expiry |
| Devices | Up to 2 PCs per license |
| AI usage fees | Not included. Your agreement with each AI service applies |

You are not charged automatically when the trial ends, and the files on your PC stay as they are.

### Where your data is stored

Specifications are saved as YAML and Markdown in the `.spec/` folder of your project. Their contents and file names are not sent to Marjyo's servers. When you use AI, the selected content is sent directly from your PC to the AI service.

### Contact

| Topic | Where |
|---|---|
| Bug reports and feature requests | [Issues](https://github.com/marjyo/marjyo/issues/new/choose) |
| Vulnerability reports | See the [security policy](SECURITY.md). Please do not open an issue |
| Purchases, licenses and other questions | [support@marjyo.com](mailto:support@marjyo.com) |

Issues are public. Do not include API keys, confirmation codes, email addresses or confidential client information.

### License

Marjyo is proprietary software. See [LICENSE](LICENSE.md). Marjyo is built on Code - OSS. Third-party software is described in [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES.md).
