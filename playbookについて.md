# Playbook

## 構造

### module

playbookの最小単位のこと。

### task

実行可能になったmoduleのこと。  
実行可能にするためには、moduleが公開している引数に値を設定するなどを行う。

### play

1つ以上のtaskを並べて、対象ノードなどを加えたもの。

### playbook

1つ以上のplay

## playの構造

### targets

playの実行対象になるグループやノードを指定する。

|ディレクティブ|説明|
|:--:|:--|
|`name`|プレイ名。必ず大文字始まり|
|`hosts`|実行対象|
|`become`|プレイを管理者権限で実行するかどうか|
|`gather_facts`||

> [fact](https://jincluster.com/server/ansible_gatherfacts/)？  
> サーバーの情報収集を行うらしい。デフォルトYes。
> たとえば、CPUはarmなのかx86-64なのかとか分かるらしい。

### vars

play内で使う変数を定義する部分。スコープは今度。

### tasks

実際に入力されるコマンドなどの処理

### handlers

tasksから通知された場合にのみ実行される特別なタスク。
設定が変更された場合は再起動するとかね。

```yaml
tasks:
  - name: nginx.conf配置
    template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: nginx再起動

handlers:
  - name: nginx再起動
    service:
      name: nginx
      state: restarted
```