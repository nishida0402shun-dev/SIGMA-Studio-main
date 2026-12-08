# SIGMA Web Clipper 詳細設計ドラフト

- 状態: Draft（設計レビュー前。実装承認ではない）
- 作成日: 2026-12-08
- 対象: SIGMA Studio / SIGMA Core / Google Chrome
- 調査対象: Studio main（98a1323d53e0a4867727cf4db422e852163c6912）、Core main（e8eaa8d647a021cc5a8792c66910c587e800c608）

## 1. 目的

Chromeで閲覧中のページから、ユーザーが必要な素材を見つけて選択し、実ファイルをSIGMA Coreの共通ストレージへ保存する。

単なるURLブックマークではなく、Web素材の収集・原本保存・出典管理を行う。将来的なAI分類・検索は拡張可能な設計とするが、初期リリースの必須要件には含めない。

## 2. ユーザー合意済み要件

| 項目 | 要件 |
|---|---|
| ブラウザ | Google Chrome |
| 対象 | 画像、動画、音声、PDF、SVG、アイコン、その他取得可能なファイル |
| 自動収集 | 拡張機能ボタンから現在のタブを解析し、素材候補を一覧表示 |
| 画像の検出範囲 | ページ上に表示されている画像。非表示・未表示素材を無差別に収集しない |
| 手動収集 | ページ上をドラッグして四角形の範囲を指定 |
| 範囲選択後 | 範囲内の素材候補を一覧表示し、ユーザーが保存対象を選ぶ |
| 保存方式 | URLだけでなく実ファイルを保存 |
| 保存先 | SIGMA Coreの共通DB・Blob Storage |
| 分類 | 保存時のカテゴリ指定は必須にせず、後から整理可能にする |

## 3. 既存リポジトリ調査結果

### 3.1 SIGMA Core

確認した既存機能:

- CoreService.registerObject() が原本バイト列を受け取り、SHA-256を計算して登録する。
- LocalBlobStoreはSHA-256 content-addressed storageを提供し、同一内容を重複保存しない。
- CoreRepositoryはSQLiteでSourceObject、BlobReference、抽出情報等を管理する。
- SourceObjectMetadata.customは任意のJSONオブジェクトを保持できる型になっている。
- CoreRepositoryはmetadataをJSONとして永続化する。
- registerObject() は明示的なWorkspace IDとwrite権限を要求する。

注意点:

- 現在の抽出器は一般的な全ファイルの内容解析を保証しない。テキスト、PDF、PNG/JPEG OCR等と、未対応形式の原本保存は分けて扱う。
- 動画・音声・Office形式等について、テキスト抽出・サムネイル生成・内容解析が実装済みとは判断しない。
- CoreのREADMEにはStudio統合が未接続と読める記述が残るが、現行Studio側にはSource Material用途のCore連携が存在する。READMEと現行Studio実装・監査文書の記述に差があるため、ドキュメント更新時に整合を取る。

### 3.2 SIGMA Studio

確認した既存機能:

- vendor/sigma-coreを通じてCoreソースを参照する構成がある。
- apps/desktop/electron/source-material/source-material-service.ts がCoreRepository、LocalBlobStore、CoreServiceを初期化する。
- DB/Blob保存先は <userData>/data/sigma-core/core.sqlite および <userData>/data/sigma-core/blobs。
- Source MaterialにはWorkspace登録・一覧・原本取得・検索・削除・復元の処理がある。
- Rendererからの操作はElectron IPCで受け、Main Window以外のsenderを拒否する。
- Studioは既存SigmaDoc編集ストアを引き続き使用し、Core-backed Source Materialは別の素材ライブラリとして扱う。

現行制約:

- SourceMaterialService.importBytes() はPDFまたは特定のテキスト形式に限定している。
- 現行Source Materialの最大入力サイズは50 MiB。
- 現行IPCのファイル追加はElectronのファイル選択ダイアログを起点とし、Chrome拡張から直接呼び出すAPIではない。

### 3.3 CI証拠

- Core commit e8eaa8dに対するGitHub Actions run 41043864108は成功。Node.js 22/24のChecksとWindows OCR jobが成功。
- Studio commit 49b3176に対するChecks run 41051379771は成功。Windows desktop build、Core MCP round-trip、NSIS installer build/install検証を含む4 jobが成功。
- Studioの後続release commit 98a1323に対して、今回取得したpushイベントのworkflow runsは0件。したがって上記Studio CIは現行HEADそのものの実行結果とは表現しない。
- 今回はリポジトリ調査のみ。ローカル作業ツリーの未コミット変更、実機Chrome、実際のWebサイトからの取得動作は確認していない。

