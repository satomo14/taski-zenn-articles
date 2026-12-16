---
title: "【個人開発SaaS】「プッシュ後に本番で気づく」を潰す！GitHub Actions CIにPlaywright E2E・SEO差分・Edge/MCP検証を組み込んだ話"
emoji: "🛡️"
type: "tech"
topics: ["githubactions", "playwright", "vitest", "ci", "個人開発"]
published: true
---

個人開発で Redmine / Backlog 代替のプロジェクト・課題管理 SaaS「[Taski（タスキ）](https://taski-app.com/?utm_source=zenn&utm_medium=article&utm_campaign=19_ci_playwright_e2e_and_seo_checks)」を開発・運用しています。

機能追加のスピードを上げるために Vitest によるユニットテスト（1,200件超）はすでに回していましたが、それでも個人開発特有の **「ユニットテストが通ったのに本番で壊れる」** パターンがいくつか残っていました。

- Vite ビルドは通るのに、実ブラウザで開くと特定のルートやデモ画面で JS 例外が出て真っ白になる
- スマホ幅（390px）の LP で気づかないうちに横スクロールが発生している
- ブログ記事や LP を追加したのに、`sitemap.xml` や `rss.xml`・`vercel.json` の更新を忘れてコミットする
- フロントエンドは通ったのに、同居している Supabase Edge Functions（Deno）や npm 配布の MCP サーバーのビルドが割れている

これらを人の目や気合いで防ぐのをやめ、**GitHub Actions の 1 ジョブで機械的にすべて検証してから本番へ進める CI パイプライン** に拡張しました。本記事ではその設計と、導入時にハマったポイントを共有します。

---

## 1. 全体の CI パイプライン設計

`push` / `pull_request` をトリガーに、軽いチェック（型・Lint）から重いチェック（ビルド・Playwright 実ブラウザテスト）へ順番に流す 1 本道のパイプラインを組んでいます。

```mermaid
flowchart LR
  A["tsc --noEmit (Front)"] --> B["deno check (Edge Functions)"]
  B --> C["MCP Server Build"]
  C --> D["ESLint & Vitest (1200+)"]
  D --> E["Vite Build & Prerender"]
  E --> F["git diff --exit-code (SEO)"]
  F --> G["Playwright E2E (vite preview)"]
```

最初に型チェックやビルドなど原因がわかりやすいステップを置き、後半に実ブラウザ検証を置くことで、**「どこで壊れたか」を最短時間で特定できる構成** にしています。

---

## 2. フロント・Edge Functions・MCP サーバーを 1 ジョブで検証する

Taski のリポジトリには、React（Vite）本体に加えて、Supabase Edge Functions（Deno）と npm パッケージとして配布している MCP サーバー（`packages/taski-mcp`）が同居しています。

フロントエンドのテストだけ回していると、Edge Functions 側の import パス不備や MCP サーバー側の型エラーに気づけないままプッシュしてしまうため、`.github/workflows/ci.yml` にそれぞれのチェックを並べています。

```yaml
      - name: Type check
        run: npx tsc --noEmit

      - name: Setup Deno
        uses: denoland/setup-deno@v2
        with:
          deno-version: v2.5.6

      - name: Edge Functions type check
        run: deno check --config supabase/functions/deno.json supabase/functions/*/index.ts

      - name: MCP Server type check & build
        run: cd packages/taski-mcp && npm ci && npm run build
```

特に MCP サーバーはユーザーが `npx -y taski-mcp-server@latest` で直接実行するため、本体の UI と同じタイミングでビルド検証が通る状態にしておくと安心感が段違いです。

---

## 3. SEO 生成ファイルの更新漏れを `git diff --exit-code` で防ぐ

Vite の SPA でも SEO を効かせるため、ビルド時にブログ記事データから `public/sitemap.xml`・`public/rss.xml`・`vercel.json`（リライト設定）などを生成するスクリプトを回しています。

しかし、記事を追加してビルドスクリプトを実行し忘れたままコミットすると、**「記事はあるのにサイトマップに載っていない」「クローラー向けの静的プリレンダリング対象から漏れている」** という地味な事故が起きます。

そこで `npm run build` の直後に次の 1 行を入れました。

```yaml
      - name: Build
        run: npm run build

      - name: Verify generated SEO files are up to date
        run: git diff --exit-code public/sitemap.xml public/rss.xml vercel.json
```

ビルド時に再生成されたファイルが Git の状態とズレていれば即座に CI が落ちるため、生成物のコミット漏れを 100% 防げます。

---

## 4. Playwright × `vite preview` で実ブラウザスモークテスト

ユニットテスト（jsdom）では「実ブラウザでのレンダリング例外」や「CSS の横はみ出し」までは検知できません。そこで `vite preview` に対して Playwright（Chromium）を走らせるスモークテスト（`e2e/smoke.spec.ts`）を追加しました。

```ts
// playwright.config.ts
export default defineConfig({
  testDir: './e2e',
  retries: process.env.CI ? 1 : 0,
  workers: process.env.CI ? 1 : undefined,
  use: {
    baseURL: 'http://127.0.0.1:4173',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  webServer: {
    command: 'npx vite preview --host 127.0.0.1 --port 4173 --strictPort',
    url: 'http://127.0.0.1:4173',
    reuseExistingServer: !process.env.CI,
  },
});
```

チェックしているのは、開発者が手動で毎回確認しがちな **3つの壊れやすいポイント** です。

### ① 全ページの未捕捉 JS 例外（`pageerror`）監視
公開ページ（`/`・`/pricing`・`/for-business`・`/blog`）を順番に遷移し、1 つでも `pageerror` が飛んだら即失敗にします。

### ② モバイル幅（390×844）の横スクロール崩れ検知
LP にセクションを追加したとき、テーブルや見出しが画面幅を突き抜けてスマホで横にグラグラすることがあります。これを数値でガードします。

```ts
await page.setViewportSize({ width: 390, height: 844 });
await page.goto('/');
const overflow = await page.evaluate(
  () => document.documentElement.scrollWidth - window.innerWidth
);
expect(overflow).toBeLessThanOrEqual(4);
```

### ③ 1 秒デモ（`?demo=1`）のタブ切替・チケット詳細表示
登録不要で触れるデモ画面を開き、「ボード → ガント → チケット一覧」の切替と、チケット詳細モーダルのオープンまでを自動操作します。

---

## 5. 導入時に実際にハマった 3 つの落とし穴

最初から一発でグリーンになったわけではなく、CI 上でしか起きない挙動にいくつか遭遇しました。

### 落とし穴 1：初回クイックツアーモーダルが操作をブロックする
`/?demo=1` を開くと、初回訪問ユーザー向けのクイックツアーモーダルが画面中央に表示されます。Playwright でそのままタブボタンをクリックしようとすると、オーバーレイに阻まれてタイムアウトしました。

そこで、モーダルが出ている場合だけ「スキップして閉じる」を押して進む処理を入れています。

```ts
const skipTourBtn = page.getByTitle('スキップして閉じる');
try {
  await skipTourBtn.waitFor({ state: 'visible', timeout: 2500 });
  await skipTourBtn.click();
} catch {
  // 表示されない場合はそのまま続行
}
```

### 落とし穴 2：UI コンポーネントのリファクタリングで静的セキュリティテストが落ちる
Taski には権限チェックの漏れを防ぐため、ソースコード文字列に対して「`canManageRoles(effectiveUser)` の直下に共有ボタンがあるか」を検査するセキュリティテストがあります。UI を整理してコンポーネントを少し動かしただけでこれに引っかかり、**「テストが本当にセキュリティ境界を守ってくれている」** ことを実感しました。

### 落とし穴 3：失敗時の原因調査用に Artifact を残す
CI 上で落ちたとき、ログだけでは画面の状態がわかりません。失敗時のみ `playwright-report/` と `test-results/`（スクリーンショット・トレース）を 7 日間保存するようにしました。また、`timeout-minutes: 15` と `concurrency`（同一ブランチの後続 push で古い実行をキャンセル）を入れて、ランナーの無駄な待機を防いでいます。

```yaml
      - name: Upload Playwright report on failure
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: |
            playwright-report/
            test-results/
          retention-days: 7
```

---

## まとめ：個人開発こそ「壊れ方を自動化」して開発速度を守る

個人開発では QA チームがいないぶん、**「デプロイした後に自分で踏む事故」をどれだけ CI に逃がせるか** が精神的な余裕と開発スピードに直結します。

- ユニットテスト（Vitest）でロジック・権限境界・データ変換を守る
- `deno check` と MCP ビルドでモノレポ周辺の割れを防ぐ
- `git diff --exit-code` で SEO 生成物の更新忘れを防ぐ
- Playwright × `vite preview` で実ブラウザの描画・モバイル幅・デモ動線を守る

これらがすべて 1 回の push で自動検証されるようになり、安心して機能を出し続けられるようになりました。

---

この記事で紹介した CI パイプラインで毎日品質を守っている **Taski（タスキ）** の **「登録不要の 1 秒デモ」**（リアルタイムカンバン・ガントチャート・チケット詳細）は、以下のリンクからそのままお試しいただけます！

👉 **[Taski の 1 秒デモを実際に触ってみる（登録不要）](https://taski-app.com/?demo=1&utm_source=zenn&utm_medium=article&utm_campaign=19_ci_playwright_e2e_and_seo_checks)**
