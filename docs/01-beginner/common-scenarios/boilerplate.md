# ボイラープレートコードの生成

## 構造体定義

```c
// ユーザーを表す構造体
typedef struct {
    int id;
    char name[256];
    char email[256];
} User;

// ユーザーを作成する関数
User create_user(int id, const char* name, const char* email) {
    // ここで止めると、初期化処理を提案してくれるかもしれません
```

## 関数ポインタテーブル

```c
// 操作を表す関数ポインタテーブル
typedef struct {
    void (*init)(void);
    int (*process)(int input);
    void (*cleanup)(void);
} Operations;

// 操作を登録する関数
void register_operations(Operations* ops) {
```

このように、コメントで何をしたいかを書いておくと、Copilotが適切な実装を提案してくれることがあります。

## 比較関数

```c
// qsort用の整数比較関数
int compare_ints(const void* a, const void* b) {
```

Copilotは標準ライブラリのコールバック関数の構造も理解しています。比較関数の枠組みを提案してくれるかもしれません。

## 注意

プロジェクトごとにコーディング規約が異なります。Copilotが提案したコードが、チームのスタイルに合わない場合もあるかもしれません。その場合は、規約に合わせて修正してください。
