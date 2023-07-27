いま誰がボールを持っているのか・状況のまとめ

OSDN が激重なので[元ページ](https://osdn.net/projects/ttssh2/wiki/release_task)から移動・現在はこちら（GitHub）がマスタ・OSDN 側は編集しないでください

# 優先度低

|ID|チケット名|ボール|状況|判断|
| - | ------- | ---- | -- | -- |
|[#45271](https://osdn.net/projects/ttssh2/ticket/45271)|シリアル接続 ハードウェア制御が動作していない|john_smythさん|発生する条件がはっきりしない|優先度低|
|[#46471](https://osdn.net/projects/ttssh2/ticket/46471)|SSH 認証ダイアログが閉じるまで、認証バナーが VTWindow に表示されない|[相談中](https://osdn.net/projects/ttssh2/ticket/46471#comment:1412:46471:1675781857)|SSH 認証ダイアログが出ている間は VTWindow が描画されないため、SSH_MSG_USERAUTH_BANNER が表示されない<br>workaroundはある（CheckAuthListFirstをoff・AuthBannerを1以外に）|影響低→優先度低|
|[#37357](https://osdn.net/projects/ttssh2/ticket/37357)|ホスト鍵の更新で落ちる||落ちるのはまずい<br>readonlyファイルを使っている人は少なそう<br>修正できそうならマイルストーンを変更する|ユーザ少→優先度低|

# milestone: Tera Term 4.107

|ID|チケット名|ボール|備考|判断|
| - | ------- | ---- | -- | -- |
|[#47944](https://osdn.net/projects/ttssh2/ticket/47944)|CVE-2022-4450 の影響|確認中|メールにも ticket にもレスポンスなし|↓により解消されるはず|
||OpenSSL 1.1.1v||[8/1リリース予定](https://twitter.com/ttdoda/status/1684489369221210113)|決定事項の「最新を使う」に従う|
|[#47320](https://osdn.net/projects/ttssh2/ticket/47320)|SCP受信が全ファイル内容をバッファしている？||4-stableのDebugでのみ発生<br>書き込みするssh_scp_receive_thread()になぜか来ない|Debugのみ→優先度低|

# milestone: Tera Term 4.107 & 5.0
trunk, branches/4-stable の両方で対応する案件

|ID|チケット名|ボール|備考|判断|
| - | ------- | ---- | -- | -- |
|[#40995](https://osdn.net/projects/ttssh2/ticket/40995)|Can't login if motd from server after username|[相談中](https://osdn.net/projects/ttssh2/ticket/46471#comment:1412:46471:1675781857)|SSH パケットが 1024 より長いと続きが読まれないために起こっている・認証だけの問題ではないはず<br>SSHログインできないのはまずい・できれば直ってほしい<br>認証の時のworkaroundはある（サーバ側の/etc/motdを編集してbannerを短くする・sshd_configでbannerをなくす etc）|影響大？他で言われたことはない気がする|
|[#36109](https://osdn.net/projects/ttssh2/ticket/36109)|rsa-sha2-256, rsa-sha2-512公開鍵アルゴリズムのサポート|いわもとさん|修正済み・未対応残件あり|
|[#40669](https://osdn.net/projects/ttssh2/ticket/40669)|treeコマンドで文字化けする|いわもとさん|変換する文字がこれだけでよいか要確認|
|[#40495](https://osdn.net/projects/ttssh2/ticket/40495)|Q & A の充実|要英訳|一区切りした|
|[#45625](https://osdn.net/projects/ttssh2/ticket/45625)|ANSIColor[] 1-7, 9-15 の入れ替え処理の変更|いわもとさん|trunkを修正済み<br>trunk は互換性を失っているのか、4は対応しないのか、確認待ち|
|[#39752](https://osdn.net/projects/ttssh2/ticket/39752)|SSH接続フロー解説の修正|いわもとさん|対応済み・確認待ち|
|[#44170](https://osdn.net/projects/ttssh2/ticket/44170)|X転送での不正認証データ時のダイアログ|いわもとさん|修正案提案済み・確認待ち|
|[#44169](https://osdn.net/projects/ttssh2/ticket/44169)|SCPの上書き確認ダイアログ|いわもとさん|修正済み・確認待ち|
|[#44168](https://osdn.net/projects/ttssh2/ticket/44168)|TTSSHのメッセージ国際化|いわもとさん|修正済み・まだ足りない箇所がある？|

# milestone: Tera Term 5.0

|ID|チケット名|ボール|備考|判断|
| - | ------- | ---- | -- | -- |
|[#43829](https://osdn.net/projects/ttssh2/ticket/43829)|キーボード設定ファイルの整理/デフォルトの変更|いわもとさん|対応済み・確認待ち|ここでやるべき|
|[#48317](https://osdn.net/projects/ttssh2/ticket/48317)|5.0を機に変えるデフォルト値|||ここでやるべき|
|[#44709](https://osdn.net/projects/ttssh2/ticket/44709)|鍵生成のデフォルトの変更|いわもとさん|デフォルトの鍵種類を要検討|切りが良い|
|[#40992](https://osdn.net/projects/ttssh2/ticket/40992)|マクロの仕様変更に関するドキュメント変更||5.0までのマクロ仕様変更のまとめが必要|マクロを書くユーザへの影響大|
|[#48415](https://osdn.net/projects/ttssh2/ticket/48415)|LibreSSL 3.7.3|||決定事項の「最新を使う」に従う|
|[#43508](https://osdn.net/projects/ttssh2/ticket/43508)|develop.txtの整理|いわもとさん|ほぼ修正済み・trunk は SDK/CIツールについての記述が必要？<br>全員で「リリースはCIツールでよい」の確認はできていない|
|[#45438](https://osdn.net/projects/ttssh2/ticket/45438)|新しいホスト鍵をknown_hostsに記録しなかった場合にもホスト鍵の更新を確認される|いわもとさん|再現手順わからず|
|[#45436](https://osdn.net/projects/ttssh2/ticket/45436)|ホスト鍵の通知を自動で受け入れる/無視する設定|いわもとさん|すでに存在する設定項目 [UpdateHostkeys](https://ttssh2.osdn.jp/manual/4/ja/menu/setup-ssh.html#UpdateHostkeys)とは別の設定ですか？|
|[#46476](https://osdn.net/projects/ttssh2/ticket/46476)|ログデフォルトファイル名に strftime が正しく置換されない||ログ関係|
|[#46392](https://osdn.net/projects/ttssh2/ticket/46392)|ログファイルのファイル名反映タイミング||ログ関係|
|[#45591](https://osdn.net/projects/ttssh2/ticket/45591)|KEXのClient Secretの記録|いわもとさん|記録する機能は作成済み・「気付いている問題」があるらしい|
|[#45439](https://osdn.net/projects/ttssh2/ticket/45439)|知っているホスト鍵のアルゴリズムを優先する|いわもとさん|「やめたほうがいい」と言われている|
|[#43655](https://osdn.net/projects/ttssh2/ticket/43655)|SSH2 KEX アルゴリズムと RFC 9142|いわもとさん|デフォルトで無効にするKEX種類を要検討|
|[#46504](https://osdn.net/projects/ttssh2/ticket/46504)|Visual Studio 2019 プロジェクトファイル削除||メンバー環境確認待ち|
|[#44226](https://osdn.net/projects/ttssh2/ticket/44226)|設定ダイアログ||プラグインとの連携など設計要素が多い・5.0間に合わない|
|[#43494](https://osdn.net/projects/ttssh2/ticket/43494)|ウィンドウサイズが定まらない|松尾さん|再現しない|
|[#40993](https://osdn.net/projects/ttssh2/ticket/40993)|マクロの文字列変数の最大長の撤廃||5.0間に合わない？|
|[#39745](https://osdn.net/projects/ttssh2/ticket/39745)|OSC 52 によるクリップボード操作制御シーケンスでのエンコーディング変換|松尾|問題なければ完了|
|[#39744](https://osdn.net/projects/ttssh2/ticket/39744)|受信漢字コード設定が EUC の時にウィンドウタイトル設定シーケンスで文字化けする||完了|
|[#39743](https://osdn.net/projects/ttssh2/ticket/39743)|ウィンドウタイトル設定シーケンスでのエンコーディング変換||完了|
|[#39724](https://osdn.net/projects/ttssh2/ticket/39724)|SSH認証バナーのエンコーディング変換||文字コード変換・間に合う？|
|[#37510](https://osdn.net/projects/ttssh2/ticket/37510)|文字操作関連マクロの２バイト文字操作中の不具合について||動作確認しました。完了|
|[#40994](https://osdn.net/projects/ttssh2/ticket/40994)|新しいアイコンデザイン|永田|リリース直前にアイコン差し替え|
|[#43796](https://osdn.net/projects/ttssh2/ticket/43796)|インストーラの一時的な変更|永田|リリース直前の作業|

# その他
- ドキュメントを英訳できる人が不在
