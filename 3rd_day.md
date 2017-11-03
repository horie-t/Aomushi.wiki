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

ipl.sにリトライ処理を追加。(jabとか比較のインテル形式からの読み替えが地味に負担)

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/cda6857e7a40ff673577fdb4051d3feab0beffa6

にコミット。

# 18セクタまでの読み込み

ipl.sに18回、1セクタ分の読み込みを繰り返す処理を追加。
(18回もディスク読み込み命令を発行するのは、負荷が大きそう)

ここまでの内容を、

https://github.com/horie-t/Aomushi/commit/be21c673de67f3aef8e547daf4734a85e59ef666

にコミット。
