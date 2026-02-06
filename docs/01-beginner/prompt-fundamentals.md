# プロンプトの基礎

Copilotに意図を伝える方法の一例です。

## コメントで指示する

関数や処理の前に、コメントで何をしたいかを書くと、Copilotが理解しやすくなります。

### 悪い例（曖昧）

```c
// データを処理する
void process(int* data) {
```

### 良い例（具体的）

```c
// ユーザー配列から年齢が18歳以上のユーザーをフィルタリングする
void filter_adult_users(User* users, int count) {
```

## 関数名で意図を伝える

関数名が具体的であれば、Copilotは適切な処理を推測しやすくなります。

```c
double calculate_discounted_price(double original_price, double discount_rate) {
    // 割引後の価格を計算する処理を提案してくれるかもしれません
}
```

## 変数名も大事

```c
// わかりやすい変数名
char* user_names = extract_user_names(users, count);

// 曖昧な変数名
char* result = process(data, n);
```

変数名が具体的だと、Copilotはより適切なコードを提案しやすくなります。

## Before/After

### Before

```c
// TODO: 実装する
void task(int* list, int count) {
```

### After

```c
// 数値配列から偶数のみを抽出し、合計を計算する
int sum_even_numbers(int* numbers, int count) {
```

関数名、変数名、コメントが具体的になるほど、Copilotからの提案の質が上がるかもしれません。ただし、これは一つのアプローチに過ぎません。チームのコーディング規約や個人の好みに合わせて調整してください。
