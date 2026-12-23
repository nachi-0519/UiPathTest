# Orchestratorリソース 設計書

- 文書種別：現行実装に基づく設計書
- 作成日：2026-12-21
- 対象プロジェクト：Orchestratorリソース
- 記載基準：ソースコードおよび提供された実行時調査報告を正とする
- 表記：**確認済み**はソースまたは提供資料で確認できた内容、**要確認**は外部設定または追加調査が必要な内容、**判断不可**は提供資料だけでは確定できない内容を示す

## 1. 処理概要

### 1.1 システム概要

Excelファイルに保存された口座情報を読み込み、UiPath OrchestratorのQueueへ登録するディスパッチャー処理と、Queueから取得した各口座情報をACME BankのWeb画面へ入力するパフォーマー処理を、1つのUiPathプロセスから順番に実行する。

処理は、`Main.xaml`をエントリーポイントとして、次の順で実行される。

1. Excelの口座情報をQueueへ一括登録する。
2. ACME Bankへログインし、ブラウザーのUI要素を取得する。
3. QueueItemを1件ずつ取得し、ACME Bankの口座登録画面へ入力する。

### 1.2 処理目的

Excelに登録された口座情報を、ACME BankのWebサイトに口座情報として登録することを目的とする。

### 1.3 処理対象

#### 入力データ

- ファイル：`Account Information.xlsx`
- シート：`Sheet1`
- ヘッダー：1行目をヘッダーとして読み込む
- ソースファイルで確認できる使用範囲：`A1:G10`
- データ行：提供されたファイルでは5行
- 列：
  - `First Name`
  - `Last Name`
  - `City, State, Zip`
  - `Phone`
  - `Email`
  - `Age`
  - `Number of Dependents`

#### Queueデータ

Queue `ACME Bank Test` に、Excelの各行をQueueItemとして登録する。QueueItemのSpecific Contentには、Excel列名に対応する口座情報が格納される構成である。

#### Web登録データ

ACME Bankの口座登録画面に、QueueItemから次の7項目を入力する。

- 名
- 姓
- 市区町村・州・郵便番号
- 電話番号
- メールアドレス
- 年齢
- 扶養家族数

### 1.4 起動条件・実行契機

- エントリーポイントは`Main.xaml`。
- `project.json`に登録されたエントリーポイントは`Main.xaml`のみ。
- ソースコードから、Orchestratorのスケジュール、キューイベント、時間トリガーなどは確認できない。
- 実際の実行契機は、OrchestratorのProcessおよびTrigger設定を確認する必要がある。**要確認**。

### 1.5 前提条件

- Windows対応のUiPathプロジェクトとして実行する。
- Visual Basic式を使用する。
- ChromeでACME BankのWebサイトに接続できること。
- `Account Information.xlsx`を実行時の作業ディレクトリから参照できること。
- Orchestratorの対象フォルダーからQueue `ACME Bank Test` と資格情報Asset `ACMEログイン情報` にアクセスできること。
- ACME Bankのログイン情報が資格情報Assetに登録されていること。パスワード値は本設計書には記載しない。
- ACME Bankのテストサイトにアカウント登録処理を実行できること。

## 2. プロジェクト構成

### 2.1 プロジェクト情報

| 項目 | 内容 | 状態 |
|---|---|---|
| プロジェクト名 | Orchestratorリソース | 確認済み |
| プロジェクト種別 | Process | 確認済み |
| 説明 | Working with Orchestrator resources as an automation developer (v2024.10) | 確認済み |
| プロジェクトID | `1658c04b-d051-4a2a-86d7-584effd7450c` | 確認済み |
| エントリーポイント | `Main.xaml` | 確認済み |
| ターゲットフレームワーク | Windows | 確認済み |
| 式言語 | Visual Basic | 確認済み |
| .NETバージョン | `net10.0` | 確認済み |
| プロジェクトバージョン | `1.0.1` | 確認済み |
| Studioバージョン | `27.0.207.0` | `project.json`で確認済み |
| 実行方式 | Workflow | 確認済み |
| attended設定 | `isAttended=false` | 確認済み |
| ユーザー操作要求 | `requiresUserInteraction=true` | 確認済み |
| 一時停止 | `isPausable=true` | 確認済み |
| 永続化 | `supportsPersistence=false` | 確認済み |

