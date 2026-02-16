# 制作依頼機能（案件CRUD）仕様書

## 文書情報

| 項目 | 内容 |
|------|------|
| 文書名 | 制作依頼機能（案件CRUD）仕様書 |
| バージョン | 1.0 |
| 作成日 | 2026-02-10 |
| ステータス | ドラフト |
| 対象機能 | 案件の作成・編集・削除・公開・管理 |

---

## 1. 概要

### 1.1 目的

本仕様書は、Music Portfolio AI プラットフォームにおける「制作依頼機能（案件CRUD）」の機能要件および非機能要件を定義する。

現在、案件（Job）は**閲覧のみ**（一覧表示・詳細表示）が実装されている。本機能の追加により、クライアントが案件を作成・編集・削除・公開できるようになり、案件のライフサイクル全体を管理可能とする。これにより、クライアントが制作依頼を投稿し音楽家とマッチングする一連のフローが完成する。

### 1.2 対象ユーザー

| ユーザー種別 | 説明 | 本機能での役割 |
|-------------|------|---------------|
| クライアント | `is_client: true` のユーザー | 案件の作成・編集・削除・公開・管理 |
| 音楽家 | `is_musician: true` のユーザー | 公開済み案件の閲覧（既存機能） |
| 未認証ユーザー | ログインしていないユーザー | 公開済み案件の閲覧（既存機能） |

### 1.3 スコープ

**スコープ内:**
- Backend: Jobs CRUD API（create / update / destroy / publish / my_jobs）
- Backend: Taxonomy API（genres / instruments / skills 一覧）
- Frontend: 案件作成フォーム、案件編集フォーム
- Frontend: 案件管理画面（自分の案件一覧）
- Frontend: ナビゲーション更新、案件詳細ページの要件表示
- Backend / Frontend テスト

**スコープ外:**
- 案件の検索・フィルタリング機能
- 案件の下書き自動保存機能
- 案件テンプレート機能
- 案件の画像・ファイル添付機能
- 通知機能（案件公開時の通知など）

### 1.4 前提条件

- Phase 1〜5（ユーザープロファイル、タクソノミー、Jobs 拡張、提案・契約、メッセージング）が完了済み
- PostgreSQL 14+ を使用し、`pgcrypto` 拡張が有効化済み
- Devise + JWT による認証基盤が稼働済み
- 既存の Job / JobRequirement モデル・テーブルがそのまま活用可能（マイグレーション不要）

### 1.5 用語定義

| 用語 | 定義 |
|------|------|
| 案件（Job） | クライアントが音楽家に制作を依頼するための募集情報 |
| 要件（JobRequirement） | 案件に紐づくジャンル・楽器・スキルの要求条件 |
| タクソノミー（Taxonomy） | ジャンル（Genre）・楽器（Instrument）・スキル（Skill）のマスターデータ体系 |
| ステータス | 案件の現在の状態（draft / published / in_review / contracted / completed / closed） |
| オーナー | 案件を作成したクライアント（`client_id == current_user.id`） |

---

## 2. 機能要件

### 2.1 案件ステータスライフサイクル

```
draft → published → in_review → contracted → completed
                  → closed
```

| 遷移 | 条件 | トリガー |
|------|------|---------|
| draft → published | オーナーのみ | publish アクション |
| published → in_review | 提案受領時（将来実装） | システム自動 |
| published → closed | オーナーのみ（将来実装） | close アクション |
| in_review → contracted | 提案受諾時 | 既存の ProposalAcceptanceService |
| contracted → completed | マイルストーン完了時（将来実装） | システム自動 |

**制約:**
- 作成時のステータスは常に `draft`
- `publish` アクション実行時に `published_at` を現在時刻で設定
- `contracted` / `completed` 状態の案件は編集・削除不可

### 2.2 API エンドポイント仕様

#### 2.2.1 案件作成 `POST /api/v1/jobs`

| 項目 | 内容 |
|------|------|
| 認証 | 必須（JWT） |
| 認可 | `is_client?` のユーザーのみ |
| 成功レスポンス | `201 Created` |

**リクエストボディ:**

```json
{
  "job": {
    "title": "ロック曲のミキシング",
    "description": "3曲分のミキシングとマスタリングを依頼したい。",
    "budget_jpy": 50000,
    "budget_min_jpy": 30000,
    "budget_max_jpy": 70000,
    "is_remote": true,
    "location_note": "東京都内スタジオでの作業も可",
    "delivery_due_on": "2026-04-30",
    "job_requirements_attributes": [
      { "kind": "genre", "ref_id": 1 },
      { "kind": "instrument", "ref_id": 2 },
      { "kind": "skill", "ref_id": 3 }
    ]
  }
}
```

