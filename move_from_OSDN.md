[元ページ](https://osdn.net/projects/ttssh2/wiki/GitHub)から移動・現在はこちら（GitHub）がマスタ・OSDN 側は編集しないでください

# 機能の比較・検討

| | OSDN | GitHub | |
|-|------|--------|-|
| リポジトリ | CSV, SVN, Git | Git<br>PRやWebでのマージ機能がある | |
| BTS | ticket<br>アカウントなしで書き込み可能<br>チケットタイプ・状況・コンポーネント・マイルストーン・優先度・重要度・解決法といった属性がある | issue<br>書き込みにはアカウントが必要<br>Open/Close, Assignee, Label, Project, Milestone がある。 | 状況 -> Open/Close<br>担当者 -> Assignee<br>マイルストーン -> Milestone<br>その他はラベルへ？ |
| リリース | リリース機能 | リリース機能<br>リリースを作るには、対応するtagが必要 | OSDNでの過去のリリースバイナリは確保済み |
| ML | 有 | 無 | MLだけはOSDNを継続？<br>過去ML(teraterm,devel)のアーカイブ置き場（OSDNのプロジェクトサイトを検討していた）も考えると独自ドメインもあり？ |
| wiki | 有 | 有<br>リポジトリ単位 | 記事単位で「メンバのみ閲覧可」にはできない。パスワードなどを共有するためには、それ用の「プライベートリポジトリ」を作る必要がありそう。 |
| storage | 有 | 無<br>issueへの添付で代替可能<br>exeファイルの添付はできない | |
| CIツール | 無<br>別でAppVeyorを使用中 | 有<br>保持は90日間 | AppVeyorで継続？ |
| プロジェクトサイト | 有 | 有 | 公式サイトの移転はおおごとという認識<br>[リポジトリの/](https://docs.github.com/ja/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)を公開するので、manual/4,manual/5,manualはsubmoduleになる？<br>GitHub Pagesでは index.html.ja/en ができなそう<br>OSDNから.htaccessでのリダイレクトは可能<br>OSDNではプロジェクトを「archived」にできない<br>OSDNのプロジェクトトップページは編集できるので、移転先の表示はできる |
| その他 | たびたび[メーリングリストが不通になる](https://osdn.net/projects/support/ticket/43384)<br>たびたびリポジトリに[アクセスできなくなる](https://osdn.net/projects/support/ticket/44013)<BR>[サポートticket](https://osdn.net/projects/support/ticket)への反応が全くない<BR>アナウンスが全くない | 落ちることもある | |

# 検討事項

## リビジョンへの言及（リンク）
- 既存コミットログから
  - 今までのをある程度変換するツールが作成された
- issue からリビジョンへの言及
  - （今までと逆だが）コミットログに issue の # を書くと issue 側に出てくる
  - コミットログに PR の # を書いても同様か？
- Gitではコミットハッシュへの言及はあまりされないらしい
  - PRより細かい言及をしまくっているのだが、どう代替するのか？
    - squash などをしなければコミット（ハッシュ）が消えることはない？

## ticketへの言及（リンク）
- 既存コミットログから
  - 今までのをある程度変換するツールが作成された
- issue から issue, コミットログから issue への言及は # で可能

## Gitの使い方
- ブランチの使い方
- プロジェクトメンバーのコミット・レビュー・マージの仕方
- 外部から PR を受けたときのレビュー・マージの仕方