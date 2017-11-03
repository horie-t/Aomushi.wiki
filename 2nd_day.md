# 2日目

## マシン語をアセンブリ言語変更

セクションを追加して、まともなソースコードに近づけてみます。

`.file` で、ソースコードのファイル名を記載します。

`.code16` で、16bitモードで動作するコードを出力させるようにします。

`.text` で、プロブラム本体や、初期化後は変更しないデータの領域を宣言します。

セクションの宣言が終わったら、マシン語のデータをアセンブリ言語に書き換えていきます。元々あったブートセクタ以外の記述は削除。
(OS自作入門の方はインテル記法、GASはAT&T記法で、引数の順序が逆なのが結構辛い)

アセンブリ言語の内容は、 Capm Networkの[GAS (The GNU Assembler)](http://capm-network.com/?tag=GAS) を見ながら作成。

リンカスクリプトも修正します。
(OS自作入門で、ORGの役割はリンカスクリプトで実現させるので)

MEMORYコマンドでメモリ領域を宣言し、SECTIONSコマンドで.textをROMメモリ領域に書き込むようにします。

ブートセクタの領域を以下のように作成します。ブートセクタは、ipl.binに出力されます。

    $ gcc -nostdlib helloos.s -o ipl.bin -T binary.ld

mformatコマンドで、フロッピーディスク・イメージを作成します。(微妙にイメージのデータが以前と違うが一応起動できるみたい)

    $ mformat -f 1440 -C -B ipl.bin -i helloos2.img

QEMUで、起動させます。

    $ qemu-system-i386 -fda helloos2.img -boot a

ここまでの内容を

https://github.com/horie-t/Aomushi/commit/b6a44352be55936feda043af9b2dbd92c22dfc7a

にコミット

## Makefileの作成

Makefileを作成する。これで、フロッピー・イメージの作成、OSの起動が、ソース・ディレクトリに移動してから、以下のようにして行える

    $ make
    $ make run

ここまでの内容を

https://github.com/horie-t/Aomushi/commit/f64e2f713789c9f43cae3bdd58f2231ae35d322e

にコミット。

リンカスクリプトの書き方が分からなくて、かなり苦労した…

