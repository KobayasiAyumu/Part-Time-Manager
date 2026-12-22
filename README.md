# Part-Time Manager - シフト・給与の概算ツール 💰

アルバイト学生向けに、シフトと給与の見込みを管理するシミュレーターです。
カレンダーUIを一から実装し、直感的な操作で月・年ごとの給与を概算できます。

**👉 [デモサイトはこちら (Demo URL)](https://kobayasiayumu.github.io/Part-Time-Manager/)**

## 💡 開発背景 (Background)
「今月いくら稼げるか」「あといくらで扶養から外れるか」を計算するのが面倒で、年末に慌ててシフト調整する友人が多くいました。
そこで、シフトを入力するだけで勤務日ベースの月・年間の給与見込みを自動計算するツールを開発しました。

## ✨ Features (主な機能)

* **Dynamic Calendar**: JavaScriptで月ごとのカレンダーを動的に生成。月送り機能も実装。
* **Salary Estimate**: 表示中の月・年の給与見込みをリアルタイム集計します。勤務日を基準とした概算で、実際の支給額・支給日とは異なる場合があります。
* **Bulk Entry (一括登録)**: 「毎週月・水」のような固定シフトの人が使いやすいよう、**指定した月の特定曜日にシフトを一括登録する機能**を搭載しました。
* **Data Persistence**: LocalStorageにデータを保存し、リロードしてもシフト状況を保持します。

## 給与見込みについて

税制や社会保険の扶養要件は制度・年齢・所得等によって異なります。本ツールは扶養・税額・社会保険の判定を行いません。
- [国税庁：令和8年度の税制改正](https://www.nta.go.jp/publication/pamph/gensen/2026kaisei.pdf)
- [厚生労働省：健康保険の被扶養者認定](https://www.mhlw.go.jp/web/t_doc?dataId=00tc9250&dataType=1&pageNo=1)

ブラウザの保存キー（`partTimeData` と `lastRate`）は変更していません。既存のシフトを引き続き利用できます。

## 🛠 使用技術 (Tech Stack)

* HTML5
* CSS3 (Grid Layout, Flexbox)
* JavaScript (Vanilla JS)
    * `Date` Object Manipulation (Calendar Logic)
    * Bulk Insert Algorithm
    * LocalStorage API

## 🚀 技術的なこだわり

### 1. 固定シフト一括登録ロジック
UX（ユーザー体験）を向上させるため、ユーザーが選択した曜日（例：月・水）に基づいて、表示中の月の該当する日付全てにデータを書き込むアルゴリズムを実装しました。

```javascript
// 指定月の全日付を走査し、該当する曜日にシフトを一括登録
for(let d=1; d<=daysInMonth; d++) {
    const dateObj = new Date(year, month, d);
    const dayOfWeek = dateObj.getDay(); // 0(Sun) - 6(Sat)

    // 選択された曜日リストに含まれていれば登録
    if(selectedDays.includes(dayOfWeek)) {
        const dateStr = ...; // 日付文字列生成
        shifts[dateStr] = { rate, hours };
    }
}
```
