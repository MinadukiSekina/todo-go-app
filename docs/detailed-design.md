# Todoアプリケーション 詳細設計書

## 1. はじめに

### 1.1 本書の目的
本書は、[基本設計書](./basic-design.md)の内容をどのように実装するかを定める。画面・URL・メッセージ・データの仕様は基本設計書に従い、本書では繰り返さない。

### 1.2 参照文書

| 文書 | 内容 |
|---|---|
| [要件定義書](./requirements.md) | 機能要件・画面要件・データ要件・受け入れ基準 |
| [基本設計書](./basic-design.md) | 画面・URL・メッセージ・データ・機能の設計 |

### 1.3 改修対象

本書は、本システムのあるべき姿を設計として定める。現行の実装のうち本書の設計にそぐわない点は、本書に合わせて改修する。現時点でそぐわない点は次のとおり。

| No. | 項目 | 本書の設計 | 現行の実装 | 関連する章 |
|---|---|---|---|---|
| R-01 | タイトルのチェック | ドメインの `NewTodo`・`Change` で、空・空白だけのタイトルを受け付けない。前後の空白を除いて保存する | サーバー側でチェックしていない（ブラウザの入力チェックのみ） | 3.1 |
| R-02 | 状態のチェック | フォームの値の変換はハンドラー、範囲のチェックはドメインの `Change` で行う | ハンドラーの `StrToStatus` だけでチェックしている | 3.1、3.4 |
| R-03 | ユースケースの引数 | `Add(title)`、`Edit(id, title, status)` のように値を受け取る | ハンドラーが組み立てた `*models.Todo` を受け取る | 3.3 |
| R-04 | 存在しないことを表すエラー | リポジトリが `ErrNotFound` を返し、ハンドラーは `errors.Is` で見分ける | GORMのエラーをそのまま返し、ハンドラーはエラーの種類を見分けていない | 3.2、4 |
| R-05 | 更新の方法 | `Updates` と `Select` で1文で更新し、更新件数が0なら `ErrNotFound` にする | ハンドラーで `SearchByID` した後、リポジトリでも `FindById` で確認してから `Save` で保存している | 6 |
| R-06 | 削除の方法と戻り先 | 更新件数が0なら `ErrNotFound` にし、一覧へ戻す | `FindById` で確認してから削除し、どのエラーでも詳細へ戻している | 4.2、6 |
| R-07 | 一覧の並び順 | データベースで状態・IDの順に並べる | ハンドラーで `sort.Slice` により状態の順に並べている（同じ状態の中の順は保証されない） | 6 |
| R-08 | リダイレクトのステータスコード | 登録・更新・削除のあとは成功・失敗とも303 | 成功は302、失敗は303 | 4.3 |
| R-09 | 通知メッセージ | Cookie `flash` にメッセージの番号を入れ、読み込んだらすぐ削除する。`Domain` は指定しない | Cookie `Type`・`Message` に種別と本文を入れ、有効期限1秒で消している。`Domain=localhost` を指定している | 8 |
| R-10 | 想定外のエラーのログ | ハンドラーで `slog.Error` によりログに出す | ログに出していない | 4.1 |
| R-11 | データベースへの接続 | 起動時に接続し、失敗したらログに出して終了コード1で終了する。`AutoMigrate` のエラーも確認する | 最初に使われたときに接続し、失敗したら `panic` する。`AutoMigrate` のエラーは確認していない | 9.1 |
| R-12 | 終了処理 | シグナルを受け取ったら受け付けを止め、データベースとの接続を閉じる | `router.Run` の後に `Close` を書いているが、シグナルで止めたときには実行されない | 9.2 |

## 2. パッケージ構成

### 2.1 レイヤーと役割

依存の向きを「ハンドラー → ユースケース → リポジトリ」の一方向にし、上の層は下の層をインターフェースを通して呼び出す。

| 層 | パッケージ | 役割 | 持たない責務 |
|---|---|---|---|
| ルーティング | `app/handlers/web/route` | URLとハンドラーの対応付け、テンプレート・静的ファイルの読み込み | ― |
| ハンドラー | `app/handlers/web` | リクエストの値の取り出しと変換、エラーから画面・メッセージへの変換、画面の表示・リダイレクト | 業務ルールのチェック、データベースの操作 |
| ユースケース | `app/usecases` | 機能ごとの処理の組み立て、ドメインのチェックの呼び出し | HTTP・画面に関すること |
| ドメイン | `app/domain/models`、`app/domain/repository` | Todoと状態の定義、業務ルールのチェック、リポジトリのインターフェースとエラーの定義 | 他の層への依存 |
| データアクセス | `app/db` | データベースへの接続、Todoの読み書き、データベースのエラーからドメインのエラーへの変換 | 業務ルールのチェック |
| 依存の組み立て | `app/injector` | 各層のインスタンスを生成してつなぐ | ― |