**パラメータ仕様:**

| パラメータ | 型 | 必須 | バリデーション |
|-----------|-----|------|--------------|
| title | string | Yes | 1〜255文字 |
| description | text | Yes | 空文字不可 |
| budget_jpy | integer | No | 正の整数 |
| budget_min_jpy | integer | No | 正の整数 |
| budget_max_jpy | integer | No | 正の整数、`budget_min_jpy` 以上 |
| is_remote | boolean | No | デフォルト: true |
| location_note | text | No | - |
| delivery_due_on | date | No | ISO 8601 形式 |
| job_requirements_attributes | array | No | 各要素に `kind` と `ref_id` が必須 |
| job_requirements_attributes[].kind | string | Yes | `genre` / `instrument` / `skill` のいずれか |
| job_requirements_attributes[].ref_id | integer | Yes | 対応するマスターデータの ID（存在チェックあり） |

**成功レスポンス (201):**

```json
{
  "job": {
    "uuid": "a1b2c3d4-...",
    "title": "ロック曲のミキシング",
    "description": "3曲分のミキシングとマスタリングを依頼したい。",
    "budget_jpy": 50000,
    "budget_min_jpy": 30000,
    "budget_max_jpy": 70000,
    "is_remote": true,
    "location_note": "東京都内スタジオでの作業も可",
    "delivery_due_on": "2026-04-30",
    "status": "draft",
    "published_at": null,
    "created_at": "2026-02-10T12:00:00.000Z",
    "updated_at": "2026-02-10T12:00:00.000Z",
    "client": {
      "uuid": "x1y2z3...",
      "name": "Studio Alpha"
    },
    "requirements": [
      { "id": 1, "kind": "genre", "ref_id": 1, "name": "Rock" },
      { "id": 2, "kind": "instrument", "ref_id": 2, "name": "Guitar" },
      { "id": 3, "kind": "skill", "ref_id": 3, "name": "Mixing" }
    ]
  }
}
```

**エラーレスポンス:**

| ステータス | 条件 | レスポンス例 |
|-----------|------|-------------|
| 401 Unauthorized | 未認証 | `{ "error": "認証が必要です" }` |
| 403 Forbidden | 非クライアントユーザー | `{ "error": "クライアントのみ案件を作成できます" }` |
| 422 Unprocessable Entity | バリデーションエラー | `{ "errors": ["Title can't be blank"] }` |

---

#### 2.2.2 案件更新 `PATCH /api/v1/jobs/:uuid`

| 項目 | 内容 |
|------|------|
| 認証 | 必須（JWT） |
| 認可 | オーナーのみ |
| ステータス制約 | `draft` または `published` の案件のみ |
| 成功レスポンス | `200 OK` |

**リクエストボディ:**

create と同一構造。部分更新をサポート。`job_requirements_attributes` に `id` を含めると既存要件の更新、`_destroy: true` を含めると削除を行う。

```json
{
  "job": {
    "title": "更新後タイトル",
    "job_requirements_attributes": [
      { "id": 1, "kind": "genre", "ref_id": 2 },
      { "id": 2, "_destroy": true }
    ]
  }
}
```

**エラーレスポンス:**

| ステータス | 条件 | レスポンス例 |
|-----------|------|-------------|
| 401 Unauthorized | 未認証 | `{ "error": "認証が必要です" }` |
| 403 Forbidden | 非オーナー | `{ "error": "アクセス権限がありません" }` |
| 404 Not Found | 存在しないUUID | `{ "error": "案件が見つかりません" }` |
| 422 Unprocessable Entity | contracted/completed 状態 | `{ "error": "この状態の案件は編集できません" }` |
| 422 Unprocessable Entity | バリデーションエラー | `{ "errors": ["Title can't be blank"] }` |

---

#### 2.2.3 案件削除 `DELETE /api/v1/jobs/:uuid`

| 項目 | 内容 |
|------|------|
| 認証 | 必須（JWT） |
| 認可 | オーナーのみ |
| ステータス制約 | `contracted` / `completed` 以外で削除可能 |
| 成功レスポンス | `200 OK` |

**成功レスポンス:**

```json
{
  "message": "案件を削除しました"
}
```

**エラーレスポンス:**

| ステータス | 条件 | レスポンス例 |
|-----------|------|-------------|
| 401 Unauthorized | 未認証 | `{ "error": "認証が必要です" }` |
| 403 Forbidden | 非オーナー | `{ "error": "アクセス権限がありません" }` |
| 404 Not Found | 存在しないUUID | `{ "error": "案件が見つかりません" }` |
| 422 Unprocessable Entity | contracted/completed 状態 | `{ "error": "契約済みまたは完了済みの案件は削除できません" }` |

