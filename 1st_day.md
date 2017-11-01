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

ここまでの内容を、 

https://github.com/horie-t/Aomushi/commit/a8cff16d91fc1c2eb039b8671e3209d1165f5932

でコミット。

## アセンブラ初体験

naskの、DBはGASの.byte、RESBは、.skipに相当するので、読み替えて、helloos.sファイルを作成。

テキスト・エディタで16進数を入力するのは面倒なので、作成済みのimgファイルを使って、以下のようにファイルを作成。

    $ od -An -t x1 helloos.img | perl -pe 's/(\w+)/0x$1,/g' | perl -pe 's/^(.*),$/\t.byte$1/' > helloos.s

その後、アセンブルの出力形式をUnixの実行ファイルのEFL形式ではなく、バイナリ形式で出力させたいので、以下の内容のbinary.ld リンカ・スクリプト・ファイルを作成する。

    OUTPUT_FORMAT("binary")

その後、アセンブルを以下のようにして行う。

    $ gcc -nostdlib helloos.s -o helloos2.img -T binary.ld

helloos2.imgで、QENUを起動してみると、最初と同じように動く。

ここまでを、

https://github.com/horie-t/Aomushi/commit/e08010f2bde43c0444a2777fd2b334947a11b0a6

にコミット。

## もうちょっと書きなおしてみる。

helloos.sを書きなおしてみる。

文字列には.ascii、DDは.intに置き換えて、アドレス指定で0x00で埋めるのは、.orgで行う。

ここまでを、

https://github.com/horie-t/Aomushi/commit/99715f53ac5a1a25a6a4ac63c9782770f8b0be4f

にコミット。