## 4. 推奨アーキテクチャ

    Chrome
      ├─ Extension Service Worker (MV3)
      ├─ Content Script
      │    ├─ 表示素材の検出
      │    └─ 範囲選択オーバーレイ
      └─ Side Panel UI
           ├─ 自動検出候補一覧
           ├─ 範囲選択候補一覧
           ├─ プレビュー・複数選択
           └─ 保存先Workspace選択
                    |
                    | 認証済みローカル接続
                    v
    SIGMA Studio Electron Main
      └─ Web Clipper Bridge（新設）
           └─ SourceMaterialService（一般バイナリ登録処理を追加）
                |
                v
    SIGMA Core
      ├─ CoreService / CoreRepository
      └─ LocalBlobStore
           ├─ 原本ファイル
           └─ SQLiteメタデータ・出典情報

### 4.1 Chrome拡張

Manifest V3を採用する。

- Content Script: ページDOMの読み取り、要素矩形の取得、範囲選択UI。
- Service Worker: 権限確認、素材URLからのバイト取得、Bridgeへのアップロード。
- Side Panel: 候補一覧、プレビュー、保存操作、Workspace選択。
- ページ上のJavaScriptを拡張の特権コンテキストで実行しない。
- ページから受け取ったURL・MIME・ファイル名はすべて未信頼入力として検証する。

### 4.2 自動検出

初期候補:

- 画像: DOM上で表示状態にあるimg / pictureの実際の表示ソース（currentSrcを優先）。
- 動画: 表示状態のvideo要素と、その再生ソース。
- 音声: audio要素と、そのソース。
- PDF・その他ファイル: ページ上の表示リンクや埋め込み要素のうち、既知の拡張子/MIMEから判定できるもの。

重複排除:

- 同じURLを持つ候補をまとめる。
- srcsetとcurrentSrcが同じ実体を指す場合は重複候補を作らない。
- 最終的な同一ファイル判定はCoreのSHA-256で行う。

初期対象外または要検証:

- 非表示DOM要素、画面に出ていない遅延読み込み画像。
- CSS背景画像、Canvas、WebGL、DRM保護ストリーム。
- 認証・署名付きURL、blob URL、ページ内スクリプトでのみ復号されるメディア。
- ブラウザのセキュリティ境界を回避する取得処理。

※ CSS背景画像を「表示されている画像」に含めるかは、実装着手前の確認事項とする。

### 4.3 範囲選択

- 拡張機能起動後、ユーザーが範囲選択モードを明示的に開始する。
- ページ上に選択オーバーレイを表示し、ドラッグ矩形を描画する。
- 要素のgetBoundingClientRect()と矩形の交差判定で候補を抽出する。
- 範囲内の画像・動画・音声・対象ファイルリンクを候補一覧に表示する。
- ユーザーがチェックした候補だけ保存する。
- 初期版では選択中にページをスクロールする操作や、iframe内の要素選択は制限・要検証とする。

### 4.4 ファイル取得

- Content ScriptからURL候補をService Workerへ渡す。
- 実ファイル取得はService Worker側で行い、必要なサイト権限をユーザーに要求する。
- 現在のタブへの一時的な権限だけで取得できない別オリジンのCDNは、追加のhost permissionが必要になる場合がある。
- 取得できない場合はURLだけを成功扱いで保存せず、取得失敗として表示する。
- MIMEと拡張子だけを信用せず、サイズ・レスポンス・可能な範囲のファイルシグネチャを検証する。
- 認証失敗、CORS/権限不足、HTTPエラー、取得サイズ超過、DRM等は個別の失敗理由を表示する。

### 4.5 SIGMA Coreへの保存

Studio側に一般バイナリ用の登録メソッドを追加する。

- 既存のPDF/TXT/Markdown/CSVインポート経路を壊さない。
- 一般バイナリは原本保存を主目的とし、抽出未対応でも原本保存とメタデータ登録を可能にする。
- CoreのSHA-256重複排除を利用する。
- 初期版では既存Source Materialの50 MiB上限を暫定候補とする。ただし動画・音声の大容量ファイルに対応するには上限とストリーミング設計の再検討が必要。
- Workspaceは拡張機能上でユーザーが明示的に選択する。自動選択・暗黙のWorkspace作成は禁止。
- 保存時にカテゴリ指定は必須にしない。