---

#### 2.2.4 案件公開 `POST /api/v1/jobs/:uuid/publish`

| 項目 | 内容 |
|------|------|
| 認証 | 必須（JWT） |
| 認可 | オーナーのみ |
| ステータス制約 | `draft` の案件のみ |
| 成功レスポンス | `200 OK` |
| 副作用 | `status` を `published` に変更、`published_at` を現在時刻で設定 |

**成功レスポンス:**

create のレスポンスと同一構造（status: "published", published_at 設定済み）。

**エラーレスポンス:**

| ステータス | 条件 | レスポンス例 |
|-----------|------|-------------|
| 401 Unauthorized | 未認証 | `{ "error": "認証が必要です" }` |
| 403 Forbidden | 非オーナー | `{ "error": "アクセス権限がありません" }` |
| 404 Not Found | 存在しないUUID | `{ "error": "案件が見つかりません" }` |
| 422 Unprocessable Entity | draft 以外の状態 | `{ "error": "下書き状態の案件のみ公開できます" }` |

---

#### 2.2.5 自分の案件一覧 `GET /api/v1/jobs/my_jobs`

| 項目 | 内容 |
|------|------|
| 認証 | 必須（JWT） |
| 認可 | `is_client?` のユーザーのみ |
| 成功レスポンス | `200 OK` |
| 説明 | ログイン中のクライアントが所有する全案件（全ステータス）を返す |

**成功レスポンス:**

```json
{
  "jobs": [
    {
      "uuid": "a1b2c3d4-...",
      "title": "ロック曲のミキシング",
      "status": "draft",
      "budget_jpy": 50000,
      "published_at": null,
      "created_at": "2026-02-10T12:00:00.000Z",
      "updated_at": "2026-02-10T12:00:00.000Z",
      "requirements": [
        { "id": 1, "kind": "genre", "ref_id": 1, "name": "Rock" }
      ]
    }
  ]
}
```

**エラーレスポンス:**

| ステータス | 条件 | レスポンス例 |
|-----------|------|-------------|
| 401 Unauthorized | 未認証 | `{ "error": "認証が必要です" }` |
| 403 Forbidden | 非クライアント | `{ "error": "クライアントのみ利用可能です" }` |

---

#### 2.2.6 タクソノミー一覧 API

全エンドポイント共通: 認証不要、`200 OK` で返却。

| エンドポイント | レスポンスキー | 説明 |
|---------------|-------------|------|
| `GET /api/v1/taxonomies/genres` | `genres` | ジャンル一覧 |
| `GET /api/v1/taxonomies/instruments` | `instruments` | 楽器一覧 |
| `GET /api/v1/taxonomies/skills` | `skills` | スキル一覧 |

**レスポンス例 (`GET /api/v1/taxonomies/genres`):**

```json
{
  "genres": [
    { "id": 1, "name": "Rock" },
    { "id": 2, "name": "Pop" },
    { "id": 3, "name": "Jazz" }
  ]
}
```

---

### 2.3 フロントエンド画面仕様

#### 2.3.1 案件作成画面 `/jobs/new`

**画面概要:** クライアントが新しい制作依頼を作成するフォーム画面。

**アクセス制御:** クライアントとしてログイン済みのユーザーのみ。未ログインの場合はエラーメッセージを表示する。

**フォームフィールド:**

| フィールド | 入力形式 | 必須 | 説明 |
|-----------|---------|------|------|
| タイトル | テキスト入力 | Yes | 案件の概要タイトル |
| 説明 | テキストエリア | Yes | 案件の詳細説明 |
| 予算タイプ | トグル切替 | - | 「固定金額」「範囲指定」の切替 |
| 予算（固定） | 数値入力 | No | 固定金額選択時に表示 |
| 予算（下限） | 数値入力 | No | 範囲指定選択時に表示 |
| 予算（上限） | 数値入力 | No | 範囲指定選択時に表示 |
| リモート可否 | チェックボックス | No | デフォルト: ON |
| 場所補足 | テキスト入力 | No | スタジオ指定など |
| 納期 | 日付入力 | No | カレンダーから選択 |
| 要件（ジャンル） | セレクト（複数選択） | No | Taxonomy API から取得 |
| 要件（楽器） | セレクト（複数選択） | No | Taxonomy API から取得 |
| 要件（スキル） | セレクト（複数選択） | No | Taxonomy API から取得 |

**アクション:**

| ボタン | 動作 | 遷移先 |
|--------|------|--------|
| 下書き保存 | `POST /api/v1/jobs` で draft 作成 | `/jobs/my-jobs` |
| キャンセル | フォームを破棄 | `/jobs/my-jobs` |

