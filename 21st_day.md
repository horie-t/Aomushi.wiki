# 21日目

## 文字列表示APIを今度こそ

C言語の世界で、セグメントの値を保持すると上手くいった。

https://github.com/horie-t/Aomushi/commit/c831f5a850fa1ee46ef180db9721127014d808ad

にコミット。

## アプリケーションをC言語で作ってみたい。

a.c、a_nask.sファイルを作成して、コンパイルを以下のように実行する。

    gcc -march=i486 -m32 -nostdlib -o a.hrb -T hrb.ld a.c a_nask.s

bviで、先頭の6バイトを編集。

mcopyで以下のように、a.hrbファイルを追加

    mcopy -i aomushi.img a.hrb ::

`make run`でOSを起動。


https://github.com/horie-t/Aomushi/commit/f3177effeafbea491b15d85a2e4013da26d6e9be

に、先頭の6バイトを編集した、a.hrbも含めてコミット。

## OSを守ろう(1)

C言語のコードを作成し、コンパイル、FDイメージへの追加を、以下のように実行。

    $ gcc -march=i486 -m32 -nostdlib -o crack1.hrb -T hrb.ld crack1.c
    $ mcopy -i aomushi.img crack1.hrb ::

https://github.com/horie-t/Aomushi/commit/e603215015df63396abeff6bc093813d4062ac02

に、コミット。

## OSを守ろう(2)

ローカルラベルは、Gnu asでは、数値使う、参照する時は、f(forward), b(before)を付けて参照する。

        jne    1f
    (中略)
    1:
        movl   $1*8, %eax

https://github.com/horie-t/Aomushi/commit/8340cac8565b27509a5e469866e6e7e72e70df93

に、コミット。

## 例外をサポート

https://github.com/horie-t/Aomushi/commit/402c87aae2f9941fa56cae810537c0018e9ce26d

に、コミット。

## OSを守ろう (4)

hello1, hello2が動かなくなった。(一般保護違反)
なぜか、hello3を実行した後だと動き出す。(CSレジスタの値がおかしいのだと思う)
バグが見つけられないので、一旦このまま進める。

https://github.com/horie-t/Aomushi/commit/cbc3c08058ea07b7cd88567d56585ea8d9f9bd3f

に、コミット。