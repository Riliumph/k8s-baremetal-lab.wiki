# inventoryについて

接続対象のIPアドレスや

## inventoryの書式

`ini`、`yaml`などがある。  


## コマンドについて

```console
$ ansible <group-name> -i inventory.yaml -u <ssh-user> -m <module-name> -a <argument>
```

### <group-name>

`all`は特別な「すべて」を示すグループ名。  
