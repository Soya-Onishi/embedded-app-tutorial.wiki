- [概要](#概要)
- [テストまでの手順](#テストまでの手順)
- [実際に動かしてみる](#実際に動かしてみる)
- [感想](#感想)

# 概要

CppUTestを使ってデスクトップアプリケーションをテストします。

ビルドツールにはCMakeを利用していきます。
また、テスト実行はCMakeに付随するCTestを使います。

# テストまでの手順

テストを実際に動かすまでの手順を記載します。
なおTDDのような開発では先にテストを書いたりしますが、
今回は先にアプリケーションを書いてそれをテストする流れでいきます。

また、ここで紹介しているのはコードの一部分です。
完全なものを見たい方は[こちら](https://github.com/Soya-Onishi/embedded-app-tutorial/tree/main/test_frameworks/cpputest)からご確認ください。

## アプリケーションの作成

アプリケーションは今回は簡単に加算処理を行うものを作ります。
一つは加算オペレータをそのまま使っただけの加算関数、もう一つはオーバーフロー時に上限値を返す関数です。

```
// 普通の加算
uint32_t add(const uint32_t a, const uint32_t b) { return a + b; }

// オーバーフローに対処する加算
uint32_t saturating_add(const uint32_t a, const uint32_t b) {
  const uint32_t result = a + b;

  if (result < a) {
    return 0xFFFFFFFF;
  }

  return result;
}
```

また、ここでは`main()`は書かずにライブラリにします。
そうすれば、CMakeでテスト部分の内容について書くときに
`target_link_libraries`でライブラリを指定するだけで良くなるので楽です。

## テストの作成

次にテストコードを書いていきます。

まず、テストグループを作成する必要があります。
ここで指定したグループ名（今回は`Arithmetic`）は以降のテスト作成の際に使用します。

また、今回は記載していませんが、テストグループの中には`setup()`と`teardown()`を定義できます。
`setup()`は各テストを開始する前の初期化処理などを行いたいときに使用します。
逆に`teardown()`は各テストが終了した後の後処理を行う際に使用します。

```
// テストグループを作成します。
TEST_GROUP(Arithmetic){};
```

次にテストを書いていきます。
`TEST`の1つ目の引数にはテストが属するテストグループ、2つ目の引数にはテストの名前を記載します。

```
// 作成したテストグループの中で行うテストを書いていきます。
TEST(Arithmetic, AddNormalValue) { LONGS_EQUAL(30, add(10, 20)); }
```

試しに日本語でテスト名を書いてみると、ちゃんとビルドできて動きもしたのですが、
本当に大丈夫なのか、挙動が不安定になったりしないかよくわからないのでやめておいたほうがいいかも？
C++11からはunicodeに対応したようなので、それのおかげだとおもいます。

## テストを行うためのファイル作成

テストを作っただけではテストを実際に動かすことはできません。
実際に作成したテストを呼び出す処理が必要になります。

まず、`main()`を作成し、その中でテストを呼び出す関数の呼び出しを行うようにします。

```
int main(int argc, char** argv) {
  return CommandLineTestRunner::RunAllTests(argc, argv);
}
```

また、ヘッダファイルの方で作成したテストグループのインポートを行います。

```
IMPORT_TEST_GROUP(Arithmetic);
```

これでテストを動かすソースコードができました。


## CMakeの設定

ここからはCMakeの設定を書いていきます。
ファイルの追加といった基本的な部分は飛ばして、テストをするためにプラスアルファで必要になる部分について説明します。


まず、プロジェクトのルートディレクトリの`CMakeLists.txt`に以下を記載します。

```
include(FetchContent)
include(CTest)

FetchContent_Declare(CppUTest
    GIT_REPOSITORY https://github.com/cpputest/cpputest.git
    GIT_TAG master
)

FetchContent_MakeAvailable(CppUTest)
```

CppUTestをGitHubから取ってくるためにFetchContentを使用します。
これを使うことでcmakeで`build`ディレクトリを作った時点で必要なファイル群を取得できるようになります。
この`FetchContent_Declare`と`FetchContent_MakeAvailable`でCppUTestが使用できるようになりますが、
CppUTest以外にも`FetchContent_Declare`を使用することがある場合は、すべてDeclareをしてしまってから、
MakeAvailableをしないといけないようです。

また、`CTest`をインクルードして`ctest`コマンドでテスト実行ができるようにしています。

次に`test/src`の`CMakeLists.txt`では

```
# CppUTestのライブラリもリンクする必要があるので忘れずに
target_link_libraries(MainTest
    PRIVATE
        CppUTest
        Arithmetic
)

# ここでテスト機能を有効化し、AllTestsをテストに加える
# COMMANDにMainTestを指定することで、
# ビルドして出来上がった実行可能ファイルを実行してくれるようになる
enable_testing()
add_test(NAME MainTest COMMAND MainTest)
```
`target_link_libraries`で`CppUTest`を追加することを忘れないようにしてください。
当然ですが、シンボルが見つからないということでリンカがエラーを吐きます。

また、どうも`target_include_directories`などで
インクルードディレクトリにCppUTestのものは追加しなくてもよいみたいです。

最後に`enable_testing()`でテストを有効化して、
どのテストを追加したいのか`add_test`で記載します。
ここでは`COMMAND`に記載した内容が`add_executable`で追加したターゲットの名前の場合、
そのターゲットで生成された実行ファイルを参照して実行してくれるようになります。

# 実際に動かしてみる

ここまでで動かせるようになっているはずなので、以下のコマンドで動かしてみます。

```
cmake -B build -S . -G Ninja
ninja -v -C build
ctest --test-dir build
```

動作結果が以下です。

```
Internal ctest changing into directory: /home/soya/Documents/others/embedded-app-tutorial/test_frameworks/cpputest/build
Test project /home/soya/Documents/others/embedded-app-tutorial/test_frameworks/cpputest/build
    Start 1: MainTest
1/1 Test #1: MainTest .........................   Passed    0.00 sec

100% tests passed, 0 tests failed out of 1

Total Test time (real) =   0.00 sec
```

ちゃんと動かせているようです。

# 感想

テストの追加はUnityに比べて簡単に感じますが、
それでも`IMPORT_TEST_GROUP`を使ってテストを登録する作業が生じるので、
ここを忘れてしまいそうだと感じました。

また、今回はデスクトップ上で動作するアプリケーションとしてテストしましたが、
CppUTestを組み込み環境上で動作させるとなると、色々作業をする必要がありそうで大変そうに見えます。

[スタックオーバーフローの回答](https://stackoverflow.com/a/65238678/10890327)では
実機向けには[MinUnit](https://github.com/siu/minunit/tree/master)なるものを使っているそうで、
コードの規模が小さいのでこれを改造して使うのがいいかもしれないなどと思いました。
もしくは出力方法を変えられるUnityを使うか。

いずれにせよ、実機向けに動作させるのはハードを直接触る部分だけで、
アプリケーションのレイヤは実機上ではあまりテストしなくて済むようにする環境づくりが大事なのかなという印象です。