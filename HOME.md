# k8s-baremetal-labの説明

このリポジトリはvscodeのdevcontainer機能を使って以下の環境で実験するものである。

```bash
Linux(WSL2)       ... requirement
└ devcontainer    ... host
  ├ debian-slim-1 ... guest/target
  ├ debian-slim-2 ... guest/target
  └ debian-slim-3 ... guest/target
```

このリポジトリはdockerを使う都合、前提としてLinux環境を用意する必要がある。  
その上で、  

|container|呼び名|用途|
|:--:|:--:|:--|
|devcontainer|control node|ユーザーがログイン・コマンド実行するホスト環境|
|debian-slims|target node|ansibleで設定を投入するサーバー群|

## やりたいこと

ansibleを使って環境を一気に設定することを行う。

> ansibleを使うための環境は前提条件となるので、それらは現実的には手作業になる。  
> 本環境では物理サーバーも仮想化されているため `node.dockerfile` に記載することで自動化している。

今回投入するソフトウェアはk8sである。

## 必須環境

devcontainerを使える環境であること。

Linux環境
- [docker-ceの導入](https://docs.docker.com/engine/install/ubuntu/)

使用するエディタ
- [VSCode](https://code.visualstudio.com/)
  - 任意のバージョンは[こちら](https://code.visualstudio.com/updates)
- 拡張機能
  - [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)