### 2.2 依存関係

```mermaid
flowchart TB
    MAIN[main] --> R[route]
    MAIN --> INJ[injector]
    R --> H[handlers]
    H --> UC[usecases]
    UC --> RI[domain/repository<br>インターフェース]
    DB[db] -. 実装 .-> RI
    H & UC & DB --> M[domain/models]
    INJ --> H & UC & DB
```

## 3. モジュール設計

### 3.1 ドメイン（`app/domain/models`）

#### 型と定数

| 名前 | 定義 | 説明 |
|---|---|---|
| `Status` | `int` | Todoの状態 |
| `NotStarted` | `Status = 0` | 未完了 |
| `Done` | `Status = 1` | 完了 |
| `Todo` | `gorm.Model` ＋ `Title string` ＋ `Status Status` | Todo 1件 |

#### 関数・メソッド

| シグネチャ | 処理 | 返すエラー |
|---|---|---|
| `func NewTodo(title string) (*Todo, error)` | タイトルの前後の空白を除き、状態を `NotStarted` にしたTodoを作る | `ErrEmptyTitle` |
| `func (t *Todo) Change(title string, status Status) error` | タイトルと状態をチェックし、問題がなければ書き換える。タイトルは前後の空白を除いて保存する | `ErrEmptyTitle`、`ErrInvalidStatus` |
| `func (s Status) IsValid() bool` | `NotStarted` か `Done` なら `true` | ― |

#### エラー

| 名前 | 意味 |
|---|---|
| `ErrEmptyTitle` | タイトルが空、または空白だけ |
| `ErrInvalidStatus` | 状態が `NotStarted`・`Done` のどちらでもない |

### 3.2 リポジトリ（`app/domain/repository`）

#### インターフェース `TodoRepository`

| シグネチャ | 処理 | 返すエラー |
|---|---|---|
| `FindAll() (*[]models.Todo, error)` | 削除されていないTodoを、状態の昇順・IDの昇順で返す。0件のときは空のスライスを返す | データベースのエラー |
| `FindById(id uint) (*models.Todo, error)` | 削除されていない、指定IDのTodoを返す | `ErrNotFound`、データベースのエラー |
| `Create(todo *models.Todo) error` | Todoを登録し、採番したIDを `todo` に設定する | データベースのエラー |
| `Update(todo *models.Todo) error` | 指定IDのTodoのタイトルと状態を書き換える | `ErrNotFound`、データベースのエラー |
| `Delete(id uint) error` | 指定IDのTodoを論理削除する | `ErrNotFound`、データベースのエラー |
| `Close() error` | データベースとの接続を閉じる | データベースのエラー |

#### エラー

| 名前 | 意味 |
|---|---|
| `ErrNotFound` | 指定したIDのTodoが存在しない、または削除済み |

### 3.3 ユースケース（`app/usecases`）

#### インターフェース `TodoUsecase`

| シグネチャ | 処理 | 返すエラー |
|---|---|---|
| `Show() (*[]models.Todo, error)` | `FindAll` の結果を返す | リポジトリのエラー |
| `SearchByID(id uint) (*models.Todo, error)` | `FindById` の結果を返す | `ErrNotFound`、リポジトリのエラー |
| `Add(title string) error` | `NewTodo` でTodoを作り、`Create` で登録する | `ErrEmptyTitle`、リポジトリのエラー |
| `Edit(id uint, title string, status models.Status) error` | IDを設定したTodoに `Change` で値を設定し、`Update` で保存する | `ErrEmptyTitle`、`ErrInvalidStatus`、`ErrNotFound`、リポジトリのエラー |
| `Delete(id uint) error` | `Delete` を呼ぶ | `ErrNotFound`、リポジトリのエラー |
| `Close() error` | リポジトリの `Close` を呼ぶ | リポジトリのエラー |

- `Add` と `Edit` はタイトル・状態を値で受け取る。Todoの組み立てとチェックはユースケースとドメインで行い、ハンドラーには持たせない。

### 3.4 ハンドラー（`app/handlers/web`）

