# inventoryについて

接続対象のIPアドレスや

## inventoryの書式

`ini`、`yaml`などがある。  
[inventory.yaml](https://github.com/Riliumph/k8s-baremetal-lab/blob/master/inventory.yaml)

## コマンドについて

```console
$ ansible <group-name> -i inventory.yaml -u <ssh-user> -m <module-name> -a <argument>
```

### `<group-name>`

`all`は特別な「すべて」を示すグループ名。  
本リポジトリのyamlで言うと`k8s_master`や`k8s_workers`などが該当する。

### `<ssh-user>`

`ansible`はsshで対象サーバーへ接続し、コマンドを実行する。  
その`ssh`ユーザーを指定できる。  
つまり、このユーザーがコマンドを実行すると思って良い。

### `<module-name>`

使用可能なモジュールは以下。

- `command`  
  単一のコマンドを実行するモジュール。  
  複数コマンドを実行する`&&`などは使用できない。
- `shell`  
   `command`に加え、`shell`機能を解放したモジュール。  
   `pwd && hostname`といった複合的な内容が実行できる。
- `raw`  
  `shell`と同じ。