### 2.2 使用パッケージ

| パッケージ | バージョン | 主な用途 |
|---|---:|---|
| `Autossential.Activities` | 4.0.11 | プロジェクト依存パッケージ。対象ワークフロー内での個別利用箇所は要確認 |
| `UiPath.Excel.Activities` | 3.8.1 | Excel範囲の読み込み |
| `UiPath.System.Activities` | 26.10.2 | ワークフロー呼び出し、資格情報、Queue操作など |
| `UiPath.UIAutomation.Activities` | 26.10.10 | ChromeおよびACME Bank画面のUI操作 |

### 2.3 ワークフロー一覧

| No. | ワークフロー | 役割 | 呼び出し元 |
|---:|---|---|---|
| 1 | `Main.xaml` | 全体処理の制御 | Orchestratorのエントリーポイント |
| 2 | `ディスパッチャー.xaml` | Excel行をQueueItemとして一括登録 | `Main.xaml` |
| 3 | `LoginACME.xaml` | 資格情報を取得し、ACME Bankへログイン | `Main.xaml` |
| 4 | `パフォーマー.xaml` | QueueItemを取得し、口座情報をWeb画面に入力 | `Main.xaml` |

### 2.4 ワークフロー呼び出し関係

```mermaid
flowchart TD
    A([開始]) --> B[Main.xaml]
    B --> C[ディスパッチャー.xaml<br/>Excel行をQueueへ一括追加]
    C --> D[LoginACME.xaml<br/>資格情報取得・ACMEログイン]
    D --> E[パフォーマー.xaml<br/>Queue取得・口座登録]
    E --> F([終了])
```

`LoginACME.xaml`はブラウザーのUI要素を`out_UiElementACME`として`Main.xaml`へ返し、`Main.xaml`はそのUI要素を`パフォーマー.xaml`の`in_UiElement`へ渡す。

## 3. 処理フロー

### 3.1 全体処理フロー

```mermaid
flowchart TD
    A([開始]) --> B[Excel Sheet1をヘッダー付きで読み込み]
    B --> C[Queue ACME Bank Testへ全行を一括追加]
    C --> D[資格情報Assetからユーザー名・パスワードを取得]
    D --> E{Dashboardが表示済みか}
    E -- はい --> F[ブラウザーUI要素を返す]
    E -- いいえ --> G[ログイン画面へユーザー名・パスワードを入力]
    G --> H[Loginをクリック]
    H --> F
    F --> I[Bankをクリックし口座登録画面を開く]
    I --> J[QueueItemを取得]
    J --> K{QueueItemが存在するか}
    K -- いいえ --> L([パフォーマー終了])
    K -- はい --> M[QueueItemの7項目を画面へ入力]
    M --> N[Add Accountをクリック]
    N --> O[ブラウザー確認ダイアログでOKをクリック]
    O --> P[QueueItemをSuccessfulに更新]
    P --> Q{停止要求があるか}
    Q -- はい --> L
    Q -- いいえ --> J
```

### 3.2 ワークフロー別処理フロー

#### `Main.xaml`

1. `ディスパッチャー.xaml`を引数なしで呼び出す。
2. `LoginACME.xaml`を呼び出し、出力されたブラウザーUI要素を`UiElementACME`に格納する。
3. `パフォーマー.xaml`を呼び出し、`UiElementACME`を入力引数として渡す。
4. 子ワークフロー終了後、Main処理を終了する。

#### `ディスパッチャー.xaml`

1. `Account Information.xlsx`の`Sheet1`をヘッダー付きで読み込む。
2. 読み込んだDataTableの全行を、Queue `ACME Bank Test`へ一括追加する。
3. 一括追加のコミット方式は、各QueueItemを個別に処理する`ProcessAllIndependently`である。

