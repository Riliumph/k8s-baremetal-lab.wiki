# yaml


## yamlの複数行を示す特殊書式

「yaml 複数行」で検索すると`foo: |`、`foo: |-`、`foo: |+`、`foo: >`など大量に出てきて意味不明だ。

### 基本形 `foo: |`

```yaml
foo: |
  bar
  baz
```

これは`foo: "bar\nbaz\n"`と解釈される。

#### 末尾改行を削除する`-`

```yaml
foo: |-
  bar
  baz
```

これは`foo: "bar\nbaz"`と解釈される。

### 半角スペースで代用する`>`

```yaml
foo: >
  bar
  baz
```

これは`foo: "bar baz\n"と解釈される。
`-`だのは全く同じ効能を持つ。