**状態管理:**
- ローディング中はフォーム送信ボタンを非活性化
- 送信成功時は成功メッセージ表示後にリダイレクト
- 送信失敗時はエラーメッセージをフォーム上部に表示

---

#### 2.3.2 案件編集画面 `/jobs/[uuid]/edit`

**画面概要:** 既存の下書きまたは公開中の案件を編集するフォーム画面。

**アクセス制御:** 案件オーナーのみ。非オーナーの場合はエラーメッセージを表示する。

**フォームフィールド:** 案件作成画面と同一。初期値として既存データを設定する。

**アクション:**

| ボタン | 動作 | 遷移先 |
|--------|------|--------|
| 保存 | `PATCH /api/v1/jobs/:uuid` で更新 | `/jobs/my-jobs` |
| キャンセル | 変更を破棄 | `/jobs/my-jobs` |

**データ読み込み:**
- 画面表示時に `GET /api/v1/jobs/:uuid` で案件データを取得
- `contracted` / `completed` 状態の案件はフォームを表示せず、エラーメッセージを表示

---

#### 2.3.3 案件管理画面 `/jobs/my-jobs`

**画面概要:** ログイン中のクライアントが所有する全案件を一覧表示し、ライフサイクル操作を行う画面。

**アクセス制御:** クライアントとしてログイン済みのユーザーのみ。

**一覧表示項目:**

| 項目 | 説明 |
|------|------|
| タイトル | 案件タイトル |
| ステータスバッジ | 下書き / 公開中 / 選考中 / 契約済み / 完了 / 閉鎖 |
| 予算 | 固定金額 or 範囲表示 |
| 作成日 | 案件作成日 |
| 要件タグ | ジャンル・楽器・スキルのタグ表示 |

**ステータスバッジ配色:**

| ステータス | 表示テキスト | 配色 |
|-----------|-------------|------|
| draft | 下書き | グレー |
| published | 公開中 | グリーン |
| in_review | 選考中 | イエロー |
| contracted | 契約済み | ブルー |
| completed | 完了 | パープル |
| closed | 閉鎖 | レッド |

**アクションボタン（ステータス別表示制御）:**

| アクション | 表示条件 | 動作 |
|-----------|---------|------|
| 公開 | `draft` のみ | `POST /api/v1/jobs/:uuid/publish` を実行。確認ダイアログ表示後に実行。 |
| 編集 | `draft` / `published` のみ | `/jobs/[uuid]/edit` へ遷移 |
| 削除 | `contracted` / `completed` 以外 | `DELETE /api/v1/jobs/:uuid` を実行。確認ダイアログ表示後に実行。 |
| 詳細 | 全ステータス | `/jobs/[uuid]` へ遷移 |
| 新規作成 | 常時（ヘッダー領域） | `/jobs/new` へ遷移 |

---

#### 2.3.4 ヘッダーナビゲーション更新

**現在のナビゲーション:**
- 案件を探す (`/jobs`)
- 音楽家を探す (`/`)
- 楽曲アップロード

**追加するナビゲーション:**
- 「案件管理」リンク (`/jobs/my-jobs`)

**表示条件:**
- `localStorage` からユーザー情報を取得
- `is_client: true` のユーザーにのみ表示

---

#### 2.3.5 案件詳細画面の更新 `/jobs/[uuid]`

**既存の表示項目に追加:**
- 要件タグ（ジャンル / 楽器 / スキル）をバッジ形式で表示

**タグ配色:**

| 種別 | 配色 |
|------|------|
| ジャンル | ブルー系 |
| 楽器 | グリーン系 |
| スキル | パープル系 |

---

### 2.4 Backend モデル変更仕様

#### 2.4.1 Job モデルへの追加

**追加メソッド:**

| メソッド | 説明 | 仕様 |
|---------|------|------|
| `accepts_nested_attributes_for :job_requirements` | 要件のネスト管理 | `allow_destroy: true` で要件の削除もサポート |
| `publish!` | 案件を公開する | `draft?` の場合のみ `status: 'published'`, `published_at: Time.current` に更新。それ以外は `false` を返す |
| `owned_by?(user)` | 案件の所有者判定 | `client_id == user.id` を返す |

---

## 3. 非機能要件

### 3.1 パフォーマンス

| 項目 | 要件 | 根拠 |
|------|------|------|
| API レスポンスタイム | 各 API エンドポイントのレスポンスが **500ms 以内**（P95） | ユーザー体感として許容可能な範囲 |
| N+1 クエリ防止 | 一覧系 API で `.includes()` を使用し、N+1 クエリを排除 | 既存の jobs#index / proposals#index パターンに準拠 |
| フロントエンドビルド | `npm run build` が **60秒以内** に完了 | CI/CD パイプラインの効率維持 |
| ページ初期表示 | 案件管理画面のデータ取得が **1秒以内** | クライアント体験の維持 |