#### `LoginACME.xaml`

1. Orchestratorの資格情報Asset `ACMEログイン情報`からユーザー名とパスワードを取得する。
2. ChromeのACME System 1ログイン画面に接続する。
3. `Dashboard`の存在状態を確認する。
4. Dashboardが存在する場合は、ログイン入力を行わずに次へ進む。
5. Dashboardが存在しない場合は、ログイン画面にユーザー名を入力する。
6. パスワードをSecureStringとして入力する。
7. `Login`ボタンをクリックする。
8. Application Cardの出力UI要素を`out_UiElementACME`として返す。

#### `パフォーマー.xaml`

1. `in_UiElement`で受け取ったChromeブラウザーの既存インスタンスに接続する。
2. Dashboard上の`Bank`をクリックする。
3. `Bank - Add Account`見出しの表示を確認する。
4. Queue `ACME Bank Test`からQueueItemを取得する。
5. QueueItemが取得できない場合は、処理を終了する。
6. QueueItemが取得できた場合は、各Specific Contentを口座登録画面の対応する入力欄へ入力する。
7. `Add Account`をクリックする。
8. 表示された確認ダイアログの`OK`をクリックする。
9. QueueItemのステータスを`Successful`に設定する。
10. `ShouldStop`で停止要求を確認する。
11. 停止要求がなければ、次のQueueItem取得へ戻る。

## 4. ワークフロー詳細設計

### 4.1 `Main.xaml`

#### 4.1.1 概要

全体処理のエントリーポイントであり、ディスパッチャー、ログイン、パフォーマーを順番に呼び出す。

#### 4.1.2 入力・出力

| 区分 | 名前 | 型 | 内容 |
|---|---|---|---|
| 入力 | なし | - | エントリーポイント引数なし |
| 変数 | `UiElementACME` | `UiElement` | `LoginACME.xaml`から受け取り、`パフォーマー.xaml`へ渡す |
| 出力 | なし | - | 子ワークフローの副作用が主な出力 |

#### 4.1.3 処理詳細

| No. | 処理名 | 処理内容 | 入力 | 出力 | 条件・備考 |
|---:|---|---|---|---|---|
| 1 | ディスパッチャー呼び出し | ExcelデータをQueueへ登録する子ワークフローを呼び出す | なし | Queue登録結果 | 引数なし |
| 2 | ログイン処理呼び出し | ACME Bankへログインする子ワークフローを呼び出す | 資格情報Asset | `UiElement` | 出力を`UiElementACME`へ格納 |
| 3 | パフォーマー呼び出し | QueueItemをWeb画面へ登録する子ワークフローを呼び出す | `UiElementACME` | Queueステータス更新、Web登録 | `in_UiElement`へ受け渡し |

#### 4.1.4 条件分岐

明示的な条件分岐はない。子ワークフローの例外発生時は、Main内にCatch処理がないため、Mainの実行失敗として扱われる構成である。

#### 4.1.5 繰り返し処理

Main自身には繰り返し処理はない。QueueItemの繰り返しは`パフォーマー.xaml`が担当する。

#### 4.1.6 呼び出し先

`ディスパッチャー.xaml`、`LoginACME.xaml`、`パフォーマー.xaml`。

### 4.2 `ディスパッチャー.xaml`

#### 4.2.1 概要

Excelの口座情報をDataTableに読み込み、Queueへ一括登録する。

#### 4.2.2 入力・出力

| 区分 | 名前 | 型 | 内容 |
|---|---|---|---|
| 入力 | なし | - | ファイルパスはワークフロー内で相対指定 |
| 変数 | `dtInputData` | `DataTable` | Excelから読み込んだ口座情報 |
| 出力 | QueueItem | Orchestrator Queue | DataTableの各行をQueueItemとして登録 |

#### 4.2.3 処理詳細

