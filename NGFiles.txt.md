NGFiles.txt は、画像のハッシュ値を基に表示をブロックするために使用する設定ファイルです。

URL ベースのあぼーん処理では、同じグロ画像を異なったアップローダに貼られた場合に対処できないことがあります。NGFiles.txt を使用すれば、ファイルの中身を直接比較してNG処理を行うため、このようなケースでも確実に表示を阻止することができます。

## 設定
本機能は実験的機能であるため、設定のための UI は提供されていません。したがって、設定を行うためには[[あぼーんマネージャ|あぼーん・ハイライト]]ではなくファイルを直接編集する必要があります。

1. ファイルの設置

   chaika フォルダ([Firefox プロファイルフォルダ](https://support.mozilla.org/ja/kb/profiles-where-firefox-stores-user-data)内の chaika という名前のフォルダ) に `NGFiles.txt` という名前のファイルを設置します。

2. 機能の有効化

   `about:config`より`extensions.chaika.ngfiles.enabled`を`true`に変更します。


## 副作用と制限
- ブロック可能なのは画像に限られます。
- すべての画像を2回読み込むようになるため、画像の読み込みが2倍遅くなります。
- すでにキャッシュされている画像をブロックすることはできません。

## 書式
原則として Jane Style 互換の形式となっています。詳細な書式は以下のとおりです。
```
[ハッシュ値]=*[ファイルの説明]
```

例: ハッシュ値 VJPH6HS5UHR5LQN1NPA92AB773 のファイルをブロックする場合
```
VJPH6HS5UHR5LQN1NPA92AB773=*グロ
```

#### 備考
- 改行コード: LF, CR, CR+LF のどれでも可
- コメント: `;` `'` `#` `//` のいづれかで始まる行
- 文字コード: UTF-8 (Shift_JIS で記述されたファイルは自動的に変換されます)
- ハッシュ値は MD5 をスクランブルした NGFiles.txt 独自のものです。
Jane 系向けの NGFiles.txt 編集ソフトを利用することで求められるほか、
以下のコードをブラウザーコンソールにて実行することで求めることも可能です。

```
var url = "ブロックしたい画像のURL";
var obj = {};
Components.utils.import("resource://chaika-modules/ChaikaHttpController.js", obj);
var chc = obj.ChaikaHttpController;
chc._startup();
var md5 = chc.ngfiles._getMD5(Services.io.newURI(url, null, null));
var hash = chc.ngfiles._getHash(md5);
Services.console.logStringMessage("The hash of " + url + " is " + hash);
chc._quit();
```

## 動作
ブロック対象の画像を表示しようとすると、Firefox のポップアップによりブロックされたことが通知されます。

![Example of NGFiles Alert](https://github.com/chaika/chaika/raw/gh-wiki-resources/ngfiles.png)