| メソッド | URL | 処理 |
|---|---|---|
| `MainHandler.Index` | U-01 | `/todo` へリダイレクトする |
| `TodoHandler.Index` | U-02 | `Show` の結果を一覧画面に表示する |
| `TodoHandler.Create` | U-03 | フォームの `title` で `Add` を呼ぶ |
| `TodoHandler.ShowById` | U-04 | パスの `id` を変換し、`SearchByID` の結果を詳細画面に表示する |
| `TodoHandler.Update` | U-05 | パスの `id`、フォームの `title`・`status` を変換し、`Edit` を呼ぶ |
| `TodoHandler.Delete` | U-06 | パスの `id` を変換し、`Delete` を呼ぶ |
| `TodoHandler.Close` | ― | ユースケースの `Close` を呼び、エラーはログに出す |

#### リクエストの値の変換

| 値 | 変換 | 失敗したとき |
|---|---|---|
| パスの `id` | `strconv.ParseUint` で符号なし整数にする | 4章の「IDが不正」として扱う |
| フォームの `status` | 基本設計書5.2の対応表で `Status` にする | 4章の「状態が不正」として扱う |

- 状態の変換をハンドラーで行うのは、フォームの値（`notStarted`、`completed`）が画面の都合で決めた値だからである。ドメインには `Status` だけを渡す。

## 4. エラー設計

### 4.1 方針
- エラーの意味は、ドメインとリポジトリで定義したエラーで表す（3.1、3.2）。ハンドラーは `errors.Is` でエラーを見分け、表示する画面とメッセージを決める。
- データアクセス層は、GORMのエラー（`gorm.ErrRecordNotFound` など）を上の層に出さず、`ErrNotFound` に変換する。
- 想定外のエラー（データベースのエラーなど）は、ハンドラーで `slog.Error` によりログに出す。

### 4.2 エラーと画面・メッセージの対応

| ハンドラー | エラー | 遷移先 | メッセージ |
|---|---|---|---|
| `Index` | すべて | エラー画面（ステータス500） | ― |
| `Create` | `ErrEmptyTitle` | 一覧 | M-E01 |
| `Create` | その他 | 一覧 | M-E01 |
| `ShowById` | IDが不正 | 一覧 | M-E02 |
| `ShowById` | `ErrNotFound` | 一覧 | M-E03 |
| `ShowById` | その他 | 一覧 | M-E03 |
| `Update` | IDが不正 | 一覧 | M-E04 |
| `Update` | 状態が不正、`ErrInvalidStatus` | 詳細 | M-E05 |
| `Update` | `ErrNotFound` | 一覧 | M-E06 |
| `Update` | `ErrEmptyTitle` | 詳細 | M-E07 |
| `Update` | その他 | 詳細 | M-E07 |
| `Delete` | IDが不正 | 一覧 | M-E08 |
| `Delete` | `ErrNotFound` | 一覧 | M-E09 |
| `Delete` | その他 | 詳細 | M-E09 |

### 4.3 HTTPのステータスコード

| 場面 | ステータスコード |
|---|---|
| 画面の表示 | 200 |
| `/` から `/todo` へのリダイレクト | 301 |
| 登録・更新・削除のあとのリダイレクト（成功・失敗とも） | 303 |
| 詳細表示の失敗による一覧へのリダイレクト | 303 |
| エラー画面 | 500 |

## 5. 処理シーケンス

各図の `alt` の中でブラウザに応答を返した場合は、そこで処理を終える。

### 5.1 Todo一覧表示（F-01）

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant H as TodoHandler
    participant U as TodoUsecase
    participant R as TodoRepository
    B->>H: GET /todo
    H->>U: Show()
    U->>R: FindAll()
    alt データベースのエラー
        R-->>U: エラー
        U-->>H: エラー
        H->>H: ログに出す
        H-->>B: 500 エラー画面
    else 成功
        R-->>U: Todoの一覧
        U-->>H: Todoの一覧
        H->>H: 通知メッセージを読み込み、Cookieを削除
        H-->>B: 200 一覧画面
    end
```

### 5.2 Todo登録（F-02）

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant H as TodoHandler
    participant U as TodoUsecase
    participant M as Todo
    participant R as TodoRepository
    B->>H: POST /todo
    H->>U: Add(title)
    U->>M: NewTodo(title)
    alt タイトルが空
        M-->>U: ErrEmptyTitle
        U-->>H: ErrEmptyTitle
        H-->>B: 303 一覧へ（M-E01）
    end
    M-->>U: Todo
    U->>R: Create(todo)
    alt データベースのエラー
        R-->>U: エラー
        U-->>H: エラー
        H->>H: ログに出す
        H-->>B: 303 一覧へ（M-E01）
    else 成功
        R-->>U: nil
        U-->>H: nil
        H-->>B: 303 一覧へ（M-S01）
    end
```

