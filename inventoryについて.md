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
