# 家計簿アプリ DB設計書

## 1. 設計方針

* シングルユーザー前提（ユーザーIDは持たない）
* 収支データを中心に、カテゴリ・固定費判定ルール・予算を分離して管理する
* 固定費は「支出データそのもの」ではなく「判定ルール＋参照ビュー」で扱う
* 将来的な拡張（ユーザー対応・DB移行）を阻害しない正規化を意識する

---

## 2. テーブル一覧

| テーブル名            | 概要          |
| ---------------- | ----------- |
| transactions     | 収入・支出の明細データ |
| categories       | 収支カテゴリマスタ   |
| fixed_cost_rules | 固定費判定ルール    |
| budgets          | 月次予算データ     |

---

## 3. テーブル定義

### 3.1 transactions（収支明細）

| カラム名        | 型        | PK | NN | 説明                    |
| ----------- | -------- | -- | -- | --------------------- |
| id          | INTEGER  | PK | ✓  | 収支ID                  |
| date        | DATE     |    | ✓  | 発生日                   |
| type        | TEXT     |    | ✓  | 区分（income / expense）  |
| category_id | INTEGER  |    | ✓  | カテゴリID（categories.id） |
| amount      | INTEGER  |    | ✓  | 金額（円）                 |
| memo        | TEXT     |    |    | メモ                    |
| created_at  | DATETIME |    | ✓  | 作成日時                  |
| updated_at  | DATETIME |    | ✓  | 更新日時                  |

**補足**

* 固定費かどうかは本テーブルでは保持しない
* 判定は fixed_cost_rules を参照して行う

---

### 3.2 categories（カテゴリマスタ）

| カラム名       | 型        | PK | NN | 説明                   |
| ---------- | -------- | -- | -- | -------------------- |
| id         | INTEGER  | PK | ✓  | カテゴリID               |
| name       | TEXT     |    | ✓  | カテゴリ名                |
| type       | TEXT     |    | ✓  | 区分（income / expense） |
| created_at | DATETIME |    | ✓  | 作成日時                 |
| updated_at | DATETIME |    | ✓  | 更新日時                 |

**補足**

* 支出カテゴリのみが固定費判定の対象となる
* 初期データとして固定カテゴリを投入予定

---

### 3.3 fixed_cost_rules（固定費判定ルール）

| カラム名           | 型        | PK | NN | 説明                   |
| -------------- | -------- | -- | -- | -------------------- |
| id             | INTEGER  | PK | ✓  | ルールID                |
| category_id    | INTEGER  |    | ✓  | 対象カテゴリID             |
| classification | TEXT     |    | ✓  | 分類（fixed / variable） |
| withdrawal_day | INTEGER  |    |    | 引き落とし日（1〜31）         |
| note           | TEXT     |    |    | 備考                   |
| created_at     | DATETIME |    | ✓  | 作成日時                 |
| updated_at     | DATETIME |    | ✓  | 更新日時                 |

**補足**

* カテゴリ単位で固定費か変動費かを判定する
* withdrawal_day は任意（未設定可）

---

### 3.4 budgets（月次予算）

| カラム名         | 型        | PK | NN | 説明            |
| ------------ | -------- | -- | -- | ------------- |
| id           | INTEGER  | PK | ✓  | 予算ID          |
| target_month | TEXT     |    | ✓  | 対象年月（YYYY-MM） |
| amount       | INTEGER  |    | ✓  | 予算金額（円）       |
| created_at   | DATETIME |    | ✓  | 作成日時          |
| updated_at   | DATETIME |    | ✓  | 更新日時          |

---

## 4. テーブル間の関係

```
categories 1 --- * transactions
categories 1 --- 1 fixed_cost_rules
```

* transactions.category_id → categories.id
* fixed_cost_rules.category_id → categories.id

---

## 5. 固定費の扱い方（ロジック補足）

* 支出データ取得時に以下条件で固定費判定を行う

```text
transaction.type = 'expense'
AND category_id に対応する fixed_cost_rules.classification = 'fixed'
```

* 固定費一覧画面では、上記条件を満たす支出を抽出して表示する

---

## 6. 将来拡張を見据えたポイント

* users テーブルを追加すればマルチユーザー対応可能
* fixed_cost_rules を transaction 単位に拡張する余地あり
* DB を SQLite → PostgreSQL に移行しても構造変更が最小限で済む

---

## 7. 備考

* 金額はすべて整数（円）で管理する
* 日付・時刻はアプリケーション側で統一フォーマットに変換する
