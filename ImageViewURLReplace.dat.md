ImageViewURLReplace.dat とは画像へのアクセス方法を詳細に指定するための設定ファイルです。

サイト外からの画像直リンクが禁止されている場合や、URLと画像本体のURLが異なる場合には、そのままではスレッドから直接画像をポップアップすることができません。そのようなときに、アクセス先 URL やリファラ、クッキーなどを動的に書き換えることにより、chaika 上で画像を見られるようにするために利用されます。

## 設定
本機能は実験的機能であるため、有効にするためには少々複雑な手順が必要です。また、使用する際には副作用などを充分に理解した上で有効にして下さい。

1. ファイルの設置

   chaika フォルダ([Firefox プロファイルフォルダ](https://support.mozilla.org/ja/kb/profiles-where-firefox-stores-user-data)内の chaika という名前のフォルダ) に `ImageViewURLReplace.dat` という名前のファイルを設置します。

2. 機能の有効化

   `about:config`より`extensions.chaika.imageViewURLReplace.enabled`を`true`に変更します。


## 書式
書式については、あらかじめ設置されている`ImageViewURLReplace.dat`内に詳しく書かれていますので、そちらを参照して下さい。原則として[Jane Styleと同様の書式](http://janesoft.net/janestyle/help/first/ImageViewURLReplace.html)を読み込むことができます。

## 動作
ImageViewURLReplace.dat 内に書かれているルールに合致するリンクがあった場合には、chaika は自動的にそのリンクの先頭に`chaika://ivur`を、末尾に`?dummy_ext=.jpg`を追加します。例えば、
```
http://(?:www\.)?nicovideon?\.jp/(?:(?:watch|thumb)(?:_naisho)?(?:\?v=|/)|\?p=)(?!am|fz)[a-z]{2}(\d+)   http://tn-skr.smilevideo.jp/smile?i=$1      $VIEWER
http://tn-skr\.smilevideo\.jp/smile\?i=\d+  $&      $VIEWER
```
というルールがある場合、`http://www.nicovideo.jp/watch/sm592384`というリンクは`chaika://ivur/http://www.nicovideo.jp/watch/sm592384?dummy_ext=.jpg`というリンクに置き換わります。

chaika は、`chaika://ivur/`で始まるURLにアクセスがあると、ImageViewURLReplace.dat のルールに基づいて画像本体のURLを取得します。

例えば、上記のルールを適用した場合には、以下の画像のように`http://www.nicovideo.jp/watch/sm592384`というリンクにマウスを乗せているにも関わらず、サムネイル画像がポップアップするようになります。

![ImageViewURLReplace.dat が動作している場面](https://github.com/chaika/chaika/raw/gh-wiki-resources/ivur.png)

各サイト向けの設定を付け加えていくことで、直リンクされていない画像や動画のサムネイルなどをポップアップにより表示することができるようになります。