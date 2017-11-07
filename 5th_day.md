# 5日目

## 起動情報の受け取り

https://github.com/horie-t/Aomushi/commit/0722c1eee7085638831227ae67ed9543050707b6

にコミット。

## 構造体を使ってみる

まあ、構造体とメモリ配置の関係を知っていれば、簡単な内容。

https://github.com/horie-t/Aomushi/commit/490f33385bfd01f0e74e3850cc6ecd3d34571ffc

にコミット。

## 矢印表記を使ってみる

アロー演算子の話。

https://github.com/horie-t/Aomushi/commit/ad926741cef0de995717a5a71f25a7ac6b2de495

にコミット。

## Aの文字を出してみる。

今まで、フロッピー・イメージから1シリンダ分しか読み込めていなかったバグが発覚・・・
(そのせいで、プログラム・サイズが一定値を超えると画面がおかしくなる)

https://github.com/horie-t/Aomushi/commit/e518c35714b0cf0580b89bf2bd214c418d990901

にコミット。

## フォントを増やして、文字列を表示したい。

うーん。また、独自ツールの出現か・・・
font/text2c.pl
と言う、テキストデータから、半角文字のデータのC言語ファイルを生成するPerlスクリプトを作成。

https://github.com/horie-t/Aomushi/commit/a9db94daf543bb3403f2c1bb118b312f95735c43

にコミット。

## 変数の値の表示

printfってva_argマクロを使って実装するのが正しいのだろう。
けど、実装途中でバグってva_argが上手く動いていないのでは？って疑ってしまって、va_argを使わないようにしてしまった。

https://github.com/horie-t/Aomushi/commit/bd9a0929af4577fad585b6858b13bf374b9b60e0

にコミット。

## マウスカーソルを描いてみる

https://github.com/horie-t/Aomushi/commit/795cfa3674233039279fce902b95b5a5ea0a0f4e

にコミット。

## GDTとIDTの初期化

初期化するだけなので、見た目には変化なし。

https://github.com/horie-t/Aomushi/commit/da132a3e792924ef482f4550d08381c91e196ded

にコミット。