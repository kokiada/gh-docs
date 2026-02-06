# エラーハンドリング

## 戻り値によるエラーチェック

```c
// 文字列を整数に変換してエラーを処理する
int parse_int(const char* str, int* result) {
```

Copilotがエラーチェックの処理を提案してくれることがあります。

```c
int parse_int(const char* str, int* result) {
    if (str == NULL || result == NULL) {
        return -1;  // エラーコード
    }
    char* endptr;
    *result = (int)strtol(str, &endptr, 10);
    if (*endptr != '\0') {
        return -2;  // 変換エラー
    }
    return 0;  // 成功
}
```

## エラーコード列挙

```c
// エラーコードを表す列挙型
typedef enum {
    PARSE_SUCCESS = 0,
    PARSE_ERROR_NULL_POINTER,
    PARSE_ERROR_INVALID_FORMAT
} ParseError;
```

Copilotがエラーコード定義の枠組みを提案してくれるかもしれません。

## errno の使用

```c
#include <errno.h>

// ファイルを読み込んでエラーを処理する
int read_file_contents(const char* filename, char* buffer, size_t size) {
    FILE* file = fopen(filename, "r");
    if (file == NULL) {
        // errnoにエラー原因が設定される
        return -1;
    }
    // 読み込み処理...
    fclose(file);
    return 0;
}
```

## 注意

エラーハンドリングの方針はプロジェクトによって異なります。戻り値でエラーを返すのか、errnoを使うのか、独自のエラーハンドリング機構を持つのか。Copilotの提案がプロジェクトの方針に合わない場合は、修正してください。
