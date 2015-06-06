# chaika オンラインヘルプ

## About

- 使用方法などのマニュアル（ユーザー向け）
- スキン・プラグイン・関連アドオンなどの作成に役立つ技術的資料（技術者向け）

の両方についての情報を提供しています。

不足している内容や誤っている内容などがありましたら、遠慮なく編集していただければと思います。Pull Request, [Issues](https://github.com/chaika/chaika/issues)への投稿, スレッド上での指摘も大歓迎です。

また、ここに無い情報でも [bbs2chreader Wiki](http://bbs2ch.osdn.jp/) にはあるかもしれませんので、そちらもご参照ください。


## ユーザーの方向け

### chaika を知る
- [[初めてインストールされた方へ]]
- [[chaika の仕組み]]
- [[開発方針]]

### 使い方を学ぶ
- [[板一覧]]
   - [[BBSMENUの編集]]
   - [[検索プラグイン]]
- [[スレッド一覧]]
- [[スレッド表示]]
   - [[スキン]]
   - [[書き込み]]
   - [[あぼーん・ハイライト]]
   - [[置換]]
   - [[AA・定型文]]
   - [[スレッドリダイレクタ]]
- ブラウザとの統合
   - [[コンテキストメニュー・ツールバーボタン|chaikaメニュー]]
   - [[スレッドリダイレクタ]]
- その他
   - [[アカウント]]
   - [[defaultname.txt & defaultmail.txt]]
   - [[ログマネージャ]]
- 他専ブラ互換機能
   - [[ImageViewURLReplace.dat]]
   - [[NGFiles.txt]]
   - [[kakikomi.txt]]
   - [[AAList.txt]]
   - [[ReplaceStr.txt]]

### カスタマイズする
- [[機能が足りないと思ったら・カスタマイズの方法|カスタマイズ]]
- [Tips (tabunfirefox, by y2k)](http://tabunfirefox.web.fc2.com/tips/chaika.html): 他のアドオンとの組み合わせを含めた使用方法が分かりやすく記載されています。

### 要望を出す
- [開発方針#機能の追加](https://github.com/chaika/chaika/wiki/%E9%96%8B%E7%99%BA%E6%96%B9%E9%87%9D#%E6%A9%9F%E8%83%BD%E3%81%AE%E8%BF%BD%E5%8A%A0)
- [カスタマイズ#要望を出す](https://github.com/chaika/chaika/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA#%E8%A6%81%E6%9C%9B%E3%82%92%E5%87%BA%E3%81%99)
- 既出の要望について
   - [実装済みの要望一覧](https://github.com/chaika/chaika/issues?utf8=%E2%9C%93&q=label%3Aenhancement+is%3Aissue+label%3Afixed+): すでに本体に実装済みの機能一覧です。
   - [実装検討中の要望一覧](https://github.com/chaika/chaika/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Aenhancement+-label%3Afixed+): 実装を検討中の要望一覧です。
   - [実装が見送られた要望一覧](https://github.com/chaika/chaika/issues?q=is%3Aissue+label%3A%22won%27t+fix%22): 実装が見送られた要望一覧です。理由については各 Issue をご覧ください。
- アンケート結果について
   - [[2014年11月3日より実施のアンケート結果|アンケート結果(2014.11.3)]]


## 開発者の方向け
- [[開発者向けの変更点一覧|開発者向けの変更点一覧]]

   開発者に影響する chaika の各バージョンの変更点が記載されています。開発版の変更点も随時反映していく予定ですので、ご確認お願いいたします。

### プラグイン開発者
- [[検索プラグインの仕様|検索プラグインの作成と利用]] `New in 1.7.0`

   検索プラグインの概要と作成方法を解説しています。

### スキン開発者
- [[スキンの仕様|スキンの仕様]]

   スキンの仕様について解説しています。

- [[即時あぼーんの実装|即時あぼーんの実装]]

   スキンにおいて即時あぼーんを実装する方法を解説しています。