### 3.2 セキュリティ

| 項目 | 要件 | 実装方針 |
|------|------|---------|
| 認証 | 全 CRUD エンドポイント（index / show 除く）で JWT 認証を必須とする | Devise + JWT。`skip_before_action :authenticate_user!` は `[:index, :show]` のみ |
| 認可（ロールベース） | 案件作成・my_jobs は `is_client?` のユーザーのみ許可 | コントローラー内での明示的チェック |
| 認可（オーナーベース） | 案件更新・削除・公開はオーナー（`client_id == current_user.id`）のみ許可 | `owned_by?` メソッドによる判定 |
| Strong Parameters | 許可されたパラメータのみ受け付ける | `params.require(:job).permit(...)` で明示的に制限 |
| UUID 公開 | 内部 bigint ID をレスポンスに含めない | UUID のみをレスポンスに含める |
| 入力バリデーション | 全ユーザー入力に対してサーバーサイドバリデーションを実施 | Rails バリデーション + カスタムバリデーション |
| エラーメッセージ | エラーレスポンスにデータベース内部情報やスタックトレースを含めない | ユーザーフレンドリーなメッセージのみ返却 |
| CSRF 保護 | API モードのため明示的 CSRF 保護は不要（JWT で代替） | `ActionController::API` ベース |
| XSS 防止 | ユーザー入力のフロントエンド表示時にエスケープ | React の標準エスケープ機構に依存 |
| SQL インジェクション防止 | ActiveRecord のパラメータバインディングのみ使用 | 生の SQL クエリを使用しない |

### 3.3 テスト

| 項目 | 要件 |
|------|------|
| テスト手法 | TDD（テスト駆動開発）。RED → GREEN → REFACTOR サイクルを遵守 |
| Backend テストカバレッジ | 新規追加コードの **80% 以上** |
| Backend テスト種別 | Model spec（publish!, owned_by?）+ Request spec（全 CRUD エンドポイント） |
| Frontend テスト | `npm run build` でビルドエラーなし、`npm test` で全テスト通過 |
| 異常系テスト | 認証エラー（401）、認可エラー（403）、バリデーションエラー（422）、リソース未検出（404）を全て網羅 |

**Backend Request Spec テストケース一覧:**

| エンドポイント | テストケース | 期待結果 |
|---------------|-------------|---------|
| POST /api/v1/jobs | クライアントが draft 案件を作成できる | 201 Created |
| POST /api/v1/jobs | job_requirements_attributes でネスト作成できる | 201 Created |
| POST /api/v1/jobs | 非クライアント（音楽家）は作成不可 | 403 Forbidden |
| POST /api/v1/jobs | 未認証は作成不可 | 401 Unauthorized |
| POST /api/v1/jobs | バリデーションエラー時 | 422 Unprocessable Entity |
| PATCH /api/v1/jobs/:uuid | オーナーが draft 案件を更新できる | 200 OK |
| PATCH /api/v1/jobs/:uuid | オーナーが published 案件を更新できる | 200 OK |
| PATCH /api/v1/jobs/:uuid | 非オーナーは更新不可 | 403 Forbidden |
| PATCH /api/v1/jobs/:uuid | contracted 状態は編集不可 | 422 Unprocessable Entity |
| DELETE /api/v1/jobs/:uuid | オーナーが draft 案件を削除できる | 200 OK |
| DELETE /api/v1/jobs/:uuid | 非オーナーは削除不可 | 403 Forbidden |
| DELETE /api/v1/jobs/:uuid | contracted 状態は削除不可 | 422 Unprocessable Entity |
| POST /api/v1/jobs/:uuid/publish | draft → published 遷移成功 | 200 OK |
| POST /api/v1/jobs/:uuid/publish | published 状態からは遷移不可 | 422 Unprocessable Entity |
| GET /api/v1/jobs/my_jobs | クライアントの全案件（全ステータス）を返す | 200 OK |
| GET /api/v1/jobs/my_jobs | 非クライアントは取得不可 | 403 Forbidden |

**Backend Model Spec テストケース一覧:**

| メソッド | テストケース | 期待結果 |
|---------|-------------|---------|
| `publish!` | draft 状態から published に遷移できる | true, status: 'published', published_at 設定 |
| `publish!` | draft 以外の状態からは遷移できない | false, 状態変更なし |
| `owned_by?` | オーナーの場合 | true |
| `owned_by?` | 非オーナーの場合 | false |

