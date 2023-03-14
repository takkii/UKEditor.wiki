### 仕様

※ 再公開 2023/03/12

_更新日 : 2023/03/13_

#### PowerShellで動作

※ ユーザテストで確認している部分

```markdown
# 制限
・ 漢字は文字化け (実行時、端末がSJIS環境のためと推測)
・ 入力待ち不可 (端末上ではないため)
```

> gem install [zinbei](https://github.com/takkii/zinbei) [zinbeijett](https://github.com/takkii/zinbeijett)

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

#### 途中
- [ ] 自前プログラムを組み込む
- [ ] 機能実装

#### ステータス

- [ ] 開発継続中

#### UKEditor、初期の動作

![UKEditor](https://github.com/takkii/UKEditor/blob/main/image/UKEditor_20221115-154722.gif)