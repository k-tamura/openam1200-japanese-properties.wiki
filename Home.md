### 概要

OpenAM 12.0.0を日本語化するファイル(properties、xml、json)と、ビルドまたはデプロイの方法を公開しています。

### 日本語化に関連する問題

また、この修正は、以下の問題の対策も含んでいます。
* OPENAM-5509：Policy editor cannot be localized 
* OPENAM-6979：Temporary solution: Change the session service to always return a response in English (OPENAM-4022 Redirect loop between OpenAM and J2EE agentの暫定対策)

以下の修正は含めていません。
* OPENAM-5473：Messages on REST STS instance page are JSON format and not localized
* OPENAM-5568：Script validation error message is partially localized
* OPENAM-5710：XUI and policy editor cannot be fully localized 

### ライセンス

Common Development and Distribution License (CDDL) v1.0 に従う範囲であれば、自由に使用することができます。詳細に関してはOpenAMのlegal/CDDLv1.0.txtを参照下さい。

### バグや改善要望について

以下をご存知の方はプルリクエストしていただくか、ktamura.biz.80@gmail.comまでご連絡いただけると助かります。

* 誤字や脱字がある
* 翻訳が誤っている
* 意味が分かりづらい
* 用語が統一されていない
* 日本語化されていない
* リンク先が間違っている
* 書式が間違っている

些細なことでも構いません。

***
### OpenAMの日本語メッセージ作成時の共通ルール

過去のプロパティファイルの書式を継承して、以下のルールを適用しています。

* 日本語メッセージ内に英語がある場合は、前後に半角スペースを入れる

　例) 持続 Cookie 認証の認証レベル → ○、持続Cookie認証の認証レベル → ×

* 既存の訳と統一すること(※リスト作成中)

　例) ユーザ → ユーザー

|原文の英語|訂正が必要な訳|訂正後の訳|
----|----|----
|user|ユーザ|ユーザー|
|server|サーバ|サーバー|
|assertion|アサーション|表明|
|federation|フェデレーション|連携|
|request|リクエスト|要求|
|response|レスポンス|応答|
|privilege|特権、権利|権限|
|entitlement|エンタイトルメント|資格|
|credential|クレデンシャル|資格情報|
||全て|すべて|
||下さい|ください|

※「連携」を「フェデレーション」に訂正するなどのように、どこかのバージョンで一斉に見直しをかけるかもしれません(抽象的な「連携」よりも「フェデレーション」を用いる方が適切と思われるため)。