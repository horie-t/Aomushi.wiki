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