### 3.4 可用性・信頼性

| 項目 | 要件 |
|------|------|
| データ整合性 | 案件作成時に job_requirements のネスト作成はトランザクション内で実行。部分的な作成を防止 |
| べき等性 | 案件公開（publish）は既に published の場合エラーを返す（二重公開防止） |
| 関連データの整合性 | 案件削除時に `dependent: :destroy` で関連する job_requirements, proposals, conversations を連鎖削除 |

### 3.5 保守性

| 項目 | 要件 |
|------|------|
| コーディング規約 | 既存のコードスタイル・パターンに準拠 |
| ファイルサイズ | 1 ファイルあたり 800 行以下 |
| 関数サイズ | 1 関数あたり 50 行以下 |
| 認可ロジック | コントローラー内にインラインで実装（既存パターンに合わせる。Pundit 等の認可 gem は導入しない） |
| JSON レスポンス構築 | コントローラー内のヘルパーメソッドで構築（既存の proposals_controller.rb の `proposal_payload` パターンに準拠） |
| API ユーティリティ | フロントエンドに共通 API 関数を新設（`frontend/src/lib/api.ts`）し、各画面での fetch 重複を排除 |
| イミュータブルパターン | フロントエンドの状態更新では既存オブジェクトを変更せず、新しいオブジェクトを生成 |

### 3.6 互換性

| 項目 | 要件 |
|------|------|
| 既存 API への影響 | 既存の `GET /api/v1/jobs`（index）、`GET /api/v1/jobs/:uuid`（show）のレスポンス形式を変更しない |
| 既存 DB スキーマへの影響 | 新規マイグレーション不要。既存テーブル構造をそのまま活用 |
| ルーティング | 既存の proposals ルーティング（`resources :proposals, only: [:index, :create], param: :uuid`）を維持 |

---

## 4. 設計ポリシー

### 4.1 認可モデル

本機能では Pundit 等の認可 gem を導入せず、コントローラー内での明示的チェックを採用する。

**理由:**
- 既存の `ProposalsController` が同じパターンを使用しており、一貫性を維持するため
- 案件 CRUD の認可ルールが単純（ロールチェック + オーナーチェック）で、認可 gem のオーバーヘッドに見合わないため

**認可チェックの実装パターン:**

```ruby
# ロールチェック
unless current_user.is_client?
  render json: { error: 'クライアントのみ案件を作成できます' }, status: :forbidden
  return
end

# オーナーチェック
unless @job.owned_by?(current_user)
  render json: { error: 'アクセス権限がありません' }, status: :forbidden
  return
end

# ステータス制約チェック
if @job.contracted? || @job.completed?
  render json: { error: 'この状態の案件は編集できません' }, status: :unprocessable_entity
  return
end
```

### 4.2 ネスト属性管理

`accepts_nested_attributes_for` を使用し、案件と要件を1リクエストで一括管理する。

**理由:**
- クライアントにとっての操作が直感的（案件情報と要件を一画面で入力）
- トランザクション内での整合性保証
- 1 API コール = 1 DB トランザクション の原則遵守

### 4.3 UUID 公開 ID

外部（API レスポンス / URL パラメータ）に公開する ID は UUID を使用し、内部の bigint ID を外部に露出しない。

**理由:**
- 連番 ID の推測によるリソース列挙攻撃の防止
- 既存の全エンドポイント（jobs, proposals, contracts, conversations）が UUID パターンを採用済み

### 4.4 フロントエンドアーキテクチャ

| 方針 | 説明 |
|------|------|
| Server Component と Client Component の使い分け | データ閲覧のみの画面は Server Component、ユーザー操作を伴う画面は Client Component |
| 共通 API ユーティリティ | `frontend/src/lib/api.ts` に共通の fetch 関数と各エンドポイント関数を集約 |
| JWT 管理 | `localStorage` の `jwt` キーから取得（既存パターンに準拠） |
| 状態管理 | `useState` フックで管理（既存パターンに準拠。グローバルストアは導入しない） |
| エラーハンドリング | 全フォームにエラー表示領域を確保。API エラーメッセージをそのまま表示 |

### 4.5 テスト方針

本機能のテストは TDD（テスト駆動開発）で実施する。

| フェーズ | 内容 |
|---------|------|
| RED | テストを先に書き、失敗することを確認 |
| GREEN | テストを通す最小限の実装を記述 |
| REFACTOR | コードを整理し、テストが通ることを再確認 |

**テストデータ生成:**
- 本プロジェクトでは `factory_bot` を使用しない
- 各テスト内で `User.create!` / `Job.create!` 等で直接テストデータを生成（既存パターンに準拠）

