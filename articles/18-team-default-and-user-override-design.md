---
title: "【個人開発SaaS】「チーム一括設定」と「個人設定優先」をどう両立する？NULL を活かした3値論理による通知デフォルト設計"
emoji: "🔔"
type: "tech"
topics: ["typescript", "supabase", "react", "設計", "個人開発"]
published: true
---

個人開発で Redmine / Backlog 代替のプロジェクト・課題管理 SaaS「[Taski（タスキ）](https://taski-app.com/?utm_source=zenn&utm_medium=article&utm_campaign=18_team_default_notifications)」を開発・運用しています。

先日、実際にご利用いただいているチームユーザー様から次のようなご要望をいただきました。

> **「スケジュール管理が中心でチケットをクローズしない運用のため、メンバー全員に『停滞チケット通知』が大量に飛んでしまう。チーム単位でデフォルト通知を切り替えられて、メンバーが後から自分で変えた場合は個人設定を優先したい」**

SaaS の設計では定番の **「ワークスペース（チーム）のデフォルト設定」×「個人の上書き（オーバーライド）設定」** の両立です。本記事では、**既存の個人設定テーブルに余計なフラグ列を増やさず、`NULL` の意味を活かした 3 値論理（Three-valued logic）で綺麗に実装した設計** を共有します。

---

## 1. よくある落とし穴：`DEFAULT true` にしてしまうと詰む

個人設定テーブル（`profiles`）にメール通知の ON/OFF カラムを作るとき、最初にやりがちなのが次の定義です。

```sql
-- ❌ 後から「チームデフォルト」を足したくなったときに詰みやすい定義
notify_email_stale boolean NOT NULL DEFAULT true
```

この定義で運用を始めてしまうと、後から「チームデフォルト設定」を導入しようとした瞬間に破綻します。

* 既存ユーザー全員の値が `true` になっているため、**「初期値のまま放置している人」と「自分で明示的に ON を選んだ人」の区別がつかない**
* 結果として、チーム管理者が「停滞通知を OFF」にしても、誰に適用してよいか分からず、`notify_email_customized_keys` のような別管理カラムや中間テーブルを追加する羽目になる

---

## 2. 解決策：`NULL` ＝「未設定（チーム設定に従う）」とする 3 値論理

Taski ではもともと `profiles.notify_email_*` カラムを **Nullable（初期値 `NULL`）** で運用しており、「`!== false` なら送信（未設定は有効扱い）」にしていました。

この **「何も触っていない人は `NULL`、本人がトグルを切り替えた人は `true` または `false`」** という状態を利用すると、追加フラグなしでそのまま以下の優先順位が成立します。

```mermaid
flowchart TD
    A["通知判定開始\nresolveEmailNotificationPreference(key, profile, projectDefaults)"] --> B{"profile[key] は\nboolean か？\n(true / false)"}
    B -->|"Yes (本人が明示設定済み)"| C["個人の設定を採用\nsource: 'user'"]
    B -->|"No (NULL = 未設定)"| D{"project.default_notification_settings[key]\nは boolean か？"}
    D -->|"Yes (チーム設定あり)"| E["チームのデフォルトを採用\nsource: 'project'"]
    D -->|"No (未設定)"| F["システム既定値 true を採用\nsource: 'default'"]
```

### TypeScript での共通判定関数

フロントエンド（UI 表示・リアルタイム通知）とバックエンド（Cron バッチの Edge Functions）で判定がズレないよう、まったく同じ純粋関数で解決しています。

```ts
export type EmailNotificationKey =
  | 'notify_email_overdue'
  | 'notify_email_stale'
  | 'notify_email_mentions'
  | 'notify_email_ticket_updates';

export type ProjectDefaultNotificationSettings = Partial<Record<EmailNotificationKey, boolean>>;
export type EmailNotificationProfileLike = Partial<Record<EmailNotificationKey, boolean | null | undefined>>;

export function resolveEmailNotificationPreference(
  key: EmailNotificationKey,
  profile?: EmailNotificationProfileLike | null,
  projectDefaults?: ProjectDefaultNotificationSettings | null
): { enabled: boolean; source: 'user' | 'project' | 'default' } {
  const userValue = profile?.[key];
  if (typeof userValue === 'boolean') {
    return { enabled: userValue, source: 'user' };
  }

  const projectValue = projectDefaults?.[key];
  if (typeof projectValue === 'boolean') {
    return { enabled: projectValue, source: 'project' };
  }

  return { enabled: true, source: 'default' };
}
```

---

## 3. UI 設計：「なぜいま OFF なのか」と「チーム設定に戻す」の明確化

階層設定でユーザーが混乱しやすいのが、**「自分の画面を開いたら OFF になっているけど、自分が消したのかチームが消したのか分からない」** という状態です。

そこで `resolveEmailNotificationPreference` が返す `source`（`'user' | 'project' | 'default'`）を使い、UI 上でステータスを明示しました。

* `source === 'project'` のとき: **「チーム設定適用中（OFF / ON）」** バッジを表示
* `source === 'user'` のとき: **「個人設定優先中」** バッジ ＋ **「チーム設定に戻す（`NULL` に戻す）」** リンクを表示

これにより、個人で一度 ON/OFF を上書きしたメンバーも、ワンクリックで `NULL`（＝再びチームのデフォルト設定に追従する状態）へ戻せます。

---

## 4. 忘れがちな注意点：4 箇所すべての送信経路を統一する

SaaS の通知は 1 箇所だけで送られているとは限りません。Taski でも以下の **4 つの送信経路** が存在しました。

1. **フロントエンド即時送信**（`@メンション`・担当チケット更新）
2. **毎朝の期限超過リマインダー**（Edge Function + `pg_cron`）
3. **停滞チケットダイジェスト**（Edge Function + `pg_cron`）
4. **MCP 経由更新の通知ダイジェスト**（Edge Function + `pg_cron`）

これらすべてで同じ判定関数（`isEmailNotificationEnabled`）を呼び、プロジェクト設定の `default_notification_settings`（`jsonb`）を合わせて読み込むように統一しています。
また、プロジェクト側は新規の `jsonb` 列 1 つを追加しただけなので、今後「週次レポートメール」などの新しい通知種別が増えても DB マイグレーションなしで拡張できます。

---

## まとめ・実際に試してみる

「チーム一括設定」と「個人設定優先」を両立したい場合、最初から個人設定カラムを `NULL` 許容（未設定表現）にしておくと、後からチームデフォルト層を差し込むのが驚くほどシンプルになります。

この記事で紹介した **通知設定画面（設定 → 通知タブ → チームのデフォルトメール通知）** は、Taski のデモ画面（登録不要・1クリックで起動）で実際に操作できます。ぜひ触ってみてください！

👉 **[Taski デモでチーム通知設定を試す](https://taski-app.com/?demo=1&utm_source=zenn&utm_medium=article&utm_campaign=18_team_default_notifications)**
