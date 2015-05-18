ChaikaSearch.js は検索プラグインを扱うためのモジュールです。

## ロード
`resource://chaika-modules/ChaikaSearch.js` から読み込みが可能です。

```
Components.utils.import("resource://chaika-modules/ChaikaSearch.js");
```

## 利用例
### 検索プラグインの一覧メニューを作成する
```js
function createSearchMenu(){
    let menupopup = document.createElement('menupopup');

    ChaikaSearch.plugins.forEach(plugin => {
        let menuitem = document.createElement('menuitem');

        menuitem.setAttribute('label', plugin.name);
        menuitem.setAttribute('value', plugin.id);

        menupopup.appendChild(menuitem);
    });

    return menupopup;
}
```

## プロパティ

|名前|型|
|---|---|
|plugins|Array&lt;ChaikaSearchPlugin&gt;|

### plugins
各プラグインのオブジェクトが配列形式で格納されています。
すべてのプラグインを読み込み後、```id```をキーにソートされます。

## メソッド
### getPlugin
```
ChaikaSearchPlugin getPlugin(String id)
```

指定されたIDをもつプラグインのオブジェクトを返します。`id` には取得したいプラグインの ID を指定します。