### 4.6 保存メタデータ

CoreのSourceObjectMetadata.customを利用する案:

    {
      "capture": {
        "sourcePageUrl": "取得元ページURL（機密クエリを除去した値）",
        "sourceAssetUrl": "取得元素材URL（機密クエリを除去した値）",
        "capturedAt": "ISO-8601",
        "captureMethod": "auto | region",
        "elementType": "img | video | audio | link | embed",
        "pageTitle": "取得元ページタイトル",
        "altText": "画像の代替テキスト（存在する場合）"
      }
    }

- 実際の取得URLに含まれる署名・認証クエリは、原則として永続メタデータに保存しない。
- 元ファイル名、MIME、サイズ、SHA-256はCoreの標準メタデータで管理する。
- custom metadataはCoreRepositoryでJSON永続化される。CoreServiceの登録入力から渡すための追加実装と往復テストが必要。
- タグやAI説明文は後続機能として追加可能にする。

## 5. Chrome拡張とStudio間の接続

候補はNative Messagingとloopback HTTP Bridgeの2方式。

### 推奨案: 専用loopback HTTP Bridge

Studioに既存Web AI Bridgeとは別のWeb Clipper専用Bridgeを追加する。

理由:

- Studio側にはローカルHTTP Bridgeの実装パターンが既にある。
- Chrome拡張からHTTPで素材を送信できる。
- 既存Web AI APIの2 MiBリクエスト制限やWeb AI専用Origin許可を流用せず、素材アップロード用の制限・認証を独立管理できる。

必須セキュリティ要件:

- 127.0.0.1のみでlistenし、外部ネットワークに公開しない。
- Chrome拡張IDを固定・許可リスト化し、OriginとHostを検証する。
- 初回ペアリングは短時間有効な一回限りコードとユーザー承認を必須にする。
- ペアリング後は十分な強度のBearer tokenを使用し、tokenは拡張Service Workerのみから利用する。
- tokenは失効・再発行可能にする。
- CORSをワイルドカード許可しない。Origin不一致、CSRF、DNS rebinding、Host header不正を拒否する。
- Workspace IDはリクエスト値をそのまま信頼せず、Studio側で登録済みWorkspaceと権限を検証する。
- リクエストサイズ、同時アップロード数、タイムアウト、ファイル名、MIMEを制限・検証する。
- アップロード本文は既存Web AI Bridgeの2 MiB JSON上限とは別に扱う。

API案:

| Method | Path | 用途 |
|---|---|---|
| GET | /v1/health | Bridge稼働確認 |
| POST | /v1/pair | 一回限りコードによるペアリング |
| GET | /v1/workspaces | 選択可能なWorkspace一覧 |
| POST | /v1/assets | 原本バイト列とメタデータを登録 |
| GET | /v1/assets/{id} | 登録結果の確認 |

Native Messagingは、将来の代替案として残す。採用時はChrome Native Messaging Hostのインストール・登録・更新手順を別途設計する。

## 6. 初期UI案

Chrome Side Panelを第一候補とする。

1. 拡張アイコンを押す。
2. Side Panelを開き、現在のタブから素材候補を取得する。
3. 種類別に候補を表示する。
4. ユーザーが複数選択する。
5. 必要なら範囲選択モードへ切り替える。
6. 保存先Workspaceを選ぶ。
7. 保存を実行し、成功・重複・失敗を個別に表示する。

Workspace未選択時は保存を実行できない。候補の閲覧は可能としてよい。

## 7. 失敗時の動作

- 1件の取得失敗で他の候補の保存を中断しない。
- 失敗した素材は理由と再試行可否を表示する。
- 同じ素材が既に登録済みの場合は重複として表示する。
- Core/Studioが起動していない場合はBridge未接続と表示する。
- Workspaceが未登録・権限不足の場合は保存を拒否する。
- 保存処理が途中で失敗した場合に、成功と誤表示しない。
- 一時ファイルを利用する場合は正常終了・異常終了時の後始末をテストする。

## 8. テスト計画

### Chrome拡張ユニットテスト

- 表示画像と非表示画像の判定。
- picture / srcset / currentSrcの解決。
- 同一URL・同一ファイルの重複候補排除。
- video/audio/source/file linkの候補検出。
- 範囲矩形とDOM要素の交差判定。
- iframe、blob URL、data URL、壊れたURLの失敗処理。
- 悪意あるファイル名・MIME・URLの拒否。

