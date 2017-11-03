# 3日目

## IPLを作成

helloos.sを、まともなIPLにするので、ファイル名をipl.sに変更します。
OSの名称をhelloosからAomushiOSに変更する事とし、各種文字列を変更します。(OS自作本だとHariboteOSですが、別物になるので)

その後、ディスク読み込みのコードや、エラー処理を記載していきます。

Makefileのhelloosから、ファイル名なんかを変更していきます。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/d7367ca3c642fca87bddedc31c09add04186e4b3

にコミット。

## リトライを追加

ipl.sにリトライ処理を追加。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/b8c576cfa137b8b17107e47924cc4960cd8a1de4

にコミット。

## 18セクタまでの読み込み

ipl.sに18回、1セクタ分の読み込みを繰り返す処理を追加。
(18回もディスク読み込み命令を発行するのは、負荷が大きそう)

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/e05a05f3427e7a9afe6187bbbe069b3be7b0bd91

にコミット。

## 10シリンダ分の読み込み

10シリンダ分、読み込みを繰り返す処理を追加。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/97b4f770c54dba58c8384fe12fd6681c84cf9f98

にコミット。

## OS本体を書き始める

haribote.nasの代わりに、aomushi.sファイルを作って、「OS本体？」の中身を記載。
Makefileを修正して、haribote.sysの代わりに、aomushi.sysファイルをアセンブルする。
sysファイルの書き込みは、mountコマンドを使って、imgファイルをマウントして、cpで書き込む。
mountコマンドを使う影響で、makeの実行時に、以下のようにsudoを使う必要がある。

    $ sudo make

OS自作本だと、sysファイルの中身は、0x004200に書き込まれているが、bviで確認すると0x4400に書き込まれている。
(mformatを使った影響みたい)

ここまでの内容を

https://github.com/horie-t/Aomushi/commit/1345d314b39ddda53f373f31a7fc2a40b41181f0

にコミット

## ブートセクタからOS本体を実行させてみる。

ipl.sを書き換えて、aomushi.sysの位置にジャンプするようにする。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/96dae8578df61877295cf94d889dfdc20ffb371a

にコミット。

## OS本体を実行させてみる。

* ipl10.sにファイル名を変更して、読み込んだシリンダ数をメモリに書き込むように
* aomushi.sを修正して、画面のモードを切り替えるように

してみる。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/6c71b47e89e74b5fcb40fe28cbd0e06fdd8dc6e2

にコミット。

## 32ビットモードへの準備

aomushi.sを修正して、各種値をメモする。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/6e03203829cd895fdb883199e02ec64159a829a5

にコミット。

## C言語導入

Linux環境で、naskを使わずにOS自作入門をやっている人は、ここで脱落している人が多いみたい。

[『30日でできる！OS自作入門』のメモの「.hrb実行形式」](https://vanya.jp.net/os/haribote.html#hrb) のリンカスクリプトを参考にやればいいみたい。(Akitsushima Designの[『30日でできる！OS自作入門』をLinuxでやってみる 3.2日目](https://syusui.tumblr.com/post/110447016498/30%E6%97%A5%E3%81%A7%E3%81%A7%E3%81%8D%E3%82%8Bos%E8%87%AA%E4%BD%9C%E5%85%A5%E9%96%80%E3%82%92linux%E3%81%A7%E3%82%84%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%8B-32%E6%97%A5%E7%9B%AE)でも参考にしている)

「プログラムの森」の[30日でできる！OS自作入門　〜3日目-その2〜](http://oslite.ky-3.net/30%E6%97%A5%E3%81%A7%E3%81%A7%E3%81%8D%E3%82%8B%EF%BC%81os%E8%87%AA%E4%BD%9C%E5%85%A5%E9%96%80/30%E6%97%A5%E3%81%A7%E3%81%A7%E3%81%8D%E3%82%8B%EF%BC%81os%E8%87%AA%E4%BD%9C%E5%85%A5%E9%96%80%E3%80%80%E3%80%9C3%E6%97%A5%E7%9B%AE-%E3%81%9D%E3%81%AE2%E3%80%9C) でも、苦労しているみたい。

