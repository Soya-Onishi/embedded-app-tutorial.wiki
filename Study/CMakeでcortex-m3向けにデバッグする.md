# 目次 <!-- omit in toc -->

- [概要](#概要)
- [プログラムについて](#プログラムについて)
- [つまづいたところ](#つまづいたところ)

# 概要

以下のような無限ループするプログラムを作成し、
最終的にQemu上でsemihosting機能を使って標準出力を受け取るところまで作ります。

これを通して躓いたところなどをまとめていこうと思います。

```
#include <stdio.h>

int main(int argc, char** argv) {
    int counter = 0;
    while(1) {
        counter++;
        printf("Hello World: %d\n", counter);
    }

    return 0;
}
```

# プログラムについて

`printf`を使っていくので、newlibを使います。
[ARMが提供しているツールチェイン](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain)にnewlibが含まれているのでそれを使っていくことにします。

また、使い方を思い出すためにCMakeを使っていきます。

# つまづいたところ

## Cortex-M3はARM命令とThumb命令が共存していると思っていた

完全に調べることを怠ったのが原因。
ARMのCortex-M3ドキュメントにかかれている。

もっというとARMv7というのがARM命令セットでそれに追加でThumbがサポートされていると勘違いしていた。

> The processor implements the ARM v7-M architecture. This includes the entire 16-bit Thumb instruction set and the base Thumb-2 32-bit instruction set architecture. The processor cannot execute ARM instructions.


## QEMUを起動してもすぐ落ちる（リンカスクリプトは作ろう）

リンカスクリプトを用意せずともビルドができたので、
できたバイナリを使ってQEMUに突っ込むとすぐにエラーが発生して落ちてしまう。

使おうとしていたQEMUのターゲットが`lm3s6965evd`だったので、
そもそもメモリマップが違うことからエラーになっていたっぽい。

リンカスクリプトを作ってあげればOK。

## newlibでARM命令を使うものを使っていた

上の通り、Cortex-M3はARM命令はサポートしていないので、
コンパイル時はそれ専用のnewlibを指定してあげる必要がある。

```
arm-none-eabi
├── bin
├── include
└── lib                <--- 修正前はこちらを参照していた
    ├── arm
    ├── cpu-init
    ├── ldscripts
    └── thumb
        ├── nofp
        ├── v6-m
        ├── v7
        ├── v7-a
        ├── v7-a+fp
        ├── v7-a+simd
        ├── v7e-m
            └── nofp    <--- こちらを参照するべきだった
```

## `-nostartfiles`や`-nostdlib`を`target_compile_options`で指定してもcrt0.oなどがリンクされる

`arm-none-eabi-gcc`に渡すオプションで`-nostartfiles`などをセットしても
依然として`crt0.o`などがリンクされてしまう。

gccで`-nostartfiles`が効果があるのは、gccでELFファイルまで作ってしまうとき。
CMakeではgccはオブジェクトファイルを作るまでで、ldでリンク処理をするので、
`target_link_options`で`-nostdlib`を指定する必要がある。
`-nostartfiles`はオプションとして存在しない？

## `-pie`オプションをつけると何故かPHDRS云々のエラーが出る

`target-link-options`で`-pie`オプションを指定すると、

```
error: PHDR segment not covered by LOAD segment
```

というエラーが出て、リンクできない。
なんで`-pie`をつけるとこうなるのか不明。

調べた感じだと、Program HeaderをELF内に置かないと
プログラムローダーがどのセクションをどう扱えばいいのかわからないので、
Program Headerが必要になる。ということだけど、
今までは特にそういった指定も必要なかったのになぜ`-pie`をつけると？という謎

## ジャンプ先がThumb命令を使っている場合、ジャンプ先のアドレスのLSBを1にしないといけない

Cortex-M3はARM命令に対応していない。
Thumb命令を使うかARM命令を使うかの切り替えは`xPSR`レジスタの5ビット目を1にすることで設定される。
この設定はジャンプ命令である`bx`命令において、ジャンプ先のアドレスのLSBに1をセットすることで設定される。
つまり、ジャンプ命令においてジャンプ先がThumb命令を使っている場合は、
`ジャンプ先アドレス + 1`を指定しなければならない。

ベクタテーブルを使った割込みや例外によるジャンプのときも同様のルールになる。
そのため、Cortex-M3のベクタテーブルはすべてLSBが1になっているべき。

ジャンプ命令において、いちいちラベルに+1するのは面倒なので、
`blx label`命令を使うことで、自動的にジャンプ先をThumb命令としてくれる。