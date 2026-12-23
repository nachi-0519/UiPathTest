# UiPathサポート向け調査報告

## 1. 概要

| 項目 | 内容 |
|---|---|
| 対象ジョブキー | `839dae7f-dac6-4246-b800-29eec0417672` |
| Orchestratorフォルダー | `moonstone1996n@gmail.com's workspace` |
| フォルダーキー | `962462ec-1575-4eb9-868c-3c8e8e401dd7` |
| プロセス | `Orchestratorリソース` |
| 失敗ワークフロー | `LoginACME.xaml` |
| ジョブ状態 | `Faulted` |
| 開始時刻 | `2026-12-21T08:36:52.407Z`（日本時間 17:36:52.407） |
| 終了時刻 | `2026-12-21T08:37:34.877Z`（日本時間 17:37:34.877） |
| 失敗時刻 | `2026-12-21T08:37:30.314Z`～`08:37:30.329Z`（日本時間 17:37:30.314～17:37:30.329） |
| 対象環境 | Organization `4747cf93-557a-4870-9411-1088f47d1de1` / Tenant `e941b5a5-5ab5-4272-8cfe-0ea16c28452b` |

## 2. エラーが発生した箇所

`Main.xaml` から呼び出された `LoginACME.xaml` 内の、ACMEログイン画面のメールアドレス入力処理です。

- アクティビティ表示名: `文字を入力 'INPUT email'`
- アクティビティ種別: `NTypeInto`
- 呼び出し階層: `Main.xaml` → `InvokeWorkflowFile` → `LoginACME.xaml` → `NApplicationCard` → `NCheckState` → `NTypeInto`
- 対象要素: ACMEログイン画面のメールアドレス入力欄
- 失敗した探索条件:

```xml
<html app='chrome.exe' title='ACME System 1 - Log In' />
<webctrl id='email' tag='INPUT' />
```

## 3. エラーの直接的な原因（ログで確認済み）

`NTypeInto` が、指定されたメールアドレス入力要素を実行時のUIツリーから解決できず、`UiPath.UIAutomationNext.Exceptions.NodeNotFoundException` を発生させました。その結果、ジョブは `Faulted` になりました。

これは「入力値が誤っていた」「資格情報の取得に失敗した」「キュー追加に失敗した」というエラーではありません。対象要素の検索段階で失敗しています。

## 4. 根本原因

**根本原因は、取得できたログだけでは一つに確定できません。**

確定しているのは対象要素が見つからなかった事実までであり、失敗時の実際のブラウザーURL、タブ、DOM/UIツリー、画面状態、オーバーレイの有無がログに記録されていません。したがって、次の候補を区別できません。

1. **対象アプリケーションのUIが変更された（再設計、更新、動的コンテンツ）**
   - 確認に必要な証拠: 失敗時または同じ環境で取得したUIツリーに、`id='email'` を持つ入力要素が存在しないこと。
2. **要素属性が実行ごとに変化した**
   - 確認に必要な証拠: ログイン画面は正しいが、メール入力欄の属性値が `id='email'` から別の値に変わっていること。
3. **要素がオーバーレイ、ポップアップ、ダイアログの背後に隠れていた**
   - 確認に必要な証拠: 失敗時のスクリーンショットまたはUIツリーに、対象を遮る画面要素があること。
4. **要素の読み込みが完了する前に処理が実行された**
   - 確認に必要な証拠: ページがレンダリング中だったこと、またはページ完全表示後の再実行では同じセレクターが解決すること。
5. **想定外のブラウザーウィンドウまたはタブに接続した**
   - 確認に必要な証拠: 失敗時のウィンドウ、タブ、URLが `ACME System 1 - Log In` / `acme-test.uipath.com/login` と異なること。
6. **`NApplicationCard` がセレクターの想定と異なるページまたはウィンドウに接続した**
   - 確認に必要な証拠: 失敗時の接続先ページが、内側のセレクターが想定するログインページと異なること。

## 5. 原因を裏付けるログや証拠

### 5.1 ジョブ詳細

出典: `.local/investigations/raw/triage-job-get.json`

