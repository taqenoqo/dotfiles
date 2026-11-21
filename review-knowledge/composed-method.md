# 関数の本体は、同じ抽象度の手順でそろえる (composed method)

## 指摘すること

メソッドや関数の本体で、ほかの行が名前の付いた手順を呼んでいるのに、一部だけ具体的な処理 (条件式、if と throw、try/catch、データの組み立て) が書かれていたら指摘する。その部分に名前を付けて、述語や手順として抽出するよう求める。公開か非公開かは問わない。

あわせて、次のものも指摘する。

- 抽出の単位が、呼ぶ側の手順ではなく、使っている外部 API の単位になっている (コマンドの組み立てと送信を、別々に抽出するなど)。呼ぶ側から見て 1 つの手順なら、1 つにまとめるよう求める。
- 抽出したあとに、1 か所からしか呼ばれず、別のメソッドを呼ぶだけになった中継のメソッド。インライン化するよう求める。
- 抽出した手順が、呼ぶ側より前に置かれている。上から読んだとき、手順の列から各手順の詳細へと読み進められるよう、呼ばれる順に後ろへ置くよう求める。

## 理由

本体が同じ抽象度の手順の列になっていれば、擬似コードのように読め、何をするかが一目で分かる。抽出の基準は、大きさではなく抽象度のずれである。1 文だけでも、ほかの行より具体的なら抽出する (Kent Beck の Composed Method)。

## 例

反している例:

```ts
async exportReport(id: string) {
  const report = await this.reports.find(id);
  if (report.rows.length === 0 || report.status !== "closed") {
    throw new NotReadyError(id);
  }
  const csv = this.toCsv(report);
  await this.storage.put(`${id}.csv`, csv);
}
```

沿っている例:

```ts
async exportReport(id: string) {
  const report = await this.reports.find(id);
  this.ensureReady(report);
  const csv = this.toCsv(report);
  await this.storage.put(`${id}.csv`, csv);
}
```

反している例: メールを送る手順を、`buildSendCommand()` と `send(command)` に分けて本体に並べる。

沿っている例: 呼ぶ側から見れば 1 つの手順なので、`sendMail(message)` にまとめる。

## 当てはまらない場合

- 抽出した手順の中を、外部 API の単位でさらに分けること。
- 数行のオブジェクトの組み立てで、本体のほかの行と抽象度がずれていないもの。

## 出所

2026-11-18、Web API の実装のレビューで、次の指摘を受けた。

- 「この部分だけちょっと具体的じゃない? composed method 的にどう思う?」「これだけデカいと 1 ステートメントでも抽出したほうがいい?」と繰り返し問われ、抽象度のずれを抽出させられた。
- 外部 SDK の単位で 2 つに抽出したものは、「まとめて抽出しちゃうんじゃ駄目だったの?」と 1 つにまとめさせられた。
- 抽出のあとに残った中継のメソッドは、「要らなくなったのでは?」とインライン化させられた。
- 手順は、クラスの後半の private メソッドに置くよう求められた。
