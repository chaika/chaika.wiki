chaika は設定画面にて BBSMENU の取得元を任意の URL に変更できますが、[[chaika データフォルダ]] にある favorite_boards.xml を編集することで、より柔軟に掲示板リストを作成できます。例えば、以下のようなことが可能になります。

- 自分のよく使う掲示板を表示する
- 複数の BBSMENU を合成して表示する
- 掲示板をフォルダ分けして表示する

## 設定ファイルを開く

以下の手順によりメニューからファイルを開くことができます。

1. サイドバー(板一覧)のツールメニューより「外部板を追加」を選択します。
2. favorite_boards.xml が開きますので、後述の書式に従って編集します。

----

:warning: **Note for 1.7.1 or before**

1.7.2 以降では、[[chaika データフォルダ|chaika データフォルダ]]内にある outside.xml は読み込まれなくなります。1.7.1 以前にて outside.xml を編集していた場合には、その内容を favorite_boards.xml に移す必要があります。

----

----

:information_source: **Note for 1.7.1 or before**

chaika 1.7.1 以前には直接ファイルを開くメニューがありませんので、以下の手順にて編集してください。

1. [[chaika データフォルダ]]を開きます。
2. outside.xml を開きます。
3. 後述の書式に従って編集します。

----


## 例
### パート速報の板を追加する
フォルダ・板をそれぞれ手動で追加する場合の例です。

```
<category title="パート速報">
   <board title="パート速報VIP" url="http://ex14.vip2ch.com/part4vip/" />
   <board title="SS速報VIP" url="http://ex14.vip2ch.com/news4ssnip/" />
</category>
```

### 2ch.net, open2ch, 2ch.sc の BBSMENU を併せて表示する
**`Require chaika 1.8.0`**

BBSMENU を複数併せて表示する場合の例です。

- BBSMENU の設定値: `http://menu.2ch.net/bbsmenu.html`
- 「chaika に関連する板を自動的に追加する」: ON
- favorite_boards.xml の内容

```
<bbsmenu>
    <category title="open2ch">
        <bbsmenu src="http://open2ch.net/menu/pc_menu.html" />
    </category>

    <category title="2ch.sc">
        <bbsmenu src="http://2ch.sc/bbsmenu.html" charset="Shift_JIS" />
    </category>
</bbsmenu>
```

**表示例**

上から open2ch の BBSMENU, 2ch.sc の BBSMENU, chaika 関連板, 2ch.net の BBSMENU が表示されています。

![Example 1](https://github.com/chaika/chaika/raw/gh-wiki-resources/bbsmenu-example1.png)


### 2ch.net, open2ch, 2ch.sc の BBSMENU をそれぞれフォルダに格納して表示する
**`Require chaika 1.8.0`**

複数の BBSMENU を全てフォルダに格納して表示する場合の例です。

BBSMENU の設定値に指定した BBSMENU は、常に最上位階層に展開されて表示されます(上記例参照)。これは、BBSMENU のソースが１つの場合には有用ですが、複数の BBSMENU を合成して表示する場合には却って分かりにくく感じるかもしれません。

そのような場合には、無効なURL (例: `http://example.com/`)を指定することで最上位階層に展開される BBSMENU を無くすことができます。

例えば、以下の例は 2ch.net, open2ch, 2ch.sc の BBSMENU をそれぞれフォルダの中に展開し、表示しています。ここで、上の例と違い、2ch.net の BBSMENU が最上位階層に展開されていないことに注意してください。

**記述例**

- BBSMENU の設定値: `http://example.com/` :warning: `about:blank` など `http` プロトコル以外の URL を指定すると正しく動作しません。
- 「chaika に関連する板を自動的に追加する」: OFF
- favorite_boards.xml の内容

```
<bbsmenu>
    <category title="2ch.net">
        <bbsmenu src="http://menu.2ch.net/bbsmenu.html" charset="Shift_JIS" />
    </category>

    <category title="open2ch">
        <bbsmenu src="http://open2ch.net/menu/pc_menu.html" />
    </category>

    <category title="2ch.sc">
        <bbsmenu src="http://2ch.sc/bbsmenu.html" charset="Shift_JIS" />
    </category>
</bbsmenu>
```

**表示例**

![Example 2 (folder closed)](https://github.com/chaika/chaika/raw/gh-wiki-resources/bbsmenu-example2-close.png)
![Example 2 (folder opened)](https://github.com/chaika/chaika/raw/gh-wiki-resources/bbsmenu-example2-open.png)


## 書式
全体を `<bbsmenu>` と `</bbsmenu>` で囲います。その中に以下のタグを書くことで、フォルダ・板などを追加することができます。

### bbsmenu
**`Require 1.8.0`**

BBSMENU (板やカテゴリのまとまり) を表します。`src` 属性を指定することで、外部の BBSMENU を読み込むことができます。

**属性**

|属性名|説明|
|---|---|
|src|bbsmenu の取得先を表します。|
|charset|bbsmenu のエンコーディングを指定します。無指定の場合は utf-8 となります。|

**子要素**

なんでも

### category

板のまとまり（グループ）を表します。板一覧ではフォルダとして表示されます。

**属性**

|属性名|説明|
|---|---|
|title|カテゴリのタイトルを表します|

**子要素**

なんでも

**使用例**

「外部」カテゴリの中に「パート速報」というカテゴリを作成するには以下のようにします。

```
<category title="外部">
   <category title="パート速報"></category>
</category>
```


### board
板を表します。板一覧では一つの項目として表示されます。

**属性**

|属性名|説明|
|---|---|
|title|板のタイトルを表します|
|url|板の URL を表します|
|type|板の種類を表します **Obsolete since 1.8.0**|

chaika 1.7.3 以下をお使いの場合には `type` 属性を書く必要があります。以下の中から適切なものを指定してください。

| 値 | 意味 |
|--------|--------|
|    0    |     2ch 互換掲示板   |
|    1    |     旧 2ch 互換掲示板   |
|    2    |     Be@2ch 掲示板   |
|    3    |     したらば掲示板   |
|    4    |     まち BBS   |
|    5    |     通常ページ   |

**子要素**

指定できません。

**使用例**

「パート速報」カテゴリ内に「パート速報VIP」と「SS速報VIP」を表示するには以下のようにします。

```
<category title="パート速報">
   <board title="パート速報VIP" url="http://ex14.vip2ch.com/part4vip/" />
   <board title="SS速報VIP" url="http://ex14.vip2ch.com/news4ssnip/" />
</category>
```

### thread
スレッドを表します。

**属性**

|属性名|説明|
|---|---|
|title|スレッドのタイトルを表します|
|url|スレッドの URL を表します|

**子要素**

指定できません。


### separator
**`Require 1.8.0`**

区切り線を表します。

**属性**

ありません。

**子要素**

指定できません。
