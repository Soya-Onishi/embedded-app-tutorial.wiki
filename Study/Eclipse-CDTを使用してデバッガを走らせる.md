# 目次 <!-- omit in toc -->

- [Interfaceの記事に沿ったやりかた](#interfaceの記事に沿ったやりかた)
- [Eclipse CDTのSTM32F4テンプレートを使ったやりかた](#eclipse-cdtのstm32f4テンプレートを使ったやりかた)

# Interfaceの記事に沿ったやりかた

**うまく動かなかった（ライブラリ不足によるコンパイルエラー）**

Interface 2022年7月号の第3部第1章で紹介されているQEMUを利用した開発を実際に試してみる。
記事の筆者はWindows環境で作業していたので、Linux環境で動かす場合にどうなるのか不明。

## 概要 

### 環境構築

インストールは書いてあるとおりに行えばいい。

EclipseのためにJavaについてインストールしろと記載があったのでインストールしたが、
Eclipse側はJavaはインストールしなくてもいいよと書いてあったので、不要だったかもしれない。

### Eclipseの設定

Eclipse起動後、プロジェクトの作成までは記事のとおり進められる。

Debug設定にて、GDB Qemu Debuggingという項目がなく、
代わりにGDB Qemu **arm** DebuggingとGDB Qemu **aarch64** Debuggingの2種類があった。
とりあえず**arm**の方だけ、記事のとおりに設定した。

### ビルド

ビルドすると大量のエラーが出てくる。
見ると、標準ライブラリ系の関数が定義されていない感じのエラーだった。

確かになにもライブラリ関連は入れていない。
プロジェクトの作成時に必要なものは自動生成してくれるものだと思っていたが作ってくれていないらしい。

記事は特にそういった記載はなく、普通に動かせているので一旦切り上げ。

# Eclipse CDTのSTM32F4テンプレートを使ったやりかた

**デバッガを動かしてSemihostingを使った標準出力ができているところまでは確認済み**

Interfaceの記事に沿ったやり方の環境構築が済んだ前提。

Eclipse CDTにSTM32F4向けのプロジェクトテンプレートがあるので、それを使ってデバッガを動かしてみる。

## プロジェクトの作成

Eclipseの`File` > `New` > `Project` > `C/C++ Project`でプロジェクト作成画面へ。

`C++ Managed Project` > `STM32F4xx C/C++ Project`を選択。
ToolChainは`Arm Cross GCC`が選択されていることを確認(※1)してプロジェクト名を記入して次へ。

あとは設定不要で、最後にFinishを押してプロジェクト作成。

## newlibの修正

そのままビルドするとコンパイルエラーが発生する。

```
'abort' was not declared in this scope; did you mean 'std::abort'?	cxx.cpp	/STM32F4Debug/system/src/newlib	line 51	C/C++ Problem
'abort' was not declared in this scope; did you mean 'std::abort'?	cxx.cpp	/STM32F4Debug/system/src/newlib	line 67	C/C++ Problem
make: *** [system/src/newlib/subdir.mk:46: system/src/newlib/cxx.o] Error 1	STM32F4Debug		 	C/C++ Problem
```

`system/src/newlib/cxx.cpp`を開いて、以下のように修正する

```diff
51c51
-     abort();
---
+     std::abort();
67c67
-     abort();
---
+     std::abort();
```

これでビルドが通るようになる。

## デバッガの設定

Eclipseのデバッガをそのまま走らせてもうまく動いてくれないので、設定を変える必要がある。

デバッグの設定はEclipseのメニューバーから`Run` > `Debug Configuration`で行うことができる。

`GDB QEMU arm Debugging`に設定を追加する。ダブルクリックで行える。

### Main

ProjectとC/C++ Applicationが正しく選択されているか確認する。
他のプロジェクトの設定をコピーしたとかでなければ、ここはとくにいじらなくてもいいはず

### Debugger

まず使用するQEMUを変えてあげる必要がある。
デフォルトでは`qemu-system-arm`が使われるようになっているが、
これではSTM32F4Discoveryが使えないので`qemu-system-gnuarmeclipse`に帰る必要がある。

to change it use the global or workspace preferences pages or the project properties pageのprojectを開く。

arm folderに`qemu-system-gnuarmeclipse`を持つディレクトリのパス、arm executableに`qemu-system-gnuarmeclipse`を指定する。
`qemu-system-gnuarmeclipse`は特にxpmでインストールするときに
何もしていなければ、`/home/<user>/.local/xPacks/@xpack-dev-tools/qemu-arm/<version>/.content/bin`に入っているはず。

また、QEMU CPU nameは空にして、More optionsの方に`-mcu STM32F407VG`を追加する。
QEMU CPU nameに設定したままだと、`-cpu STM32F407VG`をオプションとして渡してしまうが、
`qemu-system-gnuarmeclipse`だと指定方法が`-mcu`に変わっているのでうまく行かないっぽい？

### 実行する

ここまでいけば実行できるはずなので、デバッガを動かす。