**認証テスト:**
- `POST /auth/sign_in` でログインし、レスポンスの `Authorization` ヘッダーから JWT を取得
- 取得した JWT を後続リクエストの `Authorization` ヘッダーに設定

---

## 5. データフロー

### 5.1 案件作成フロー

```
クライアント → [案件作成画面]
  ↓
フォーム入力（タイトル、説明、予算、要件など）
  ↓
[下書き保存] ボタンクリック
  ↓
Frontend → POST /api/v1/jobs (JWT ヘッダー付き)
  ↓
Backend: authenticate_user! → is_client? チェック
  ↓
Backend: Job.create! + job_requirements (トランザクション)
  ↓
Backend → 201 Created { job: { ... } }
  ↓
Frontend: 成功メッセージ表示 → /jobs/my-jobs へリダイレクト
```

### 5.2 案件公開フロー

```
クライアント → [案件管理画面]
  ↓
draft 状態の案件で [公開] ボタンクリック
  ↓
確認ダイアログ:「この案件を公開しますか？」
  ↓
[OK] クリック
  ↓
Frontend → POST /api/v1/jobs/:uuid/publish (JWT ヘッダー付き)
  ↓
Backend: authenticate_user! → owned_by? チェック → draft? チェック
  ↓
Backend: job.publish! (status → published, published_at 設定)
  ↓
Backend → 200 OK { job: { status: "published", ... } }
  ↓
Frontend: 案件管理画面の一覧を更新（ステータスバッジが「公開中」に変化）
```

### 5.3 タクソノミー取得フロー（案件フォーム初期化時）

```
クライアント → [案件作成/編集画面] 表示
  ↓
useEffect で 3 API を並列呼び出し:
  ├── GET /api/v1/taxonomies/genres
  ├── GET /api/v1/taxonomies/instruments
  └── GET /api/v1/taxonomies/skills
  ↓
レスポンス受信後、セレクトボックスの選択肢を更新
```

---

## 6. 影響範囲

### 6.1 変更ファイル一覧

| ファイル | 操作 | 変更概要 |
|---------|------|---------|
| `backend/app/models/job.rb` | 変更 | `accepts_nested_attributes_for`, `publish!`, `owned_by?` 追加 |
| `backend/app/controllers/api/v1/jobs_controller.rb` | 変更 | create / update / destroy / publish / my_jobs アクション追加 |
| `backend/app/controllers/api/v1/taxonomies_controller.rb` | 新規 | Taxonomy API コントローラー |
| `backend/config/routes.rb` | 変更 | Jobs 全 CRUD ルーティング + publish + my_jobs + Taxonomy ルーティング追加 |
| `backend/spec/requests/api/v1/jobs_spec.rb` | 変更 | CRUD テストケース追加 |
| `backend/spec/requests/api/v1/taxonomies_spec.rb` | 新規 | Taxonomy API テスト |
| `backend/spec/models/job_spec.rb` | 変更 | publish!, owned_by? テスト追加 |
| `frontend/src/types/index.ts` | 変更 | JobRequirement, JobStatus, Genre, Instrument, Skill 型追加 |
| `frontend/src/lib/api.ts` | 新規 | 共通 API ユーティリティ |
| `frontend/src/components/JobForm.tsx` | 新規 | 案件作成/編集フォームコンポーネント |
| `frontend/src/app/jobs/new/page.tsx` | 新規 | 案件作成画面 |
| `frontend/src/app/jobs/[id]/edit/page.tsx` | 新規 | 案件編集画面 |
| `frontend/src/app/jobs/my-jobs/page.tsx` | 新規 | 案件管理画面 |
| `frontend/src/components/Header.tsx` | 変更 | 「案件管理」ナビゲーションリンク追加 |
| `frontend/src/app/jobs/[id]/page.tsx` | 変更 | 要件タグ表示追加 |
| `CLAUDE.md` | 変更 | API エンドポイント・実装進捗を更新 |

### 6.2 既存機能への影響

| 既存機能 | 影響 | 対策 |
|---------|------|------|
| 案件一覧 API (`GET /api/v1/jobs`) | 影響なし | レスポンス形式を変更しない |
| 案件詳細 API (`GET /api/v1/jobs/:uuid`) | 影響なし | レスポンス形式を変更しない。show 側でも requirements を返す場合は追加フィールドとして扱う |
| 提案 API (`/api/v1/jobs/:job_uuid/proposals`) | 影響なし | ルーティングのネスト構造を維持 |
| フロントエンド案件一覧画面 (`/jobs`) | 影響なし | Server Component のため変更不要 |
| フロントエンド案件詳細画面 (`/jobs/[id]`) | 軽微な変更 | 要件タグ表示を追加するのみ |

