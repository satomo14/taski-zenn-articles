---
title: "【個人開発SaaS】Freeプランのアカウント使い回しを防ぐ：Supabaseで「後勝ちシングルセッション制御」を実装した話"
emoji: "🔐"
type: "tech"
topics: ["supabase", "react", "typescript", "認証", "個人開発"]
published: true
---

個人開発で Redmine / Backlog 代替のプロジェクト・課題管理 SaaS「[Taski（タスキ）](https://taski-app.com/?utm_source=zenn&utm_medium=article&utm_campaign=17_supabase_single_active_session)」を開発・運用しています。

Taski の有料プラン（Team）は **人数無制限のチーム定額制（月3,300円）** ですが、Free プランは **最大 5 名・3 プロジェクトまで** という上限を設けています。

ここで個人開発 SaaS ならではの悩みが出てきます。

> **「6人目以降を招待したいとき、1つのメールアドレスのアカウントを複数人で使い回されてしまうのでは？」**

そこで、同一メールアドレスでの同時ログインを禁止する **「シングルセッション制御（1アカウント1セッション）」** を Supabase Auth ＋ RLS 保護テーブルで実装しました。本記事では、**「先勝ち」ではなく「後勝ち」を選んだ理由** と、実装時に踏んだ **3つの実務上の落とし穴** を共有します。

---

## 1. なぜ「先勝ち」ではなく「後勝ち」にしたのか

同時ログインを制限する方法は大きく 2 通りあります。

* **先勝ち方式（後のログインを拒否）**
  - 別端末がログイン中なら、新しいログインをエラーで弾く
  - ❌ **罠**：自宅 PC でログアウトせずにブラウザを閉じたまま出社すると、タイムアウトするまで**本人すらログインできなくなる**（問い合わせの温床になる）
* **後勝ち方式（後のログインを優先し、前の端末をログアウト）**
  - 新しい端末でログインすると、**先にログインしていた他端末を自動ログアウト**させる
  - ✅ **メリット**：本人はいつでも確実にログインできる。一方で、誰かがログインすると別の人の画面が落ちるため、**複数人での同時作業（アカウント使い回し）だけが成立しなくなる**

結果として、UX を損なわずに使い回しを抑止できる **後勝ち方式** を採用しました。

---

## 2. 全体設計：`signOut({ scope: 'others' })` だけでは足りない理由

Supabase Auth には `supabase.auth.signOut({ scope: 'others' })` という便利な API があります。これを呼ぶと、他端末のリフレッシュトークンをサーバー側で即座に無効化できます。

ただし、**すでに発行済みのアクセストークン（JWT）は有効期限（既定で最大1時間）が切れるまで有効** です。つまり、`signOut({ scope: 'others' })` だけでは「最大1時間は他端末で操作を続けられる」隙間が残ります。

そこで、本人専用の RLS 保護テーブル（`user_private_settings`）に `active_session_token` カラムを持たせ、**「サーバー側のリフレッシュ失効」＋「クライアント側のトークン照合による即時ログアウト」** の 2 段構えにしました。

```mermaid
sequenceDiagram
    participant A as 端末A（ログイン中）
    participant DB as Supabase (user_private_settings)
    participant B as 端末B（後からログイン）

    B->>DB: 明示ログイン → 新しい deviceToken を発行・保存
    B->>DB: supabase.auth.signOut({ scope: 'others' })
    Note over A: ウィンドウ復帰 / 60秒周期チェック
    A->>DB: active_session_token を照合
    DB-->>A: token不一致を検知
    A->>A: scope: 'local' で即ログアウト ＆ 理由バナー表示
```

---

## 3. 実装で踏んだ 3 つの落とし穴と対策

単純に「`SIGNED_IN` が来たら新しいトークンを上書きして他端末を蹴る」と書くと、実務ではすぐにバグります。実際に直した 3 つのポイントを紹介します。

### 落とし穴①：同ブラウザの別タブや「タブ復帰」で自分を蹴ってしまう
Supabase（`auth-js`）は、**別の Chrome タブから戻ってきた（`visibilitychange`）だけでも `SIGNED_IN` イベントを再送出する** 挙動があります。また、同じブラウザで 2 つのタブを開いて「課題一覧」と「ガントチャート」を見比べる使い方も一般的です。

* **対策**:
  1. 端末トークン（`taski_device_session_token`）を `localStorage` に保存し、**同一ブラウザ内の全タブで共有**する。
  2. **明示的なログイン操作（メール / Google / GitHub 押下時）だけ** フラグ（`LOGIN_PENDING_KEY`）を立て、その後のプロフィール読込時のみ新トークンを発行して DB を上書きする。通常のリロードや別タブ復帰時は上書きせず、DB との照合だけ行う。

```ts
// 端末（同一ブラウザ内の全タブで共有）のトークンを取得・新規発行
export const getOrCreateDeviceSessionToken = (forceNew = false): string => {
  if (!forceNew) {
    const existing = localStorage.getItem(DEVICE_SESSION_TOKEN_KEY);
    if (existing?.trim()) return existing.trim();
  }
  const created = crypto.randomUUID();
  localStorage.setItem(DEVICE_SESSION_TOKEN_KEY, created);
  return created;
};
```

### 落とし穴②：確認メール・パスワード再設定リンク経由のログインが即ログアウトされる
「明示的なログインボタン押下時」だけに限定すると、**別の端末やメールアプリから「確認メール」や「パスワード再設定リンク」を開いてログインしたとき** にフラグが立たず、前の端末のトークンと不一致になって **ログイン直後に強制ログアウト** されてしまいます。

* **対策**: マウント時に URL（`#access_token=`、`?code=`、`?token_hash=`、`type=signup|recovery|magiclink`、`/reset-password`）を判定するヘルパー `isAuthLinkCallbackUrl()` を用意し、該当する場合や `PASSWORD_RECOVERY` イベント発火時にも明示的ログインフラグを立てるようにしました。

```mermaid
flowchart TD
    S["セッション確立 / マウント"] --> Q{"明示ログインボタン押下\nまたは リンク経由(URL / PASSWORD_RECOVERY)?"}
    Q -->|Yes| N["新トークン発行 ＆ DB上書き\nsignOut({ scope: 'others' })"]
    Q -->|No（リロード・別タブ）| C{"DBのトークンと一致?"}
    C -->|一致 / DB未設定| OK["そのまま利用継続"]
    C -->|不一致| OUT["scope: 'local' でログアウト\n理由バナー表示"]
```

### 落とし穴③：更新トークン失効による `SIGNED_OUT` で理由バナーが出ない
他端末の `signOut({ scope: 'others' })` が効いた状態で、既存端末が定期照合よりも先にトークン更新に失敗すると、DB 照合を通らずにそのまま `SIGNED_OUT` イベントが発火します。このとき何も出さないと、ユーザーは「バグで突然ログアウトされた」と感じます。

* **対策**: 手動の `signOut()` / 退会処理中だけ `manualSignOutRef.current = true` を立てておき、ログイン状態から非手動で `SIGNED_OUT` を受け取った場合も「他の端末またはブラウザで同じメールアドレスのログインが行われたため、この端末からログアウトしました。」という理由バナーを表示するようにしました。

---

## 4. 運用上の配慮：`internal` アカウントの除外と安全フォールバック

* **社内検証アカウント（`plan === 'internal'`）の除外**: 開発者・運用メンバーは PC とスマホで同時にログインして検証することが多いため、`isSingleSessionExcludedPlan(plan)` で制限対象から除外しています。
* **マイグレーション未適用時のフォールバック**: フロントエンドのデプロイが DB マイグレーションより先に行われてもアプリが落ちないよう、`user_private_settings` の `active_session_token` 列取得がエラーになった場合は既存列のみ取得するフォールバックを入れています。

---

## まとめ

* 使い回し対策は「先勝ち」より **「後勝ち（同ブラウザ複数タブ許可）」** が運用トラブルを防ぎやすい
* `signOut({ scope: 'others' })` だけでなく、**DB トークン照合＋リンク経由ログイン検知＋非手動 `SIGNED_OUT` 通知** まで揃えて初めて現場で破綻しないシングルセッション制御になる

---

### Taski の操作感をデモ環境で試す

Taski は登録不要・1秒で起動するデモ環境を用意しています（カンバン・半日単位ガントチャート・イナズマ線・クリティカルパスなどをそのまま体験できます）。

👉 **[Taski のデモを今すぐ試す（登録不要）](https://taski-app.com/?demo=1&utm_source=zenn&utm_medium=article&utm_campaign=17_supabase_single_active_session)**
