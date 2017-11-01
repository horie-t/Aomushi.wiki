# 1日目

## helloos.img の作成

0がほとんどのファイルなので、ddコマンドで中身が0だけのファイルを作ってそれを編集しちゃいます。

    $ dd if=/dev/zero of=helloos.img bs=1KiB count=1440

バイナリエディタ(bvi)を、インストール。
(本当は、Emacsのバイナリ編集モードでやりたかったのだが、キーバインディングを変えないと入力しきれない)

    $ sudo apt-get install bvi

~/.bvirc ファイルに以下を記載。

    set cm=16
    set memmove

bviで、ファイルを編集。

## QEMUをインストールして、QEMU上で動かす。

QENUを以下のコマンドでインストール

    $ sudo apt-get install qemu-kvm

QENUを以下のように起動すれば、hello, worldが表示される。

    $ qemu-system-i386 -fda helloos.img -boot a