| No. | 処理名 | 処理内容 | 入力 | 出力 | 条件・備考 |
|---:|---|---|---|---|---|
| 1 | Excel読み込み | `Account Information.xlsx`の`Sheet1`をヘッダー付きで読み込む | Excelファイル | `dtInputData` | Rangeは未指定。提供ファイルの使用範囲はA1:G10 |
| 2 | Queue一括登録 | `dtInputData`の全行をQueueへ一括追加する | DataTable | QueueItem群 | Queue名は`ACME Bank Test`、コミット方式はProcessAllIndependently |

#### 4.2.4 条件分岐

明示的な条件分岐はない。入力範囲が空の場合の専用分岐や、列不足を検知する処理は確認できない。

#### 4.2.5 繰り返し処理

XAML上に行単位のFor Eachはない。一括追加アクティビティがDataTableを処理する。

#### 4.2.6 呼び出し先

呼び出し先の子ワークフローはない。

### 4.3 `LoginACME.xaml`

#### 4.3.1 概要

Orchestratorの資格情報Assetから認証情報を取得し、Chrome上のACME System 1へログインする。ログイン画面がすでにDashboard状態の場合は入力操作を省略する。

#### 4.3.2 入力・出力

| 区分 | 名前 | 型 | 内容 |
|---|---|---|---|
| 入力 | なし | - | なし |
| 出力 | `out_UiElementACME` | `UiElement` | 接続中のACMEブラウザーUI要素 |
| 内部変数 | `strUserName` | `String` | 資格情報Assetから取得したユーザー名 |
| 内部変数 | `secPassword` | `SecureString` | 資格情報Assetから取得したパスワード |

#### 4.3.3 処理詳細

| No. | 処理名 | 処理内容 | 入力 | 出力 | 条件・備考 |
|---:|---|---|---|---|---|
| 1 | 資格情報取得 | Asset `ACMEログイン情報`からユーザー名とパスワードを取得する | 資格情報Asset | `strUserName`, `secPassword` | パスワード値はログ・設計書に出力しない |
| 2 | Chrome接続 | ACMEログインページを対象とするApplication Cardを開始する | URL、Chrome | `out_UiElementACME` | 対象URLはACMEテストサイトのログインページ |
| 3 | Dashboard状態確認 | Dashboard要素の存在を確認する | Chrome画面 | 存在判定 | Dashboardがあればログイン操作を省略 |
| 4 | ユーザー名入力 | ログイン画面のメール入力欄へユーザー名を入力する | `strUserName` | 画面入力 | 入力前に対象欄をクリック。既存値を置換 |
| 5 | パスワード入力 | パスワード入力欄へSecureStringを入力する | `secPassword` | 画面入力 | 秘密値は設計書に記載しない |
| 6 | ログイン実行 | Loginボタンをクリックする | ログイン画面 | Dashboard遷移 | ログイン後のDashboard再確認は専用アクティビティとしては確認できない |

#### 4.3.4 条件分岐

| No. | 判定箇所 | 判定条件 | True時の処理 | False時の処理 |
|---:|---|---|---|---|
| 1 | Dashboard状態確認 | Dashboardが存在する | ログイン入力を省略し、ブラウザーUI要素を返す | ユーザー名・パスワードを入力してLoginをクリックする |

#### 4.3.5 繰り返し処理

繰り返し処理はない。

#### 4.3.6 呼び出し先

子ワークフローの呼び出しはない。

### 4.4 `パフォーマー.xaml`

#### 4.4.1 概要

ACME Bankの口座登録画面を開き、Queueから取得した口座情報を画面へ入力して登録する。各QueueItemの登録後にQueueステータスをSuccessfulへ更新し、停止要求がなければ次のQueueItemを処理する。

#### 4.4.2 入力・出力

| 区分 | 名前 | 型 | 内容 |
|---|---|---|---|
| 入力 | `in_UiElement` | `UiElement` | `LoginACME.xaml`から受け取るブラウザーUI要素 |
| 変数 | `queueItem` | `QueueItem` | Queueから取得した処理対象 |
| 出力 | なし | - | Web登録およびQueueステータス更新 |

#### 4.4.3 処理詳細

