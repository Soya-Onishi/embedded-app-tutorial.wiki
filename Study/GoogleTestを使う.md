- [概要](#概要)
- [テストまでの手順](#テストまでの手順)
- [つまずいたこと](#つまずいたこと)

# 概要

GoogleTestで簡単なテストを書いていきます。
また、ビルドツールにはCMakeを使い、テストはCTest経由で行っていきます。

ソースコードは[こちら](https://github.com/Soya-Onishi/embedded-app-tutorial/tree/main/test_frameworks/googletest)

# テストまでの手順

今回は整数を入れられるスタックを作りたいと思います。
というのも、今回はCppUTestのときは使用しなかった`SetUp`や`TearDown`を活用できるようなテストを作りたいと思ったからです。

また、今回もTDDなどの手法は使わず、先にアプリケーションを作成してその後にテストを書くようにしていきます。

## アプリケーションの作成

簡単なスタックのプログラムを作ります。
指定された長さのスタックを生成し、スタックやポップといった基本的な操作をサポートします。
また、空き容量が0のときにプッシュしたり、要素数が0のときにポップしたらエラーになるようなものを作っていきます。

<details><summary>スタックのソースコード</summary><div>

```c
#include "stack.h"

#include <stdint.h>
#include <stdlib.h>

struct my_stack_t {
  uint32_t *buf;
  uint32_t size;
  uint32_t len;
};

my_stack_t *new_stack(const uint32_t size) {
  if (size == 0) {
    return NULL;
  }

  uint32_t *buf = (uint32_t *)malloc(sizeof(uint32_t) * size);
  my_stack_t *stack = (my_stack_t *)malloc(sizeof(my_stack_t));
  stack->buf = buf;
  stack->size = size;
  stack->len = 0;

  return stack;
}

uint32_t stack_size(const my_stack_t *const stack) { return stack->size; }

uint32_t stack_len(const my_stack_t *const stack) { return stack->len; }

uint8_t free_stack(my_stack_t *const stack) {
  if (stack->size == 0) {
    return 0;
  }

  free(stack->buf);
  stack->len = 0;
  stack->size = 0;

  return 1;
}

uint8_t stack_push(my_stack_t *const stack, const uint32_t elem) {
  if (stack->len >= stack->size) {
    return 0;
  }

  stack->buf[stack->len] = elem;
  stack->len++;

  return 1;
}

uint8_t stack_pop(my_stack_t *const stack, uint32_t *const elem) {
  if (stack->len == 0) {
    return 0;
  }

  *elem = stack->buf[stack->len - 1];
  stack->len--;

  return 1;
}
```　
</div></details>

## テストを作成する

### 共通の前処理や後処理がないテスト

前処理や後処理がないテストをまず書いていきます。
スタックの生成と開放の2つの関数のテストを書きますが、
ここでは生成する関数のテストをピックアップします。

```cpp
TEST(StackFundamental, StackInitialize) {
  my_stack_t* stack = new_stack(16);
  EXPECT_EQ(16, stack_size(stack));
  EXPECT_EQ(0, stack_len(stack));

  // 異なるサイズを与えたとき、そのサイズのスタックができるかの確認
  my_stack_t* stack_another = new_stack(32);
  EXPECT_EQ(32, stack_size(stack_another));
  EXPECT_EQ(0, stack_len(stack_another));

  free_stack(stack);
  free_stack(stack_another);
};
```

テストは`TEST(<Group Name>, <Test Name>)`で定義できます。
`<Group Name>`にテストのグループ、`<Test Name>`にそのテストの名前を指定します。
基本的にはCppUTestの考え方と同じで、グループの中に複数のテストが存在するイメージだと考えています。

この`TEST`はマクロですが、
これが上の例を引用すると`StackFundamental_StackInitialize_Test`というクラス定義に展開されるので、
テスト名が他のグループのテスト名と被ったりしないかを気にする必要はないと思います。

CppUTestとは違い、数値などの比較には`EXPECT_EQ`を主に使用します
（文字列については`EXPECT_STREQ`というものがあるようです）。

### 共通の前処理や後処理があるテスト

[共通の前処理や後処理がないテスト]にて、スタックの確保や開放の動作を保証できるようになりました。
次にスタックの操作をテストしていきます。

当然、スタックの操作はスタックがないとできないので、すべてのテストでスタックの確保や開放は必要になります。
そのため、ここは共通の処理としてまとめてしまいたいです。
GoogleTestではCppUTestとは違い、特定のグループに属するテストの前処理や後処理を登録したい場合は、
クラスの定義を行う必要があります。GoogleTestではこれをフィクスチャと呼んでいます。

```cpp
class StackTest : public testing::Test {
 protected:
  StackTest() { this->stack = nullptr; }
  ~StackTest() override {}

  void SetUp() override { this->stack = new_stack(16); }

  void TearDown() override { free_stack(this->stack); }

  my_stack_t* stack;
};

```

処理の流れはテストごとにコンストラクタ→`SetUp`→テスト→`TearDown`→デストラクタとなります。
同じインスタンスをテスト間で共有したりはしないので、次のテストのための後処理を〜などは考える必要はないです。

ここでは`SetUp`でスタックの確保、`TearDown`でスタックの開放を行っています。
また、各テストで使えるようにするために、スタックはクラスのフィールドとして定義しておきます。

テストを書いていきます。フィクスチャを使ったテストを書く場合は`TEST`の代わりに`TEST_F`を使用します。

```cpp
// スタックに要素をプッシュすると要素数が増加する
TEST_F(StackTest, PushElement) {
  stack_push(stack, 10);
  ASSERT_EQ(1, stack_len(stack));

  stack_push(stack, 20);
  ASSERT_EQ(2, stack_len(stack));
};
```

`TEST_F(<Fixture Name>, <Test Name>)`でテストが記述できますが、
`<Fixture Name>`には先程定義したクラスの名前、`<Test Name>`の方は`TEST`のときと変わらずテスト名です。

テストの中で`stack`を宣言していないのに使えています。
これは`TEST_F`はマクロ展開されると`class StackTest_PushElement_Test : public StackTest`と
定義したフィクスチャを継承したクラス定義になるためです。
そのため、継承元で定義していた`stack`フィールドも使えるというわけです。
試しに`stack`フィールドをprivateにすると、それはprivateなフィールドだから参照できないというコンパイルエラーが出てきます。

```
/home/soya/Documents/others/embedded-app-tutorial/test_frameworks/googletest/test/src/test_stack.cpp:50:14: error: ‘my_stack_t* StackTest::stack’ is private within this context
   50 |   stack_push(stack, 10);
```

## CMakeの設定をする

特にCppUTestから大きく変わるところはありません。
`FetchContent`でダウンロードするものや`target_link_libraries`で指定するものが
GoogleTestのそれに変わるだけです。

```
FetchContent_Declare(GoogleTest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG main
)

FetchContent_MakeAvailable(GoogleTest)
```

```
target_link_libraries(TestMain
    PRIVATE
        gtest
        Stack
)
```

## テストを実行する

こちらはCppUTestのときと全く変わりません。

```
cmake -B build -S . -G Ninja
ninja -C build
ctest --test-dir build
```

```
Internal ctest changing into directory: /home/soya/Documents/others/embedded-app-tutorial/test_frameworks/googletest/build
Test project /home/soya/Documents/others/embedded-app-tutorial/test_frameworks/googletest/build
    Start 1: TestMain
1/1 Test #1: TestMain .........................   Passed    0.00 sec

100% tests passed, 0 tests failed out of 1

Total Test time (real) =   0.00 sec
```

# つまずいたこと

## __cplusplusコンパイルスイッチとextern "C"をつかってない

GoogleTestだからというわけではないですが、
CとC++を混在させる場合につまずいた点。

Cファイル向けに紐付いたヘッダファイルの中に以下のような
コンパイルスイッチと`extern "C"`をつけていないと、C++ソースコードからCの関数を参照したとき
コンパイルエラーになります。

```
#ifdef __cplusplus
extern "C" {
#endif

/**
* ここにCで定義した関数のプロトタイプ宣言などを書く
*/

#ifdef __cplusplus
}
#endif
```

理由は単純で、C++側で関数を参照したときはその関数がCで定義されたという情報がないと、
関数の名前がマングリングされた状態になるからだと思います。
以下は、上記の2つをつけたときとつけなかったときのC++のオブジェクトファイルです。

```
0000000000000000         *UND*	0000000000000000 new_stack
0000000000000000         *UND*	0000000000000000 stack_size
0000000000000000         *UND*	0000000000000000 stack_len
0000000000000000         *UND*	0000000000000000 free_stack
```

```
0000000000000000         *UND*	0000000000000000 _Z9new_stackj
0000000000000000         *UND*	0000000000000000 _Z10stack_sizePK10my_stack_t
0000000000000000         *UND*	0000000000000000 _Z9stack_lenPK10my_stack_t
0000000000000000         *UND*	0000000000000000 _Z10free_stackP10my_stack_t
```

こんな感じで、例えばコード上では`new_stack`の関数呼び出しを書いていても、
オブジェクトファイルでは`_Z9new_stackj`のシンボルを呼び出していることになり、
そんな名前の関数は当然ないのでリンクが失敗してしまいます。

```
/usr/bin/ld: test/src/CMakeFiles/TestMain.dir/test_stack.cpp.o: in function `StackFundamental_StackInitialize_Test::TestBody()':
test_stack.cpp:(.text+0x26): undefined reference to `new_stack(unsigned int)'
/usr/bin/ld: test_stack.cpp:(.text+0x36): undefined reference to `stack_size(my_stack_t const*)'
/usr/bin/ld: test_stack.cpp:(.text+0xf6): undefined reference to `stack_len(my_stack_t const*)'
/usr/bin/ld: test_stack.cpp:(.text+0x1b4): undefined reference to `new_stack(unsigned int)'
/usr/bin/ld: test_stack.cpp:(.text+0x1c4): undefined reference to `stack_size(my_stack_t const*)'
/usr/bin/ld: test_stack.cpp:(.text+0x284): undefined reference to `free_stack(my_stack_t*)'
/usr/bin/ld: test_stack.cpp:(.text+0x290): undefined reference to `free_stack(my_stack_t*)'
```

重要なのは`extern "C"`のほうで、これによって上記のようなマングリングをなくしてくれます。
なぜ`__cplusplus`が必要なのかというと、
C言語では`extern "C"`のような記述は使えないので
`__cplusplus`のコンパイルスイッチでC++のコンパイル時のみ有効というふうにしているわけです。
