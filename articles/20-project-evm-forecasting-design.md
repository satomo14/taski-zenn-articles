---
title: "【個人開発SaaS】「このペースだと何日遅れる？」をチケットの予定・実績工数だけで算出する簡易EVMレポート設計"
emoji: "📈"
type: "tech"
topics: ["typescript", "react", "個人開発", "プロジェクト管理", "設計"]
published: true
---

個人開発で Redmine / Backlog 代替のプロジェクト・課題管理 SaaS「[Taski（タスキ）](https://taski-app.com/?utm_source=zenn&utm_medium=article&utm_campaign=20_project_evm_forecasting_design)」を開発・運用しています。

プロジェクト管理ツールを使っていて、PM やリーダーから一番よく聞かれるのは「今何％終わっていますか？」ではなく、次の 2 つです。

- **「今のペースだと、最終的に何時間（何日）オーバーして着地しそうか？」**
- **「どのチケットが原因で全体のペースが崩れているのか？」**

これを定量的に答える手法として **EVM（Earned Value Management：出来高管理）** がありますが、従来の EVM ツールは「人月単価やコスト予算の事前登録」が必要で、日々の開発チケット運用には重すぎるという問題がありました。

そこで Taski では、**普段入力している「予定工数・実績工数・開始日・期日・チェックリスト」だけ** を使って SPI / CPI / 着地予測（EAC・予測終了日）を自動算出する「簡易 EVM レポート」を TypeScript の純粋関数として実装しました。

![Taski プロジェクト予実・着地予測レポート（簡易EVM）](https://taski-app.com/changelog/2026-12-21-project-evm-report.png)

本記事では、重厚なコスト設定なしで実用的な EVM を成立させるためのデータ設計と、実務データ特有の「罠（予定工数漏れなど）」へのガード設計を共有します。

---

## 1. 全体の計算パイプライン：金額ではなく「時間（h）」を共通単位にする

開発チームのチケットには「金額」は入っていませんが、多くの場合 **「予定工数（`estimated_hours`）」と「実績工数（`actual_hours`）」** は入っています。これをそのまま EVM の単位に読み替えます。

```mermaid
flowchart LR
  T["チケット配列\n(予定h / 実績h / 日付 / チェックリスト)"] --> PV["PV (計画出来高)\n開始〜期日の日割り按分"]
  T --> EV["EV (完了出来高)\n完了=100% / 未完了=チェックリスト比率"]
  T --> AC["AC (実績工数)\nactual_hours の合算"]
  PV --> IDX["指標算出\nSPI = EV / PV\nCPI = EV / AC"]
  EV --> IDX
  AC --> IDX
  IDX --> EAC["着地予測\nEAC = BAC / CPI\n予測遅延日数算出"]
```

「1時間 = 1ポイント」として扱うことで、単価マスタの設定画面を作らずに、チケットを起票した瞬間からグラフが動き出します。

---

## 2. 「完了か未完了か」だけにしない：PV と EV の滑らかな算出

チケット単位で PV（計画出来高）と EV（完了出来高）を素朴に「期日を超えたら 100%」「完了したら 100%」にしてしまうと、期間の長い親タスクや重たい実装タスクでグラフが階段状にしか動かず、早期の遅延検知ができません。

Taski では `src/lib/projectEvm.ts` で次のように按分計算しています。

### PV（計画出来高）：開始日〜期日の日割り按分

`start_date` と `due_date` の両方があるチケットは、基準日（`asOfDay`）までに経過した日数割合で計画出来高を積み上げます。`due_date` のみの場合は期日到達で一括計上します。

```ts
function computeTicketPlannedValue(ticket: Ticket, asOfDay: Date): number {
  const est = ticket.estimated_hours;
  if (est == null || est <= 0) return 0;

  const start = parseDateOnly(ticket.start_date);
  const due = parseDateOnly(ticket.due_date);

  if (start && due && start.getTime() <= due.getTime()) {
    if (asOfDay.getTime() < start.getTime()) return 0;
    if (asOfDay.getTime() >= due.getTime()) return est;
    const totalDays = diffDays(start, due) + 1;
    const elapsedDays = diffDays(start, asOfDay) + 1;
    return est * (elapsedDays / totalDays);
  }

  if (due) {
    return asOfDay.getTime() >= due.getTime() ? est : 0;
  }

  return 0;
}
```

### EV（完了出来高）：チェックリスト進捗の反映

完了ステータスであれば予定工数の 100% を計上し、進行中の場合でもチェックリストが設定されていれば完了割合で部分計上します。

```ts
function computeTicketEarnedValue(ticket: Ticket, statuses: ProjectStatus[]): number {
  const est = ticket.estimated_hours;
  if (est == null || est <= 0) return 0;

  if (isClosedStatusKey(statuses, ticket.status)) {
    return est;
  }

  const checklist = ticket.checklist;
  if (Array.isArray(checklist) && checklist.length > 0) {
    const doneCount = checklist.filter((item) => item.completed).length;
    return est * (doneCount / checklist.length);
  }

  return 0;
}
```

---

## 3. 実務データでハマる「2つのノイズ」をガードする

きれいなテストデータではなく実際の現場データを食わせると、EVM の数値が極端に壊れるケースが 2 つありました。

### 罠 1：予定工数ゼロのチケットに実績時間だけ積まれる

割り込みタスクなどで `estimated_hours` が未設定のまま `actual_hours` だけ記録されると、**AC（分母）だけが増えて EV（分子）が増えない** ため、CPI が実態以上に悪化します。

Taski では計算を止めない代わりに、`unestimatedActualCount` と `unestimatedActualHours` を別集計し、レポート上部に **「予定工数が未設定のチケットに実績工数が計上されています」** という警告アラートを明示表示するようにしました。

### 罠 2：初期案件で予定工数がまだゼロのときに「危険」扱いになる

新規プロジェクトで `BAC`（計画総工数）が `0` のときに `insufficient_data` 状態を返さず計算すると、UI が「異常値」のように見えてしまいます。`bacRaw === 0` は明確にデータ不足ステータスとして切り分け、入力ガイドを出す設計にしました。

### 罠 3：SPI が極端に小さいときの着地日爆発

プロジェクト序盤で `SPI = 0.05` のような値が出ると、`remainingDays * (1 / spiRaw - 1)` が数千日（数年後）に跳ね上がります。UI 上の異常表示を防ぐため、予測遅延日数は最大 `365` 日で上限（キャップ）をかけています。

```ts
if (plannedEndDay && evRaw < bacRaw && spiRaw != null && spiRaw > 0 && spiRaw < 1) {
  const remainingDays = Math.max(1, diffDays(asOfDay, plannedEndDay));
  projectedDelayDays = Math.min(365, Math.round(remainingDays * (1 / spiRaw - 1)));
  const projectedDay = new Date(plannedEndDay.getTime() + projectedDelayDays * MS_PER_DAY);
  projectedEndDate = formatDateOnly(projectedDay);
}
```

---

## まとめ

- **単価設定ゼロの簡易 EVM**: チケットの `estimated_hours` と `actual_hours` だけで SPI / CPI / EAC / 予測着地日まで一気通貫で算出できる
- **日割り PV ＋ チェックリスト按分 EV**: 完了前でも進捗と計画の乖離が滑らかに見える
- **実務ノイズへのガード**: 予定未設定チケットの警告や遅延日数のキャップにより、現場データでも破綻しないレポートになる

---

### Taski の簡易 EVM レポートを実際に触ってみる

この記事で紹介した **「プロジェクト予実・着地予測レポート（簡易 EVM）」** は、**Taski のデモ画面（登録不要・1秒で起動）** の「分析」タブから実際のグラフとアラート表示を体験できます。

👉 **[Taski のデモ画面を今すぐ試す（登録不要）](https://taski-app.com/?demo=1&utm_source=zenn&utm_medium=article&utm_campaign=20_project_evm_forecasting_design)**
