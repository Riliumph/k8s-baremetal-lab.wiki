# ansible

## ansible？ ansible-core？

- ansible  
  複数の便利コレクションのまとまりを含む
- ansible-core
  ansibleの実行エンジンとなる最小構成パッケージ  
  `ansible`とか`ansible-playbook`とか。
  追加機能はAnsible Galaxyからコレクションをインストールする。

`ansible --version`で表示されるのは`ansible-core`のバージョンなので注意

## 年表

|ver|構成|説明|
|:--:|:--|:--|
|～2.9.x|ansible単体|コア機能と主要モジュールが一体化していた|
|2.10.x|ansible+ansible-base|`ansible`がメタパッケージに、`ansible-base`がエンジンとして分離|
|2.11.x～|ansible-core|`ansbile-base`が`ansible-core`に改名|

