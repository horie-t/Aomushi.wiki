# 20日目

## プログラムの整理

まとめてリファクタリングすると結構めんどくさい。

https://github.com/horie-t/Aomushi/commit/05156fc42097d3d454ae27b4b3809d7c14c8b7db

にコミット。

## 一文字表示API

asm_cons_putcharの番地が分からない。Gnu asの場合、far callをどうするんだろう。
gccのコンパイル・オプションに-Wl,-Mを付けてみて、アドレスと確認してみるが、これで正しいのかどうか・・・ 独自ツールががが・・・

よく分からないので、ここは飛ばして先に進む。

## OSのバージョンが変わっても、変わらないAPI

https://github.com/horie-t/Aomushi/commit/b67d2a502dcf7e5602f46cf91fb973c4b494b081

にコミット。

## アプリケーション名を自由にする

https://github.com/horie-t/Aomushi/commit/b93d69cbea556ef8b4f68dc7952572a98db4866d

にコミット。

## レジスタに気をつけよう。

CSレジスタを使いだしたら、何も表示されなくなった。最初の「h」すら表示されない。
アドレスが、おかしくなっているのだろう。恐らく、独自ツールのリンカが適当にアドレスを解決してくれているのだろうが、gasを使っている身としては適切に設定しないといけないのかなあ。

ブランチに途中までのコードをコミットして、先に進む。

https://github.com/horie-t/Aomushi/commit/41f23e893a896f5f83a489c8d20531ff980994f5

