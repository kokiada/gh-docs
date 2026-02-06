# 演習2: リファクタリング

## 目的

既存のコードをCopilotを使ってリファクタリングしてみましょう。

## 課題

以下のコードは動作しますが、少し冗長です。Copilotを使ってリファクタリングしてみてください。

```c
double get_discounted_price(double price, int is_premium_member) {
    double discount;
    if (is_premium_member) {
        discount = 0.2;
    } else {
        discount = 0.1;
    }
    return price * (1.0 - discount);
}
```

### ヒント

1. 関数の上に「この関数をリファクタリングして」とコメントしてみてください
2. Copilotが提案をしたら、それが本当に改善されているか確認してください
3. 複数の候補がある場合は、比較してみてください

## 解答例（一例）

```c
double get_discounted_price(double price, int is_premium_member) {
    double discount = is_premium_member ? 0.2 : 0.1;
    return price * (1.0 - discount);
}
```

**注意**: これは一つの解決策に過ぎません。三項演算子を使わない、というチームもあるかもしれません。あるいは、もっと根本的な設計変更が必要かもしれません。「これが正解」というわけではありません。

## 考えてみる

- リファクタリング後のコードは読みやすくなりましたか？
- パフォーマンスは改善されましたか？
- チームメンバーがこのコードを理解しやすいですか？

Copilotの提案が常に良いとは限りません。最終的に採用するかどうかは、あなたが判断してください。
