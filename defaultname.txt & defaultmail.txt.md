defaultname.txt および defaultmail.txt は、書き込む際にデフォルトの名前・メール欄を柔軟に設定するための設定ファイルです。

## 設定方法
[[chaika データフォルダ|chaika データフォルダ]]内に defaultname.txt / defaultmail.txt を設置することで有効になります。

書き込みウィザードを1回でも表示すると、自動的に設定ファイルの雛形が上記フォルダに作成されます。

## 書式
```
板名[1 個以上の TAB]メールアドレス(または名前)[1 個以上の TAB]適用対象
```

- 「板名」には対象とする板のURLの一部を指定します。
   - 対象の板かどうかの判定は部分一致検索で行われます。
   - 何も指定されていない場合には全ての板が対象となります。
- defaultmail.txt で指定した内容は sage チェックよりも優先されます。
- 「適用対象」には all (すべて), thread (スレ立て時のみ), post (レス時のみ) のいずれかを指定します。 `New in 1.7.1`
   - 何も指定されていない場合には all が指定されたものとみなします。
- ファイルの上の方からチェックしていき、最初にマッチした行の定義が使われます。
- ファイルのエンコーディングは Shift_JIS です。
- ファイルの改行コードは LF, CR, CR+LF どれでも可です。
- `;`, `'`, `#`, `//` のいづれかで始まる行はコメントとして扱われます。

## 例
### 嫌儲 では常にメール欄を ageteyon にするが、その他では age にする場合
```
poverty[tab]ageteyon
[tab]age
```

### パー速でのみメール欄を空白にする場合
```
part4vip[tab]
```

### 複雑な条件
- スレ立て時
   - 嫌儲 では ageteon
   - その他の 2ch.net / bbspink.com では sageteoff
   - その他の掲示板では設定なし
- 書き込み時
   - 嫌儲では sageteyon
   - その他では 設定なし

```
poverty[tab]ageteon[tab]thread
2ch.net[tab]sageteoff[tab]thread
bbspink.com[tab]sageteoff[tab]thread
poverty[tab]sageteyon
```