# Team Rapportia

多摩エリア密着・大学発DXパッケージ事業。地方個人店向けに「Webサイト制作 + LINE予約 + MEO + 撮影代行 + コンサル」を統合提供します。

---

## 拠点と営業エリア

- **拠点**: 多摩大学多摩キャンパス（東京都多摩市聖ヶ丘）
- **営業エリア**: 大学から半径30km圏（多摩・八王子・町田・相模原北部・調布・府中・川崎北部）

---

## リポジトリ一覧

### 🔴 本部

事業全体の経営文書・戦略・運用台帳。アクセスは経営者のみ。

| リポジトリ | 役割 |
|---|---|
| [team-rapportia](https://github.com/Team-Rapportia/team-rapportia) | 戦略ドキュメント・商談資料・運用手順・契約書テンプレ・採用書類 |

### 🟢 共通項目

全クライアント横断で利用する共通基盤。開発担当チームがアクセス。

| リポジトリ | 役割 |
|---|---|
| [rapportia-base-theme](https://github.com/Team-Rapportia/rapportia-base-theme) | WordPress 親テーマ。新規顧客のフォーク元 |
| [rapportia-liff](https://github.com/Team-Rapportia/rapportia-liff) | LINE LIFF 予約フォーム（全顧客共通） |

### 🔵 クライアント

各クライアント個別のWebサイト・カスタマイズ。担当スタッフのみアクセス。

| リポジトリ | 業種 | プラン |
|---|---|---|
| [demo-cake](https://github.com/Team-Rapportia/demo-cake) | ケーキ屋（架空） | デモ・ショーケース |

新規クライアントは `client-NNN-{エリア}-{店名}` の命名規則で追加していきます。

---

## サービス構成

| プラン | 月額 | 想定月商 | 主なターゲット |
|---|---|---|---|
| Light | ¥15,000〜¥20,000 | ¥40〜¥80万 | 自宅開業・1人美容室 |
| **Standard**（中核） | **¥40,000** | **¥80〜¥150万** | **個人飲食店・個人ケーキ屋** |
| Premium | ¥70,000 | ¥150〜¥250万 | 複数スタッフ美容室・繁盛店 |
| Enterprise | ¥120,000 | ¥250万〜 | 居酒屋・多店舗 |

---

## 技術スタック

| 層 | ツール |
|---|---|
| Web | WordPress + rapportia-base-theme |
| 予約 | Amelia (Standard) / Amelia Pro (Premium) / Cal.com Cloud (Enterprise) |
| 顧客向けフォーム | LINE LIFF + Next.js（Vercel） |
| 決済 | Stripe Checkout（デポジット制） |
| サーバー | ConoHa WING（1顧客1契約） |
| 統合管理 | MainWP |

---

## 運用方針

- 各クライアントは独立リポジトリで管理（セキュリティ最優先）
- 親テーマは契約時バージョンで凍結、バグ発生時のみ個別対応
- 学生スタッフは業務委託契約、担当クライアントのみアクセス権付与
