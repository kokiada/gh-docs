# テストコードの作成

## 単体テスト（assertマクロ）

既存の関数のテストを書くとき、Copilotは便利かもしれません。

```c
#include <assert.h>
#include <stdio.h>

// この関数のテストを書く
int is_adult(int age) {
    return age >= 18;
}

// テスト
void test_is_adult() {
```

ここで止まると、Copilotがテストケースを提案してくれるかもしれません。

```c
void test_is_adult() {
    assert(is_adult(18) == 1);
    assert(is_adult(17) == 0);
    assert(is_adult(20) == 1);
    printf("All tests passed!\n");
}
```

## モックの使用

外部関数に依存する関数のテストを書く場合など、モックが必要な場面でもCopilotは役に立つかもしれません。

```c
// 依存する関数のモック宣言
extern int fetch_user_data(int user_id);

// fetch_user_dataをモックする
int mock_fetch_user_data(int user_id) {
    // テスト用のダミーデータを返す
    return 0;
}

#define fetch_user_data mock_fetch_user_data

void test_user_operations() {
```

Copilotがモックの定義を含むテストコードを提案してくれることがあります。

## テストフレームワークの使用

C言語では、Unity、Check、Google Testなど様々なテストフレームワークがあります。

```c
// Unityテストフレームワークの例
void test_calculate_average(void) {
    int numbers[] = {1, 2, 3, 4, 5};
    TEST_ASSERT_EQUAL_FLOAT(3.0f, calculate_average(numbers, 5));
}
```

## 注意

テスト手法はプロジェクトによって大きく異なります（assertマクロ、Unity、Checkなど）。Copilotが提案したコードが、プロジェクトのテスト方式に合わない場合もあるかもしれません。その場合は、プロジェクトの既存のテストを参考に修正してください。
