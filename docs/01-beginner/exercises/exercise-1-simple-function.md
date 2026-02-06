# 演習1: 簡単なバリデーション関数

## 目的

Copilotを使って、簡単なバリデーション関数を作成してみましょう。

## 課題

メールアドレスの形式をチェックする関数を作成してください。

### ヒント

1. まず、関数宣言とコメントを書いてみてください
2. Copilotが提案をしたら、それを確認してください
3. 提案されたコードに問題がないか、レビューしてください
4. 必要に応じて修正してください

### 例

```c
// メールアドレスの形式をチェックする関数
#include <stdbool.h>
bool is_valid_email(const char* email) {
```

ここで止まって、Copilotの提案を待ってみてください。

## 解答例（一例）

```c
#include <stdbool.h>
#include <string.h>
#include <ctype.h>

bool is_valid_email(const char* email) {
    if (email == NULL) return false;

    // @記号の検索
    const char* at = strchr(email, '@');
    if (at == NULL || at == email) return false;

    // ドメイン部分のチェック
    const char* dot = strchr(at + 1, '.');
    if (dot == NULL || dot == at + 1) return false;

    // ドメインの最後のドット以降に文字があるか
    if (strlen(dot + 1) == 0) return false;

    return true;
}
```

**注意**: これは一つの解決策に過ぎません。もっと厳密なバリデーションが必要かもしれませんし、プロジェクトによっては別のアプローチが適しているかもしれません。また、この実装がすべてのケースに対応しているわけではありません。

## 次のステップ

関数ができたら、実際にいくつかのメールアドレスでテストしてみてください。

```c
#include <stdio.h>

int main() {
    printf("test@example.com: %s\n", is_valid_email("test@example.com") ? "true" : "false");
    printf("invalid-email: %s\n", is_valid_email("invalid-email") ? "true" : "false");
    printf("@example.com: %s\n", is_valid_email("@example.com") ? "true" : "false");
    return 0;
}
```