- `State`: `Faulted`
- `StartTime`: `2026-12-21T08:36:52.407Z`
- `EndTime`: `2026-12-21T08:37:34.877Z`
- `Info`: UI要素が見つからない旨のエラー
- 例外: `UiPath.UIAutomationNext.Exceptions.NodeNotFoundException`
- スタック上の失敗アクティビティ: `NTypeInto "文字を入力 'INPUT email'"`
- 対象ウィンドウセレクター: `<html app='chrome.exe' title='ACME System 1 - Log In' />`
- 対象要素セレクター: `<webctrl id='email' tag='INPUT' />`

### 5.2 ジョブログ

出典: `.local/investigations/raw/triage-job-logs.json`

- `2026-12-21T08:37:30.314Z` のErrorログで、`文字を入力 'INPUT email'` がUI要素を見つけられなかったことを確認。
- `2026-12-21T08:37:30.318Z` のErrorログで、`LoginACME.xaml` 呼び出し境界まで同じ例外が伝播したことを確認。
- 例外クラスは両ログとも `UiPath.UIAutomationNext.Exceptions.NodeNotFoundException`。

### 5.3 ジョブトレース

出典: `.local/investigations/raw/triage-job-traces.json`

- ルートスパンの `JobKey` は対象ジョブキーと一致。
- `FolderKey` は対象フォルダーキーと一致。
- ルートスパンの例外属性は、同じ `NodeNotFoundException` とメール入力要素の探索条件を含む。
- UI処理の前に、`キュー アイテムを一括追加` と `資格情報を取得` が完了している。
  - したがって、今回確認できた失敗地点はキュー追加や資格情報取得ではなく、UI要素探索処理。

### 5.4 ワークフロー定義

出典: `LoginACME.xaml`、`project.json`

- プロジェクトのターゲットフレームワーク: `Windows`
- 式言語: `VisualBasic`
- `UiPath.UIAutomation.Activities`: `[26.10.10]`
- `NApplicationCard` の `AttachMode`: `SingleWindow`
- `NApplicationCard` の対象セレクター: `<html app='chrome.exe' title='ACME System 1 - Log In' />`
- 対象URL: `https://acme-test.uipath.com/login`
- メール入力欄の厳密セレクター: `<webctrl id='email' tag='INPUT' />`
- ファジーセレクター: `<webctrl tag='INPUT' type='email' />`
- `SearchSteps`: `Selector`
- `WaitForReady`: `Interactive`

定義上はログインページ専用のタイトルとログインURLが設定されており、ソースだけから「必ず別ページに接続した」「必ずUI変更が原因」とは断定できません。

## 6. 推奨する修正方法

### 6.1 まず実施する診断（根本原因確定のため）

同じRobot実行環境・同じブラウザー条件で、失敗時に次の情報を同時に採取してください。

- ブラウザーの実際のURL、タブタイトル、対象ウィンドウ。
- ACMEログイン画面のスクリーンショット。
- メールアドレス入力欄のUIツリーまたはUI要素情報。
- `id='email'`、`tag='INPUT'`、`type='email'` の実際の値。
- ログイン画面上にポップアップ、同意画面、認証リダイレクト、エラーバナーが表示されていないか。
- ページ表示完了前に `NTypeInto` が実行されていないか。

この情報がない状態で、セレクターやスコープを変更することは推奨しません。変更すると、実際の原因を隠してしまう可能性があります。

### 6.2 診断結果に応じた修正

| 確認結果 | 推奨修正 | 適用担当 |
|---|---|---|
| UI変更または属性変更が確認された | UIAの指示機能でメール入力欄を再指定し、安定した属性を使用する | RPA開発者 |
| 別タブ・別ページへの接続が確認された | `NApplicationCard` の対象を意図したページに限定する、または毎回ログインURLへ遷移させる | RPA開発者 |
| 読み込み遅延が確認された | ページの準備完了を確認してからメール入力を実行する構成にする | RPA開発者 |
| オーバーレイやポップアップが確認された | その画面状態を処理した後にメール入力を実行する | RPA開発者／プロセス所有者 |
| セレクターは正しいがブラウザー接続状態が不安定 | 実行ホストのChrome、UiPathブラウザー拡張機能、UI Automation実行環境を確認する | Robot／端末管理者 |

