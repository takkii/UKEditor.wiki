### 仕様

※ 再公開 2023/03/12

_更新日 : 2023/07/16_

#### PowerShellで動作

※ ユーザテストで確認している部分

```markdown
# 制限
・ SJISにエンコードを指定すれば漢字の文字化けしない
 ∟ UTF-8などでは、漢字が文字化けする。

・ 入力待ち不可 (端末上ではないため)

# UKEditorの更新を使うには
> cd UKEditorを保存する場所
> git clone git@github.com:takkii/UKEditor.git
> C:\Users\ユーザ名\UKEditor\UKEditor\bin\Release
 ∟ UKEditor.exeをタスクバー表示を押す。

・ UKEditorの更新、実行すると更新があるか、あれば更新します。
 ∟ 基本的には、ターミナル上でgitを操作してください。
 ∟ 時と場合により、UKEditor.exeを削除後「git pull origin main」を実行する必要があります。

# 利点
・ PowerShellから、起動できるように環境変数にPATHをつなぐ。
 ∟ 各スクリプトをテキストエディタ内で出力結果として書き込める→保存可能

※ プログラム実行時、出力結果を記録するような用途で使える。
※ 入力補完やデバッグ機能はないため、開発やテストは別エディタなどを使う。

・ 実行対象をコメント化もPowerShellが動くので可能。
・ 複雑な検索機能、zinbeijettなどで書き込めるので必要ない。

・ 最新、GitHubからクローンしプロジェクト内でgit pullをしてください。
```

> gem install [zinbeijett](https://github.com/takkii/zinbeijett)

※ zinbeiはアクセス権をプライベートにしました。zinbei2を使ってください。

#### 完了

- [x] PowerShellが動く ☑
- [x] テキストエディタとして使える ☑
- [x] 既存プログラムのライセンスを意識する ☑
- [x] PATHを指定、PowerShellでスクリプトを実行可 ☑
- [x] 実行結果をテキストエディタで保存可 ☑
- [x] 日めくりSharpとハローワールドを移植 ☑
- [x] 日めくり2、メッセージボックス内で表示可 ☑
- [x] PowerShell実行時、右端で改行するように変更 ☑

<s> PowerShellから実行できるワンランナーは実行可</s>

#### 進捗状況
- [x] 自前プログラムを組み込む
- [ ] 機能実装

#### ステータス

- [ ] 開発継続中

#### UKEditor、初期の動作

![UKEditor](https://github.com/takkii/UKEditor/blob/main/image/UKEditor_20221115-154722.gif)