| No. | 処理名 | 処理内容 | 入力 | 出力 | 条件・備考 |
|---:|---|---|---|---|---|
| 1 | Bank画面遷移 | DashboardのBankをクリックする | `in_UiElement` | Add Account画面 | `Bank - Add Account`見出しの表示を確認 |
| 2 | QueueItem取得 | Queue `ACME Bank Test`からQueueItemを取得する | Queue | `queueItem` | FilterStrategyはStartsWith |
| 3 | Queue終了判定 | QueueItemが取得できたかを判定する | `queueItem` | 分岐結果 | `Nothing`の場合は処理終了 |
| 4 | 名・姓入力 | First NameとLast Nameへ値を入力する | QueueItem Specific Content | Web画面 | 値を文字列化して入力 |
| 5 | 住所入力 | City, State, Zipへ値を入力する | QueueItem Specific Content | Web画面 | 値を文字列化して入力 |
| 6 | 連絡先入力 | PhoneとEmailへ値を入力する | QueueItem Specific Content | Web画面 | 値を文字列化して入力 |
| 7 | 年齢・扶養家族数入力 | AgeとNumber of Dependentsへ値を入力する | QueueItem Specific Content | Web画面 | 値を文字列化して入力 |
| 8 | 口座登録 | Add Accountをクリックする | Web画面 | 確認ダイアログ | 登録ボタン押下後に確認ダイアログを操作 |
| 9 | 登録確認 | 確認ダイアログのOKをクリックする | 確認ダイアログ | ダイアログ終了 | HardwareEventsでクリック |
| 10 | Queue成功更新 | QueueItemをSuccessfulに設定する | `queueItem` | Queueステータス | ErrorTypeはBusinessとして設定されている |
| 11 | 停止確認 | 停止要求を確認する | Robot状態 | 継続または終了 | 停止要求がなければQueueItem取得へ戻る |

#### 4.4.4 条件分岐

| No. | 判定箇所 | 判定条件 | True時の処理 | False時の処理 |
|---:|---|---|---|---|
| 1 | Queue終了判定 | `queueItem IsNot Nothing` | 口座情報を画面へ入力して登録する | パフォーマー処理を終了する |
| 2 | 停止確認 | 停止要求がある | パフォーマー処理を終了する | 次のQueueItemを取得する |

#### 4.4.5 繰り返し処理

QueueItem取得から登録、Successful更新、停止確認までを1サイクルとする。QueueItemが`Nothing`になるか、停止要求が検知されるまで繰り返す。

#### 4.4.6 呼び出し先

子ワークフローの呼び出しはない。

## 5. 変数・引数一覧

| ワークフロー | 名前 | 型 | 種別 | スコープ | 初期値 | 用途・受け渡し |
|---|---|---|---|---|---|---|
| `Main.xaml` | `UiElementACME` | `UiElement` | Variable | Main Sequence | なし | LoginACMEの出力を受け、パフォーマーの入力へ渡す |
| `LoginACME.xaml` | `out_UiElementACME` | `UiElement` | Out | Workflow | なし | ACMEブラウザーUI要素をMainへ返す |
| `LoginACME.xaml` | `strUserName` | `String` | Variable | LoginACME Sequence | なし | 資格情報Assetから取得したユーザー名 |
| `LoginACME.xaml` | `secPassword` | `SecureString` | Variable | LoginACME Sequence | なし | 資格情報Assetから取得したパスワード |
| `ディスパッチャー.xaml` | `dtInputData` | `DataTable` | Variable | Dispatcher Sequence | `New DataTable` | Excel読込結果 |
| `パフォーマー.xaml` | `in_UiElement` | `UiElement` | In | Workflow | なし | MainからブラウザーUI要素を受け取る |
| `パフォーマー.xaml` | `queueItem` | `QueueItem` | Variable | Performer Flowchart | なし | Queueから取得する処理対象 |

## 6. 入出力定義

### 6.1 Excel入力定義