---

## 7. 受入条件

本機能の完了を判定するための受入条件を以下に定める。

### 7.1 Backend

- [ ] `POST /api/v1/jobs` でクライアントが draft 案件を作成できる
- [ ] `PATCH /api/v1/jobs/:uuid` でオーナーが案件を更新できる
- [ ] `DELETE /api/v1/jobs/:uuid` でオーナーが案件を削除できる
- [ ] `POST /api/v1/jobs/:uuid/publish` で draft 案件を公開できる
- [ ] `GET /api/v1/jobs/my_jobs` でクライアントの全案件を取得できる
- [ ] Taxonomy API（genres / instruments / skills）が正しくデータを返す
- [ ] 非クライアントユーザーによる案件作成が 403 で拒否される
- [ ] 非オーナーによる案件更新・削除・公開が 403 で拒否される
- [ ] contracted / completed 状態の案件の編集・削除が 422 で拒否される
- [ ] 全テストケースが通過する（`bundle exec rspec` が成功）

### 7.2 Frontend

- [ ] 案件作成画面でフォーム入力・送信ができる
- [ ] 案件編集画面で既存データが読み込まれ、更新ができる
- [ ] 案件管理画面で自分の案件が一覧表示される
- [ ] 案件管理画面から公開・編集・削除操作ができる
- [ ] 案件詳細画面に要件タグが表示される
- [ ] ヘッダーに「案件管理」リンクが表示される（クライアントのみ）
- [ ] `npm run build` がエラーなく完了する
- [ ] `npm test` が全て通過する

### 7.3 手動検証フロー

1. クライアントでログイン
2. ヘッダーの「案件管理」から管理画面へ遷移
3. 「新規作成」で案件作成画面を開き、フォームに入力して下書き保存
4. 案件管理画面に戻り、下書き案件が表示されることを確認
5. 「編集」で案件内容を変更し、保存
6. 「公開」で案件を公開し、ステータスが「公開中」に変化することを確認
7. 案件一覧画面（`/jobs`）で公開済み案件が表示されることを確認
8. 案件詳細画面で要件タグが表示されることを確認
9. 案件管理画面に戻り、「削除」で draft 案件を削除

---

## 付録

### A. 既存テーブル構造（参考）

**jobs テーブル:**

| カラム | 型 | NULL | デフォルト | 説明 |
|--------|-----|------|-----------|------|
| id | bigint | No | auto | 内部主キー |
| client_id | bigint | No | - | 依頼者ユーザー ID (FK → users) |
| track_id | bigint | Yes | - | 楽曲 ID (FK → tracks) |
| title | string | No | - | 案件タイトル |
| description | text | No | - | 案件説明 |
| budget_jpy | integer | Yes | - | 予算（固定金額） |
| budget_min_jpy | integer | Yes | - | 予算下限 |
| budget_max_jpy | integer | Yes | - | 予算上限 |
| status | string | No | 'draft' | ステータス |
| is_remote | boolean | No | true | リモート可否 |
| location_note | text | Yes | - | 場所補足 |
| delivery_due_on | date | Yes | - | 納期 |
| published_at | datetime | Yes | - | 公開日時 |
| uuid | uuid | No | gen_random_uuid() | 公開 ID |
| created_at | datetime | No | - | 作成日時 |
| updated_at | datetime | No | - | 更新日時 |

**job_requirements テーブル:**

| カラム | 型 | NULL | デフォルト | 説明 |
|--------|-----|------|-----------|------|
| id | bigint | No | auto | 内部主キー |
| job_id | bigint | No | - | 案件 ID (FK → jobs) |
| kind | string | No | - | 種別 (genre / instrument / skill) |
| ref_id | bigint | No | - | 参照先マスター ID |
| uuid | uuid | No | gen_random_uuid() | 公開 ID |
| created_at | datetime | No | - | 作成日時 |
| updated_at | datetime | No | - | 更新日時 |

### B. 関連する既存ルーティング（参考）

```ruby
# 現在の routes.rb（jobs 関連抜粋）
resources :jobs, only: [:index, :show], param: :uuid do
  resources :proposals, only: [:index, :create], param: :uuid
end
```

**変更後:**

```ruby
resources :jobs, param: :uuid do
  collection do
    get :my_jobs
  end
  member do
    post :publish
  end
  resources :proposals, only: [:index, :create], param: :uuid
end

# Taxonomy
get 'taxonomies/genres', to: 'taxonomies#genres'
get 'taxonomies/instruments', to: 'taxonomies#instruments'
get 'taxonomies/skills', to: 'taxonomies#skills'
```
