chaika では[[置換マネージャ|置換]]を使うことにより、ReplaceStr.txt を使用する他の専ブラよりも柔軟な置換を行うことができますが、それに加えて、既存の資産を活用できるよう ReplaceStr.txt からデータをインポートする機能も備えています。

具体的には、他専ブラ向けにまとめられた ReplaceStr.txt のファイルや、掲示板に貼られる ReplaceStr.txt 形式で書かれたルールを読み込むことができます。

この記事では、ReplaceStr.txt 形式のデータをインポートする方法と、変換時の注意点について解説します。

----
:information_source: **New in chaika 1.7.2**  
ReplaceStr.txt 形式からの読み込みは chaika 1.7.2 以上でサポートされている機能です。

----

## 読み込める形式
- [Jane Style/Jane Xeno/V2C/gray 互換形式](http://janesoft.net/janestyle/help/first/ReplaceStr.html)
```
<ex|ex2|rx|rx2>置換対象の文字列[TAB]置換文字列[TAB]置換対象[TAB]<n>対象URL/タイトル
```

- [Jane View 互換形式](http://www31.atwiki.jp/jane_js/pages/24.html)
```
置換対象の文字列[TAB]置換後の文字列
<>置換対象の文字列[TAB]置換後の文字列
```

- [smorgas-lego-ex/PhantomPain 3 互換形式](http://bbs2ch.sourceforge.jp/uploader/upload.php)
```
Jane Style と同じだが、以下が異なる:
・文字コードは「UTF-8」、改行コードは「CR+LF」
・「置換対象」に「all」はない
・ ID は「date」に含まれず、「id」と指定する必要がある
```

### 詳細な仕様
- 改行コード: LF, CR, CR+LF
- 文字コード: Shift_JIS, UTF-8
- コメント: `;`, `'`, `#`, `//`, `[TAB]<>`, `/<>//` ではじまる行
- 空行は無視されます


## 手順
1. [[置換マネージャ|置換]]を開きます。  
![置換マネージャ](https://github.com/chaika/chaika/raw/gh-wiki-resources/replacement-manager.png)

2. 画面上部の「ReplaceStr.txt 形式のデータを読み込む...」をクリックします。
3. 読み込むデータを指定します。
   - **ファイルを指定する場合**は、「参照...」をクリックして ReplaceStr.txt の場所を選択します。正しく選択されるとファイルの内容が下部に表示されます（ここで編集することも可能です）。
   - **直接テキストを貼り付ける場合**は、「テキストを直接指定する」をチェックした上で下部のテキストボックスに記入します。  
![ReplaceStr.txt のインポート画面](https://github.com/chaika/chaika/raw/gh-wiki-resources/replacestr-import.png)

4. 「OK」を押すと変換が行われ、その結果が置換マネージャに追加されます。

### Tips
- 2ch に貼り付けられたデータを変換したい場合には、「[TAB]や【TAB】をタブ文字に置換する」にチェックをいれると便利です。
- Jane Nida 形式など対応していない形式のデータを変換すると、壊れたデータが置換マネージャに表示されることがあります。この場合はいったん Firefox を終了した上で、[[chaika データフォルダ|chaika データフォルダ]]にある Replace.txt を直接編集してください。

### 注意
- 置換マネージャにおけるタイトルは、ReplaceStr.txt のルール文字列になります。
- ReplaceStr.txt 形式で書かれた置換ルールが対象としている専用ブラウザと、chaika の間では仕様に違いがある場合があります。そのため、インポート後に chaika 向けのルールへと編集する必要があるかもしれません。
   - chaika の処理の都合上 `all` に相当する置換対象がありません。変換の際、`all` は `msg` 相当の「本文」に変更されますが、ルールによっては他の置換対象に変更する必要があるかもしれません。
   - chaika では `date`（日付）には厳密に日付しか含まれていません（ID や BeID などは含まれていません）。