# ドキュメントコメント

## Doxygenスタイルのコメント

```c
// 与えられた数値の配列から平均値を計算する関数
/**
 *
 */
double calculate_average(const int* numbers, int count) {
```

このように、関数の上に`/**`と書いて改行すると、CopilotがDoxygenスタイルのテンプレートを提案してくれるかもしれません。

```c
/**
 * @brief 数値配列の平均値を計算する
 *
 * @param numbers 数値配列へのポインタ
 * @param count 配列の要素数
 * @return double 計算された平均値
 */
double calculate_average(const int* numbers, int count) {
```

## 単純なコメントスタイル

```c
// 与えられた数値の配列から平均値を計算する
// numbers: 数値配列へのポインタ
// count: 配列の要素数
// 戻り値: 計算された平均値
double calculate_average(const int* numbers, int count) {
```

Copilotは異なるコメントスタイルも理解しています。

## 注意

ドキュメントのスタイルはチームによって異なります。Doxygenスタイルを使うチームもあれば、簡潔なコメントのみのチームもあります。Copilotの提案に従わず、チームのスタイルを優先してください。