| 項目 | 内容 |
|---|---|
| ファイル | `Account Information.xlsx` |
| パス指定 | `LocalResource.FromPath("Account Information.xlsx")`による相対指定 |
| シート | `Sheet1` |
| ヘッダー | あり |
| 読込範囲 | XAML上は未指定。提供ファイルの使用範囲はA1:G10 |
| 読込結果 | DataTable `dtInputData` |
| 保存処理 | 本プロセスによるExcelへの書き戻しはない |

### 6.2 QueueItem定義

| Specific Contentキー | 用途 |
|---|---|
| `First Name` | 口座登録画面の名 |
| `Last Name` | 口座登録画面の姓 |
| `City, State, Zip` | 市区町村・州・郵便番号 |
| `Phone` | 電話番号 |
| `Email` | メールアドレス |
| `Age` | 年齢 |
| `Number of Dependents` | 扶養家族数 |

### 6.3 Web画面入力定義

| 入力項目 | 対応するQueueItemキー | ソース上の対象条件 |
|---|---|---|
| First Name | `First Name` | `<webctrl id='firstname' tag='INPUT' />` |
| Last Name | `Last Name` | `<webctrl id='lastname' tag='INPUT' />` |
| City, State, Zip | `City, State, Zip` | `<webctrl id='city-state-zip' tag='INPUT' />` |
| Phone | `Phone` | `<webctrl id='phone' tag='INPUT' />` |
| Email | `Email` | `<webctrl id='email' tag='INPUT' />` |
| Age | `Age` | `<webctrl id='age' tag='INPUT' />` |
| Number of Dependents | `Number of Dependents` | `<webctrl id='dependents' tag='INPUT' />` |

## 7. 外部システム連携

### 7.1 Orchestrator

| 連携対象 | 内容 | 状態 |
|---|---|---|
| Queue | `ACME Bank Test`を使用し、Dispatcherが追加、Performerが取得・成功更新する | ソースで確認済み |
| Credential Asset | `ACMEログイン情報`からユーザー名とパスワードを取得する | ソースで確認済み |
| Folder | 個人ワークスペースを参照する設定。個人情報保護のため名称は本書でマスキング | ソースで確認済み |
| Trigger | XAMLおよび提供資料からは確認できない | 要確認 |
| Queue設定 | 最大リトライ回数、保持期間、Unique Reference等はソース外 | 要確認 |

### 7.2 ACME Bank Webサイト

- ログインURL：`https://acme-test.uipath.com/login`
- 口座登録URL：`https://acme-test.uipath.com/bank/account`
- ブラウザー：Chrome
- ログイン画面：`ACME System 1 - Log In`
- ログイン後画面：`Dashboard`
- 口座登録画面：`ACME System 1 - Add Account`
- 入力操作：名、姓、住所、電話、メール、年齢、扶養家族数を入力し、Add Accountをクリック
- 確認操作：ブラウザー確認ダイアログのOKをクリック

### 7.3 UI Automation設定

- UI要素探索：Selector
- 基本WaitForReady：Interactive
- Release設定のUIタイムアウト：30秒
- Release設定の操作前遅延：0.2秒
- Release設定の操作後遅延：0.3秒
- Verify ExecutionのReleaseタイムアウト：10秒
- Verify ExecutionのReleaseリトライ：True
- LoginACMEのログインApplication Card：AttachModeはSingleWindow、CloseModeはNever
- PerformerのApplication Card：既存インスタンスへAttach、OpenModeはNever
- UI要素が見つからない場合：明示的なCatch、代替経路、再試行処理はワークフロー上確認できない

## 8. 例外処理・ログ

### 8.1 例外処理一覧

| No. | 発生箇所 | 例外・検知条件 | 発生時の処理 | 最終的な動作 |
|---:|---|---|---|---|
| 1 | Excel読み込み | ファイル不存在、読込失敗、形式不正など | 専用Catchなし | Mainへ伝播し、処理失敗になると判断される |
| 2 | Queue一括追加 | Queueアクセスまたは登録失敗 | 専用Catchなし | Mainへ伝播し、後続処理は実行されない |
| 3 | 資格情報取得 | Assetアクセス失敗 | 専用Catchなし | LoginACMEからMainへ伝播する |
| 4 | ログインUI操作 | 対象画面・入力欄の探索失敗など | 専用Catchなし | ジョブ失敗へ伝播する |
| 5 | QueueItem処理 | 入力・登録・確認ダイアログ操作の失敗 | 専用Catchなし | Queue成功更新に到達せず、例外が上位へ伝播する |
| 6 | Queue終了判定 | QueueItemが取得できない | `Nothing`を正常な終了条件として扱う | パフォーマー処理を終了する |

