# Python by Tests

**Python by Tests** は、Python の言語仕様・標準ライブラリ・実行時の挙動を、短い Source と Test から理解するための実行可能ドキュメント教材です。

一般的な Python 入門や文法リファレンスを目指すのではなく、**コードを実際に動かしてテストすることで理解が一段深くなる挙動**を扱います。

> **注記（2026-12）**: 本リポジトリは**実験的な実装**であり、Java / Go / TypeScript の by-tests シリーズの正式な姉妹版ではありません。テーマ数・内容の正確性・保守体制は他言語版より劣る可能性があります。正式な教材は各言語版を参照してください。

主な対象は次の3種類です。

- **Pitfall**: 間違えやすい、直感と結果がずれやすい挙動
- **Behavior**: 言語仕様や標準ライブラリの重要な実行時挙動
- **Concept**: Python の重要概念をテスト結果から理解できる題材

教材追加・実装時の詳細な方針は [`docs/EXPANSION_GUIDE.md`](./docs/EXPANSION_GUIDE.md) を参照してください。

公開サイト: [tonbiattack.github.io/python-by-tests](https://tonbiattack.github.io/python-by-tests/)

## 学習の入口

まずは [Learning Path](./LEARNING_PATH.md) の順に、各記事の Source と pytest を並べて読みます。現在はPythonで特に誤解されやすいPriority Aの16題材を扱っています。

## 他言語版（参考）

正式な by-tests シリーズは次の3つです。

- [Java by Tests](https://tonbiattack.github.io/java-by-tests/) ([GitHub](https://github.com/tonbiattack/java-by-tests))
- [Go by Tests](https://tonbiattack.github.io/go-by-tests/) ([GitHub](https://github.com/tonbiattack/go-by-tests))
- [TypeScript by Tests](https://tonbiattack.github.io/typescript-by-tests/) ([GitHub](https://github.com/tonbiattack/typescript-by-tests))