### 5.3 Todo詳細表示（F-03）

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant H as TodoHandler
    participant U as TodoUsecase
    participant R as TodoRepository
    B->>H: GET /todo/{id}
    H->>H: idを変換
    alt idが不正
        H-->>B: 303 一覧へ（M-E02）
    end
    H->>U: SearchByID(id)
    U->>R: FindById(id)
    alt Todoが存在しない
        R-->>U: ErrNotFound
        U-->>H: ErrNotFound
        H-->>B: 303 一覧へ（M-E03）
    else データベースのエラー
        R-->>U: エラー
        U-->>H: エラー
        H->>H: ログに出す
        H-->>B: 303 一覧へ（M-E03）
    else 成功
        R-->>U: Todo
        U-->>H: Todo
        H->>H: 通知メッセージを読み込み、Cookieを削除
        H-->>B: 200 詳細画面
    end
```

### 5.4 Todo更新（F-04）

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant H as TodoHandler
    participant U as TodoUsecase
    participant M as Todo
    participant R as TodoRepository
    B->>H: POST /todo/{id}
    H->>H: idを変換
    alt idが不正
        H-->>B: 303 一覧へ（M-E04）
    end
    H->>H: statusを変換
    alt statusが不正
        H-->>B: 303 詳細へ（M-E05）
    end
    H->>U: Edit(id, title, status)
    U->>M: Change(title, status)
    alt タイトルが空
        M-->>U: ErrEmptyTitle
        U-->>H: ErrEmptyTitle
        H-->>B: 303 詳細へ（M-E07）
    else 状態が範囲外
        M-->>U: ErrInvalidStatus
        U-->>H: ErrInvalidStatus
        H-->>B: 303 詳細へ（M-E05）
    end
    M-->>U: nil
    U->>R: Update(todo)
    alt Todoが存在しない
        R-->>U: ErrNotFound
        U-->>H: ErrNotFound
        H-->>B: 303 一覧へ（M-E06）
    else データベースのエラー
        R-->>U: エラー
        U-->>H: エラー
        H->>H: ログに出す
        H-->>B: 303 詳細へ（M-E07）
    else 成功
        R-->>U: nil
        U-->>H: nil
        H-->>B: 303 詳細へ（M-S02）
    end
```

### 5.5 Todo削除（F-05）

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant H as TodoHandler
    participant U as TodoUsecase
    participant R as TodoRepository
    B->>H: POST /todo/{id}/delete
    H->>H: idを変換
    alt idが不正
        H-->>B: 303 一覧へ（M-E08）
    end
    H->>U: Delete(id)
    U->>R: Delete(id)
    alt Todoが存在しない
        R-->>U: ErrNotFound
        U-->>H: ErrNotFound
        H-->>B: 303 一覧へ（M-E09）
    else データベースのエラー
        R-->>U: エラー
        U-->>H: エラー
        H->>H: ログに出す
        H-->>B: 303 詳細へ（M-E09）
    else 成功
        R-->>U: nil
        U-->>H: nil
        H-->>B: 303 一覧へ（M-S03）
    end