### 8.2 リトライ

- XAML内に`Retry Scope`、Catchによる再実行、リトライ回数指定は確認できない。
- `project.json`のプロジェクト設定としてRetry Scopeの既定回数は3、間隔は5,000msだが、対象ワークフロー内でRetry Scopeを使用していないため、本処理の実装リトライとは扱わない。
- プロジェクト注釈にはシステム例外時の2回再試行に関する記載があるが、現行XAML上に対応する実装は確認できない。実際のQueueの自動リトライ設定はOrchestrator側で要確認。

### 8.3 Queueステータス

- Performerは口座登録操作後にQueueItemを`Successful`へ設定する。
- `SetTransactionStatus`の`ErrorType`は`Business`として設定されている。
- 業務例外・システム例外を分岐してFailureへ更新する処理は確認できない。
- 成功更新前に例外が発生した場合の最終Queueステータスは、OrchestratorのQueue設定および実行時挙動の確認が必要である。

### 8.4 ログ・証跡

- `project.json`の`excludedLoggedData`には`Private:*`および`*password*`が設定されている。
- 認証情報の実値は本設計書に記載しない。
- ソース上に業務用の`Log Message`や通知メールは確認できない。
- UI AutomationのRelease設定ではスクリーンショット取得が有効で、UIトレースの保持期間は7日設定である。ただし、実際のOrchestratorログ保存期間は環境設定として要確認。

### 8.5 実行時調査報告との照合

提供されたジョブ調査報告では、ジョブが`LoginACME.xaml`のメールアドレス入力処理で`NodeNotFoundException`となり、Faultedになったことが確認されている。

確認できた直接原因は、ログイン画面のメールアドレス入力要素を実行時に解決できなかったことである。UI変更、属性変更、オーバーレイ、読み込み遅延、別タブ接続などの根本原因は、提供資料だけでは確定できない。

## 9. 前提条件・制約事項

1. `Account Information.xlsx`の列名がQueueItemのSpecific Contentキーと一致すること。
2. Queue `ACME Bank Test`が対象Folderに存在し、DispatcherがQueueItemを追加できること。
3. Credential Asset `ACMEログイン情報`に有効なACME Bank認証情報が設定されていること。
4. ChromeとUiPath UI Automation環境が実行ホストに正しく構成されていること。
5. ACME Bank Webサイトの画面構造および対象要素属性が、ソース作成時から変更されていないこと。
6. `NApplicationCard`が想定したACMEページまたはブラウザーインスタンスへ接続できること。
7. 入力値の必須チェック、形式チェック、重複口座の扱いはワークフロー上実装されていないため、ACME Bank側の検証に依存する。
8. ブラウザーを明示的に閉じる処理はない。LoginACMEのCloseModeはNeverであり、実行後のブラウザー状態は環境およびApplication Cardの動作に依存する。
9. ソース上の実装は、Dispatcher、ログイン、Performerを同一プロセス内で順番に実行する構成である。DispatcherとPerformerを別Processとして運用する設定は、提供ソースからは確認できない。
10. `project.json`上の`net10.0`が実行先Robotでサポートされることは、対象Robotのバージョン確認が必要である。

## 10. 未確認事項・要確認事項

