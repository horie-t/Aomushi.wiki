# 3日目

## IPLを作成

helloos.sを、まともなIPLにするので、ファイル名をipl.sに変更します。
OSの名称をhelloosからAomushiOSに変更する事とし、各種文字列を変更します。(OS自作本だとHariboteOSですが、別物になるので)

その後、ディスク読み込みのコードや、エラー処理を記載していきます。

Makefileのhelloosから、ファイル名なんかを変更していきます。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/d7367ca3c642fca87bddedc31c09add04186e4b3

にコミット。

# リトライを追加

ipl.sにリトライ処理を追加。

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/b8c576cfa137b8b17107e47924cc4960cd8a1de4

にコミット。

# 18セクタまでの読み込み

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
