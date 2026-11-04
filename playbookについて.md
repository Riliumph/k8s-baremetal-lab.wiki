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

## taskと名前空間の構造

ここで紹介されるキーは[名前空間](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/index.html#ansible-builtin)によって何が設定できるかが異なるので注意すること。

### changed_when

taskは必ず実行され、それが成功しただけで「`changed`」と判定してしまう。  
たとえば、`swapoff -a`はすでに無効化状態であっても成功するため`changed`の判定になる。  
これは正しく状態を管理できていないし、そのせいで`handler`が誤爆する可能性がある。

`changed_when: false`を指定することで、初回だろうが変更されていようが、playbookの結果としては意図的に「変更無し」として見せることができる。

### [ansible.builtin.command](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/command_module.html#ansible-builtin-command-module-execute-commands-on-targets)

[ansible.builtin.shell](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/shell_module.html#ansible-collections-ansible-builtin-shell-module)とは違う。  
shellモジュールは当然shellなのでパイプもリダイレクトも行えるし、環境変数は展開できない。  
対して、commandモジュールは単体のコマンドを実行することに長けている。  
たとえば、bashやzshなどの使用するshellによって解釈が分かれることもないし、コマンドインジェクションのリスクも低い。安全である。

#### [create](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/command_module.html#parameter-creates)

タスク実行後に、このパスにファイルが出来上がっていることが成功の条件となる。

### [ansible.posix.sysctl](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/sysctl_module.html#ansible-posix-sysctl-module-manage-entries-in-sysctl-conf)

#### [reload](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/sysctl_module.html#parameter-reload)

kernelパラメータを変更した後、kernelのリロードを行う指示。

#### [state](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/sysctl_module.html#parameter-state)