### Studio/Core統合テスト

- 任意バイナリの原本保存。
- 保存前後のSHA-256一致。
- Core Blobからの原本読み戻し一致。
- custom metadataのDB永続化・再起動後読み戻し。
- Workspace明示選択と権限チェック。
- 重複登録、サイズ超過、DB失敗、Blob失敗の扱い。
- 既存PDF/TXT/Markdown/CSVインポートの回帰テスト。

### Bridgeセキュリティテスト

- 未ペアリング・無効token・失効tokenの拒否。
- Origin/Host不一致の拒否。
- 任意WebページOriginからの要求拒否。
- 未登録Workspace・権限不足の拒否。
- サイズ上限・同時実行上限・タイムアウト。
- Bridge停止・再起動・Studio終了時の接続処理。

### E2E

- ローカルテストページで自動検出。
- 範囲選択で複数素材を抽出。
- 画像・動画・音声・PDF・SVG等の実ファイル保存。
- Studioを再起動しても素材とメタデータが残る。
- Chrome拡張とStudioの両方のエラー表示を確認。
- Windowsの実インストール済みStudioとChromeで検証。

## 9. 実装フェーズ案

| Phase | 作業 | 完了条件 |
|---|---|---|
| 0 | 本設計のレビュー・未決事項確定 | 接続方式、対象範囲、サイズ上限を承認 |
| 1 | Core一般バイナリ登録・出典metadata | Core単体テスト、DB往復テスト成功 |
| 2 | Studio SourceMaterialService拡張 | 既存インポート回帰テスト成功 |
| 3 | Studio Web Clipper Bridge | 認証・Origin・Workspace・サイズ制限テスト成功 |
| 4 | Chrome拡張の自動検出・一覧 | 対応DOM fixtureテスト成功 |
| 5 | 範囲選択・複数保存 | 範囲選択E2E成功 |
| 6 | Windows統合・配布準備 | 実機Chromeとインストール済みStudioで往復保存成功 |

## 10. 未決事項（実装前に確認）

1. CSS背景画像を「表示画像」に含めるか。
2. 自動検出対象は画面内だけか、ページ内で読み込み済みの画面外要素も含むか。
3. 動画・音声・PDFは埋め込み要素だけか、ページ上のダウンロードリンクも含むか。
4. 初期ファイルサイズ上限。現行50 MiBを暫定継承するか、大容量動画・音声を見越して拡張するか。
5. Bridge方式。専用loopback HTTP Bridgeを採用するか、Native Messagingにするか。
6. Chrome拡張をStudioリポジトリのapps/chrome-extension workspaceとして管理するか、独立リポジトリに分けるか。

## 11. 実装時の変更候補ファイル

### SIGMA Core

- src/services/core-service.ts: 任意のcustom metadataを登録入力から受け取れるようにする。
- tests/: metadata永続化、任意バイナリ原本保存のテストを追加。
- 必要に応じて docs/DATA_CONTRACT.md を更新。

### SIGMA Studio

- apps/desktop/electron/source-material/source-material-service.ts: 一般バイナリ登録経路を追加。既存形式制限を既存インポートに残す。
- apps/desktop/electron/source-material/core-bridge.ts: Coreの追加契約を公開。
- apps/desktop/electron/web-clipper-bridge.ts（新規）: 専用ローカルHTTP Bridge。
- apps/desktop/electron/main.ts: Bridgeの起動・終了ライフサイクル。
- apps/desktop/electron/ipc/ と設定UI: ペアリング・失効・Workspace管理が必要な場合に追加。
- apps/chrome-extension/（新規候補）: Manifest V3、Content Script、Service Worker、Side Panel。

Coreの変更はCoreリポジトリで先にテストし、その後Studioのvendor/sigma-core pinを更新してStudio側CIで検証する。CoreソースをStudio側で独自コピーして修正しない。

## 12. 非目標

初期版では次を行わない:

- DRMやアクセス制御を回避した素材取得。
- ログイン・有料購読を回避する取得。
- ページ内の非表示データを網羅的にクロールすること。
- 取得した素材の著作権・ライセンスが自由利用可能かを自動保証すること。
- 動画・音声・画像のAI解析や自動タグ付けを必須にすること。
- StudioのSigmaDoc編集ストアをCoreへ移行すること。

---

この文書は調査結果に基づく設計ドラフトであり、実装完了・動作確認済みを意味しない。未決事項の承認後に実装へ進む。