```

## 6. データアクセス設計

| メソッド | 発行するSQLの概要 | 結果の扱い |
|---|---|---|
| `FindAll` | `SELECT * FROM todos WHERE deleted_at IS NULL ORDER BY status, id` | ― |
| `FindById` | `SELECT * FROM todos WHERE id = ? AND deleted_at IS NULL LIMIT 1` | 0件なら `ErrNotFound` |
| `Create` | `INSERT INTO todos (...) VALUES (...)` | ― |
| `Update` | `UPDATE todos SET title = ?, status = ?, updated_at = ? WHERE id = ? AND deleted_at IS NULL` | 更新件数が0なら `ErrNotFound` |
| `Delete` | `UPDATE todos SET deleted_at = ? WHERE id = ? AND deleted_at IS NULL` | 更新件数が0なら `ErrNotFound` |

- 一覧の並び順はデータベースで決め、ハンドラーでは並べ替えない。
- `Update` はGORMの `Save` を使わない。`Save` は存在しないIDを渡すと新規登録になるためである。`Model(&models.Todo{}).Where("id = ?", id).Select("title", "status").Updates(todo)` で更新する。
  - `Select` で列を指定するのは、`Updates` に構造体を渡すと値が0の項目が更新されず、`NotStarted`（0）に戻せなくなるためである。
  - `updated_at` も必ず書き換わるので、存在するTodoの更新件数が0になることはない。
- `Update` と `Delete` は更新件数で存在を判断するので、事前に `FindById` を呼ばない。
- どの処理もSQLを1文だけ発行するので、トランザクションは使わない。

## 7. 画面テンプレート設計

| 画面 | テンプレート | 渡すデータ |
|---|---|---|
| S-01 Todo一覧画面 | `app/templates/todo/index.html` | `todos`（Todoの一覧）、`NotStarted`、`Done`（状態の比較用）、`Message`、`Type`（通知メッセージ） |
| S-02 Todo詳細画面 | `app/templates/todo/show.html` | `todo`（表示するTodo）、`NotStarted`、`Done`、`Message`、`Type` |
| S-03 エラー画面 | `app/templates/error/error.html` | `message`（エラーの内容） |

- `Type` には、通知メッセージの種別（`success` または `error`）を渡す。テンプレートはこの値でCSSクラス（`flash-success`、`flash-error`）を切り替える。
- テンプレートは `html/template` が値をエスケープするので、入力されたタイトルはスクリプトとして実行されない。

## 8. 通知メッセージ設計

| 項目 | 設計 |
|---|---|
| 保存先 | Cookie `flash` |
| 保存する値 | メッセージの番号（例：`M-S01`）。本文はサーバー側の対応表から取り出す |
| 種別 | 番号が `M-S` で始まれば `success`、`M-E` で始まれば `error` |
| 書き込み | リダイレクトの直前に設定する。属性は `Path=/`、`HttpOnly`、`SameSite=Lax`。最大の保存時間は60秒 |
| 読み込み | 画面を表示するときに読み込み、すぐに削除する（`MaxAge=-1` で上書き） |
| 対応表にない番号 | 何も表示しない |

- 読み込んだときに削除することで、メッセージは一度だけ表示される（基本設計書3.4）。保存時間は、読み込まれなかったときに残り続けないための上限である。
- Cookieに本文ではなく番号を入れるのは、利用者がCookieを書き換えても、決めたメッセージ以外は表示されないようにするためである。
- `Domain` は指定しない（アクセスしたホストだけに送られる）。HTTPSで公開する場合は `Secure` を付ける。

## 9. 起動・終了処理

### 9.1 起動

| 順序 | 処理 | 失敗したとき |
|---|---|---|
| 1 | 環境変数 `MYSQL_USER`、`MYSQL_PASSWORD`、`MYSQL_DATABASE` から接続情報を作る（ホストは `db`、文字コードは `utf8mb4`、日時はローカル時刻） | ― |
| 2 | データベースに接続する | ログに出して終了する（終了コード1） |
| 3 | `AutoMigrate` で `todos` テーブルを作成・更新する | ログに出して終了する（終了コード1） |
| 4 | `injector` で各層を組み立てる | ― |
| 5 | ルーティングを設定し、ポート3000で待ち受ける | ログに出して終了する（終了コード1） |

### 9.2 終了

| 順序 | 処理 |
|---|---|
| 1 | `SIGINT`・`SIGTERM` を受け取る（`signal.NotifyContext`） |
| 2 | `http.Server.Shutdown` で新しいリクエストの受け付けを止め、処理中のリクエストを最大5秒待つ |
| 3 | `TodoHandler.Close` を呼び、データベースとの接続を閉じる。失敗してもログに出すだけにする |

## 10. テスト設計

### 10.1 層ごとのテスト

| 対象 | 種類 | 依存先の扱い | 主な確認内容 |
|---|---|---|---|
| `app/domain/models` | 単体テスト | なし | `NewTodo`・`Change` のチェック（空のタイトル、空白だけのタイトル、範囲外の状態）、`IsValid` |
| `app/db` | 結合テスト | txdbでテストごとにトランザクションを巻き戻す | 並び順、削除済みを返さないこと、存在しないIDで `ErrNotFound` を返すこと、`NotStarted` に戻す更新 |
| `app/usecases` | 単体テスト | リポジトリをgomockのモックにする | ドメインのエラーで `Create`・`Update` を呼ばないこと、リポジトリのエラーをそのまま返すこと |
| `app/handlers/web` | 単体テスト | ユースケースをgomockのモックにする | 4.2の表のすべての行（遷移先・ステータスコード・通知メッセージ） |

### 10.2 実行方法
- `make gotest` で全テストを実行し、カバレッジのレポート（`cover.html`）を出力する。

## 付録

### A. 改訂履歴

| 版 | 日付 | 内容 | 作成者 |
|---|---|---|---|
| 0.1 | 2026-11-30 | 初版作成 | |