上表の修正は、対応する証拠が取得できた場合に限って適用してください。現時点では、特定の修正を根本原因への確定修正として扱えません。

## 7. 再発防止策

1. UI変更時の回帰確認に、ログイン画面のメール欄・パスワード欄・ログインボタンのUIAターゲット確認を含める。
2. 失敗時に対象URL、タブタイトル、スクリーンショット、UI要素探索情報を収集できる診断運用を用意する。
3. セレクター変更前に、対象ページが正しいことを確認する。セレクターだけを緩めて、別ページへの誤接続を隠さない。
4. ログインページが表示される前に入力処理へ進まないよう、ページの状態確認と入力対象の確認を設計に含める。ただし、具体的な待機・状態確認の追加は、今回の失敗時のページ状態を確認した後に行う。
5. 実行環境のChrome、UiPath UI Automationパッケージ、ブラウザー拡張機能の変更を、UI回帰テストと合わせて管理する。
6. `NodeNotFoundException` 発生時に、実行時の対象ページとUIツリーを取得できるよう、Robot実行ログと診断情報の保持期間を確保する。

## 8. 推測とログから確認できたこと

### ログから確認できたこと

- 対象ジョブは指定されたフォルダー内で `Faulted` になった。
- 失敗したアクティビティは `LoginACME.xaml` のメールアドレス入力処理。
- 直接の例外は `NodeNotFoundException`。
- `<webctrl id='email' tag='INPUT' />` が実行時に解決されなかった。
- キューアイテム一括追加と資格情報取得は、UI失敗より前にトレース上で完了している。
- 取得したジョブ・ログ・トレースは、対象ジョブキーおよび対象フォルダーキーと相関している。

### 推測にとどまること

- ACMEサイトのUIが変更されたかどうか。
- `id='email'` が実行時に別の属性へ変わったかどうか。
- 実行時に別のタブまたはページへ接続したかどうか。
- ポップアップまたはオーバーレイが表示されていたかどうか。
- ページの読み込み遅延が直接の誘因だったかどうか。

## 9. サポートへの依頼事項

以下の情報を使用して、UiPathサポートにUI Automationの実行時ターゲット診断について確認してください。

- `NodeNotFoundException` 発生時に closest matches または対象UIツリーを取得する方法。
- `NApplicationCard` の `AttachMode="SingleWindow"` と、明示されていない `OpenMode` の実行時挙動。
- `UiPath.UIAutomation.Activities [26.10.10]`、Studio `27.0.207/27.0.208` preview環境で、Chrome対象のUI要素探索に既知の問題がないか。
- `TargetApp.Url=https://acme-test.uipath.com/login`、`ScopeSelector=<html app='chrome.exe' title='ACME System 1 - Log In' />`、内側のメール入力セレクター `<webctrl id='email' tag='INPUT' />` の組み合わせに関する推奨設定。
- 同じ実行環境でのブラウザー拡張機能、Chromeバージョン、UI Automationパッケージの互換性確認。

## 10. 添付・参照ファイル

- `.local/investigations/raw/triage-job-get.json`
- `.local/investigations/raw/triage-job-logs.json`
- `.local/investigations/raw/triage-job-history.json`
- `.local/investigations/raw/triage-job-traces.json`
- `.local/investigations/notes.md`
- `LoginACME.xaml`
- `project.json`

## 結論

**直接原因は、メールアドレス入力欄を対象とする `NTypeInto` がUI要素を解決できず、`NodeNotFoundException` で失敗したことです。**

**根本原因は、現行のOrchestratorログ・ジョブトレース・ワークフロー定義だけでは確定できません。** 失敗時のブラウザー画面またはUIツリーを追加取得し、UI変更、動的属性、読み込みタイミング、オーバーレイ、誤ったタブ／ページ接続のいずれかを切り分ける必要があります。