| No. | 項目 | 状態 | 内容 | 確認先・確認事項 |
|---:|---|---|---|---|
| 1 | 実行スケジュール | 判断不可 | XAMLおよびプロジェクト定義からは確認できない | OrchestratorのTrigger設定 |
| 2 | 実行プロセス構成 | 要確認 | DispatcherとPerformerを同一Processで実行する現行構成以外のProcess定義は未確認 | OrchestratorのProcess、Package、Job設定 |
| 3 | Queue最大リトライ回数 | 要確認 | XAML内にリトライ実装なし。Queue側設定は未取得 | Queue `ACME Bank Test`の設定 |
| 4 | Queue保持期間・Unique Reference | 要確認 | ソースおよびbindingsから確認できない | Orchestrator Queue設定 |
| 5 | Queue失敗時ステータス | 要確認 | 成功更新前の例外時に明示的なFailure設定がない | 実行履歴、QueueItem履歴、Orchestrator仕様 |
| 6 | 入力値の必須・形式チェック | 判断不可 | ロボット側のチェックは確認できない | ACME Bankの入力仕様および業務担当者 |
| 7 | 重複口座の扱い | 判断不可 | 重複登録を判定する処理は確認できない | ACME Bank仕様、業務ルール |
| 8 | ログイン後画面の再確認 | 要確認 | Dashboard判定はログイン前に実施され、Loginクリック後の専用再確認はない | 実行時画面およびACMEサイト仕様 |
| 9 | メール入力欄のUI変更 | 要確認 | 調査報告では`id='email'`を解決できない事象を確認。根本原因は未確定 | 失敗時スクリーンショット、UIツリー、実URL、タブタイトル |
| 10 | Chrome・拡張機能互換性 | 要確認 | 実行ホストのChromeおよびUiPath拡張機能バージョンは未取得 | Robot実行ホスト、Chrome、UiPath UI Automation |
| 11 | 実行ユーザー・マシン | 要確認 | ソースにはFolder情報があるが、実行マシンおよびRobotアカウントの詳細は未確認 | Orchestrator Process、Job、Machine設定 |
| 12 | StudioおよびRobotの.NET対応 | 要確認 | `project.json`は`net10.0`を指定 | 実行Robotの対応ランタイム |

## 11. 解析対象と解析範囲

### 11.1 解析対象ファイル

- `project.json`
- `project.uiproj`
- `entry-points.json`
- `bindings_v2.json`
- `Main.xaml`
- `ディスパッチャー.xaml`
- `LoginACME.xaml`
- `パフォーマー.xaml`
- `Account Information.xlsx`
- `.settings/Release/`配下のアクティビティ設定
- `.objects/`配下のObject Repositoryメタデータ
- `UiPathサポート向け_ジョブ839dae7f調査報告.md`

### 11.2 解析できなかった範囲

- Orchestrator上の現在のProcess、Trigger、Queue、Assetの実設定値および実行履歴の直接取得
- Queueの最大リトライ回数、保持期間、Unique Reference設定
- 実行Robot、Machine、アカウントの詳細
- ACME Bank側の入力仕様、重複登録ルール、ログイン画面の最新UI
- 失敗時点の実ブラウザーURL、タブ、UIツリー、オーバーレイの有無
- `Autossential.Activities`の対象ワークフロー内での具体的な使用箇所

### 11.3 既存設計書との差異

プロジェクト内に比較対象となる既存設計書は確認できなかった。そのため、既存設計書との差分はなし。

## 12. 最終チェック結果

- [x] エントリーポイントから呼び出し先まで追跡した
- [x] ワークフローの呼び出し関係を整理した
- [x] 処理順序をソースコードと照合した
- [x] 主要な分岐・繰り返しを記載した
- [x] 変数・引数の型と用途を整理した
- [x] 入出力ファイル、Queue、Asset、Web画面を記載した
- [x] UI操作と主要なセレクター条件を記載した
- [x] Queue・Asset等の外部依存を実設定とソース参照に分けて記載した
- [x] 例外処理、リトライ、終了条件を記載した
- [x] ログ、スクリーンショット、実行時調査報告を記載した
- [x] 不明点を要確認事項として分離し、推測で補完していない
- [x] パスワードなどの機密情報を記載していない
- [x] 既存設計書との差異を確認した
- [x] Mermaid図と本文の処理順序を照合した
- [x] Markdownの見出し・表・コード記法を確認した
