# Robocopy Scheduler

[![Latest Release](https://badgen.net/github/release/chililikobo/RobocopyScheduler)](https://github.com/chililikobo/RobocopyScheduler/releases/latest)
[![Downloads](https://badgen.net/github/assets-dl/chililikobo/RobocopyScheduler)](https://github.com/chililikobo/RobocopyScheduler/releases/latest)
[![License](https://badgen.net/badge/license/Free%20%2F%20Commercial/purple)](#editions--licensing)
[![Platform](https://badgen.net/badge/platform/Windows%2011%20%2F%20Server%202025/black)](https://chililikobo.github.io/en/robocopyscheduler.html)

[English](#english) | [日本語](#日本語)

---

## English

Robocopy Scheduler is an intuitive GUI frontend and scheduling management tool designed to automate and simplify Windows standard "Robocopy" command tasks. Without remembering complex command-line arguments, you can easily configure advanced file transfer settings and run automated background backups.

![Robocopy Scheduler Demo](https://chililikobo.github.io/img/RobocopyScheduler_ani.gif)

### Key Features

- **Intuitive GUI & Advanced Options**: Easily configure backup modes such as **Mirror (/MIR)**, **Safe Add (/E)**, or **Update (/E /XO)**, multi-threading, SMB compression (`/COMPRESS`), bypassing access denial (`/ZB`), one-shot **Dry Run (/L)**, and easy Robocopy detailed log file output (`/UNILOG`, `/UNILOG+`, `/LOG`, `/LOG+`) with an **Open Log** button.
- **Flexible Automated Scheduling**: Supports Daily, Hourly, Weekly, Monthly, and advanced **Custom (Cron)** schedule expressions.
- **Sleep Prevention & System Tray Residency**: Blocks system sleep while waiting for schedules and supports background startup on Windows boot.
- **Real-Time Progress, Log Management & CSV Export**: Shows live elapsed time, previous run duration, processed count, transferred size, and transfer speed (MB/s) in the status bar without slowing down copies, and displays file/folder summaries and error details in real-time with CSV export capability.
- **Multi-Channel Notifications**: Automatically sends backup results, file/folder summaries, and duration to **Slack Webhooks** or **ntfy.sh**.
- **Multilingual UI (16 Languages)**: Supports English, Japanese, Chinese (Simplified & Traditional), Korean, Spanish, German, French, Portuguese (Brazil), Italian, Russian, Turkish, Indonesian, Vietnamese, Thai, and Polish with automatic OS language detection and instant switching.
- **Native AOT Compiled**: Built with .NET 10 (Native AOT) as a standalone portable application with no external runtime requirements.

### Quick Start

1. Extract the downloaded archive and place the entire folder in any directory, then run `RobocopyScheduler.exe` inside it.
2. Click **Add New** in the "Job Settings" tab to create a backup job, then select your Source and Destination folders.
3. Configure your desired backup mode, performance options, and schedule settings.
4. Check **Enable schedule for this job** and click **Save Job** (you can also test safely with **Dry Run (/L)** or run immediately with **Run Now**).

### Editions & Licensing

- **Free Edition**: Fully free for personal environments and non-managed devices. In corporate environments, a 14-day free trial is available upon initial launch to evaluate all Pro features; after the trial, all features except scheduled automatic execution remain available (manual execution only).
- **Pro Edition**: Unlocks all features, including automated scheduled execution, in corporate environments (e.g., domain-joined PCs or Entra ID environments).

### Terms & Disclaimer

- **License**: Provided as Free and Pro Editions. Secondary distribution is prohibited.
- **Data Privacy**: No external transmission of log data (excluding license validation and optional user-configured notifications via Slack/ntfy.sh).
- **Warranty**: Provided "As-Is". The author assumes no responsibility for any damages resulting from the use of this software.

### Credits (External Libraries)
This application incorporates open-source components. For detailed copyright notices and license agreements, refer to [ThirdPartyNotices.md](ThirdPartyNotices.md).

### Links & Contact

- **Developer**: chilili kobo
- **Website**: [https://chililikobo.github.io/en/](https://chililikobo.github.io/en/)
- **X (Twitter)**: [@chililikobo](https://x.com/chililikobo)
- **Email**: chilili.kobo@gmail.com

---

## 日本語

Robocopy Scheduler（ロボコピー・スケジューラー）は、Windows標準の強力なファイルコピーコマンド「Robocopy」を直感的かつ手軽に操作・自動化するためのスケジュール管理＆GUIフロントエンドツールです。複雑なコマンドラインオプションを覚えることなく、完全同期やマルチスレッド転送などの高度な設定をGUI上で構成し、バックグラウンドでの自動バックアップを実現します。

### 主な機能

- **直感的GUI設定と多機能オプション**: **完全同期 (/MIR)**、**安全追加 (/E)**、**最新化 (/E /XO)** などのバックアップ方式をワンクリックで設定可能。マルチスレッド転送、SMB圧縮 (`/COMPRESS`)、アクセス権エラー回避 (`/ZB`)、事前確認用のワンショット **ドライラン (/L)**、「ログを開く」ボタン付きの Robocopy 詳細ログ出力設定（`/UNILOG`, `/UNILOG+`, `/LOG`, `/LOG+`）にも対応しています。
- **柔軟な自動スケジュール**: 毎日、毎時、毎週、毎月だけでなく、**カスタム (Cron式)** による高度なスケジュール設定が可能です。
- **スリープ防止＆タスクトレイ常駐**: スケジュール待機中のPC自動スリープをブロックする機能を搭載。Windows起動時のバックグラウンド自動起動にも対応しています。
- **リアルタイム進捗・ログ管理とCSVエクスポート**: コピー速度に影響を与えず経過時間・前回所要時間・処理済み件数・転送量・転送速度（MB/s）をステータスバーにリアルタイム表示。実行結果サマリー（ファイル数・フォルダ数・所要時間）やエラー詳細を一覧表示し、CSV形式で出力可能です。
- **多重外部通知機能**: バックアップ実行結果・サマリー（ファイル数・フォルダ数）・所要時間を **Slack Webhook** や **ntfy.sh** へ自動送信できます。
- **多言語UI対応（16言語）**: 英語、日本語、中国語（簡体字・繁体字）、韓国語、スペイン語、ドイツ語、フランス語、ポルトガル語（ブラジル）、イタリア語、ロシア語、トルコ語、インドネシア語、ベトナム語、タイ語、ポーランド語に対応。初回起動時のOS表示言語自動判別および全体設定からの即時切り替えに対応しています。
- **Native AOT コンパイル**: .NET 10 (Native AOT) により単体動作し、.NETランタイムなどの追加インストールは不要です（ポータブル対応）。

### 使い方

1. ダウンロードしたアーカイブを展開し、フォルダごと任意の場所に配置して、その中の `RobocopyScheduler.exe` を起動します。
2. 「ジョブ設定」タブで「新規追加」をクリックし、コピー元フォルダとコピー先フォルダを指定します。
3. バックアップ方式、転送オプション、実行スケジュールを設定します。
4. 「このジョブのスケジュールを有効にする」にチェックを入れて「ジョブを保存」します（「ドライラン (/L)」による事前確認や「今すぐ手動実行」による即時実行も可能です）。

### エディションとライセンス

- **Free版**: 個人環境や非管理デバイスでは、完全無料で全機能をご利用いただけます。企業環境でも初回起動から14日間は全機能（スケジュール実行含む）を無料でお試しいただけるトライアル期間が適用され、期間終了後も手動実行機能は引き続きご利用いただけます（スケジュール自動実行のみ制限）。
- **Pro版**: 企業環境（ドメイン参加PCやEntra ID環境など）において、スケジュール実行機能を含むすべての機能を利用するために必要です。

### 利用規約・免責事項

- **ライセンス**: Free Edition および Pro Edition として提供。二次配布は原則禁止します。
- **外部通信**: ユーザーが任意で設定した外部通知（Slack / ntfy.sh）およびライセンス認証通信を除き、ログ等の情報を無断送信することはありません。
- **免責事項**: 本ソフトウェアは「現状有姿（As-Is）」で提供され、使用により生じた一切の損害について作者は責任を負いません。

### 外部ライブラリ（クレジット）
本ソフトウェアはオープンソースコンポーネントを使用しています。各コンポーネントの著作権表示およびライセンス条文の詳細は [ThirdPartyNotices.md](ThirdPartyNotices.md) をご参照ください。

### リンク・連絡先

- **制作者**: chilili kobo
- **ウェブサイト**: [https://chililikobo.github.io/](https://chililikobo.github.io/)
- **X (旧Twitter)**: [@chililikobo](https://x.com/chililikobo)
- **メール**: chilili.kobo@gmail.com
