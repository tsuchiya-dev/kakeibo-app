# 家計簿アプリ URL設計書

## 1. 設計方針

本設計書では、画面設計書およびDB設計書に基づき、
各画面・操作に対応するURL（エンドポイント）とHTTPメソッドを定義する。

* Webアプリケーションの基本である Request / Response の流れを明確にする
* 1 URL 1 目的を原則とする
* 画面遷移は GET、データ変更は POST を基本とする
* POST 後は POST-Redirect-GET パターンを採用する

---

## 2. URL一覧（画面単位）

| 画面ID | 画面名     | URL           | Method | 概要            |
| ---- | ---------- | ------------- | ------ | ------------- |
| S-01 | ホーム画面   | /             | GET    | 月次サマリー表示      |
| S-02 | 収支管理画面 | /transactions | GET    | 月次の収入・支出一覧表示  |
| S-02 | 収支登録    | /transactions | POST   | 収入・支出の登録      |
| S-03 | 固定費管理画面 | /fixed-cost   | GET    | 固定費一覧・判定ルール表示 |
| S-03 | 固定費設定更新 | /fixed-cost   | POST   | 固定費判定ルール更新    |
| S-04 | 予算設定画面  | /budget       | GET    | 月次予算表示        |
| S-04 | 予算登録・更新 | /budget       | POST   | 月次予算登録・更新     |

---

## 3. 各URLの詳細

### 3.1 ホーム画面

**URL / Method**
GET /

**概要**
当月をデフォルトとして、収入・支出・収支差額・予算との差分を表示する。

**主な処理内容**

* transactions テーブルから当月データを取得
* budgets テーブルから当月予算を取得
* 集計結果を画面に表示

---

### 3.2 収支管理画面（一覧）

**URL / Method**
GET /transactions

**概要**
指定月の収入・支出データを一覧およびカレンダー形式で表示する。

**主な処理内容**

* 対象月の transactions を取得
* 固定費判定ルールを考慮して表示制御

---

### 3.3 収支登録・編集・削除

**URL / Method**
POST /transactions

**概要**
収入・支出データの登録、編集、削除を行う。

**入力項目（例）**

* 日付
* 区分（収入 / 支出）
* カテゴリ
* 金額
* メモ（任意）

**処理フロー**

1. 入力値のバリデーション
2. transactions テーブルへの INSERT / UPDATE / DELETE
3. リダイレクト（/transactions）

---

### 3.4 固定費管理画面

**URL / Method**
GET /fixed-cost

**概要**
固定費一覧および固定費判定ルールを表示する。

**主な処理内容**

* fixed_cost_rules テーブルの取得
* transactions から固定費対象データを抽出

---

### 3.5 固定費判定ルール更新

**URL / Method**
POST /fixed-cost

**概要**
支出カテゴリ単位で固定費 / 変動費の判定ルールを更新する。

**入力項目**

* category_id
* classification（fixed / variable）
* withdrawal_day
* 備考（任意）

**処理フロー**

1. 入力値チェック
2. fixed_cost_rules テーブル更新
3. リダイレクト（/fixed-cost）

---

### 3.6 予算設定画面

**URL / Method**
GET /budget

**概要**
指定月の予算および実績を表示する。

---

### 3.7 予算登録・更新

**URL / Method**
POST /budget

**概要**
月単位の支出予算を登録または更新する。

**入力項目**

* 対象年月
* 予算金額

**処理フロー**

1. 入力値チェック
2. budgets テーブル INSERT / UPDATE
3. リダイレクト（/budget）

---

## 4. 補足

* 編集・削除処理は一覧画面と共通URLで制御する
* 認証・認可は行わないため全URLは直接アクセス可能
* URL設計はシンプルさを優先し、RESTの厳密性は重視しない
