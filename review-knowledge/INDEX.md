# レビューの知識

- [同じ階層のディレクトリは分類軸を揃える](directory-same-axis.md) — ディレクトリやモジュールの構成をレビューするとき
- [ディレクトリは技術名ではなく扱う対象で名付ける](name-by-subject-not-technology.md) — ディレクトリやモジュールの名前をレビューするとき
- [テストしにくい部品にロジックを持たせない (Humble Object)](humble-object.md) — ブラウザ・DB・画面など外部に触れる部品と、そのテストをレビューするとき
- [テストは RSpec 流の階層で書く](rspec-style-test-hierarchy.md) — describe / it で書くテストの、階層、並び順、名前をレビューするとき
- [独自のやり方より一般的なやり方に従う](prefer-common-practice.md) — 言語の書き方や、ツールの使い方・設定・ビルドの構成をレビューするとき
- [設定ファイルに既定値と同じ値を書かない](omit-default-config-values.md) — tsconfig などの設定ファイルをレビューするとき
- [TypeScript のテストには Vitest を使う](vitest-for-typescript-tests.md) — TypeScript のプロジェクトのテスト環境をレビューするとき
- [依存はコンストラクタで注入する](constructor-injection.md) — use case やサービスなど、差し替える依存を持つ処理をレビューするとき
- [DI のコンポジションルートは 1 か所で平らに組み立てる](di-composition-root.md) — 部品を組み立てる入口 (main など) や、依存や設定値を自分で用意している部品をレビューするとき
- [共有のコードを、1 つの機能の都合で変えない](shared-code-not-for-one-feature.md) — 基底クラスやユーティリティなど、ほかの機能も使う部品を変える差分や、重複をまとめる差分をレビューするとき
- [関数の本体は、同じ抽象度の手順でそろえる (composed method)](composed-method.md) — メソッドや関数の本体をレビューするとき
- [外部サービスの詳細は、機能専用のアダプタに閉じ込める](feature-adapter-for-external-service.md) — use case やサービスが、LLM や外部 API を使う処理をレビューするとき
- [仕様に根拠のない検証で弾かない](no-unfounded-validation.md) — 入力や出力を検証して弾く処理 (バリデーション、上限、日付の比較) をレビューするとき
- [識別子は層に合った語で名付け、改名は全体に反映する](layer-appropriate-naming.md) — 識別子の名前や、改名を含む差分をレビューするとき
- [記号の組み合わせや、作り込んだヘルパーで書かない](avoid-puzzle-style.md) — 文字列や配列の組み立て、汎用ヘルパー、パラメータ化したテストをレビューするとき
- [型アサーション (as) を避ける](avoid-type-assertion.md) — TypeScript のコードとテストをレビューするとき
- [コードから分かることを、コメントや文書に重ねて書かない](no-redundant-comments-and-docs.md) — コメントや、実装と並べて置かれた設計書をレビューするとき
- [テストの範囲を、対象の仕様にそろえる](test-only-specified-behavior.md) — テストケースの過不足をレビューするとき
