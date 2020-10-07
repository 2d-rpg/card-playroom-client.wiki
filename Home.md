# Card Game Simulator Wiki

[![Release](https://img.shields.io/github/v/release/2d-rpg/card-game-simulator?include_prereleases)](https://github.com/2d-rpg/card-game-simulator/releases)
[![PullRequest](https://img.shields.io/github/issues-pr/2d-rpg/card-game-simulator?logo=github)](https://github.com/2d-rpg/card-game-simulator/pulls)
[![Discord](https://img.shields.io/discord/761085962724966423?logo=discord)](https://discordapp.com/api/guilds/761085962724966423/widget.json)

## <img src="https://user-images.githubusercontent.com/42469701/95277873-d27ed000-0889-11eb-8539-3ae48a466ed1.png" width="20px"> Release Note

Jump to [here](./Release-Note)!

### Release Note Template

```markdown
## [v0.<minor>.<build>](../v0.<minor>.<build>) (TBD)

- [<title> (develop ← feature/<feature name>) #<number>](../pull/<number>)

    - <detail>
```

リリースノートに関しては，wikiではなく，[Releases](https://github.com/2d-rpg/card-game-simulator/releases)の方に全部書いてしまってもいいかなと思ってます

## <img src="https://user-images.githubusercontent.com/42469701/95277877-d6125700-0889-11eb-8835-e3875f7275d8.png" width="20px"> Meeting Log

Jump to [here](./Meeting-Log)!

### Meeting Log Template

```markdown
## DD/MM/2020

- Attendees: bana118, nonofefe, YasuakiYoshii and wabetarou
- Done: 
    - ???
- Todo:
    - ???
```

## <img src="https://user-images.githubusercontent.com/42469701/95277884-dca0ce80-0889-11eb-883e-b1bbcaf33030.png" width="15px"> How to create Pull Request

1. 今回は機能ごとにブランチを作るので，各機能がキリの良いところで完成したら順次プルリクエストを投げてください
2. 最新のコミットを忘れずに行い，pushする
3. `New pull request` から作成し，題名は `${主に何をやったか} (develop ← feature/${機能名})`にする
4. プロジェクト内の他の3人をreviewerに入れる
5. descriptionに，何をやったかを箇条書きで書く(コミットと対応付けるとなお良い)
6. reviewerに指摘された部分を修正後，基本的に全員が動作確認を行い，approveされたらマージを行う
7. マージ後，developブランチのコミットにリリースのタグ付けを行う
    1. `git tag -a <tag-name> <commit-hash> -m "message"`でタグ付を行い
    2. `git push origin --tags`でリモートに共有する
    - `git tag -d <tag-name>`でタグの削除ができる
    - 例: `git tag -a v0.0.0 703ab71 -m "Initial release"`
8. [Release Note](./Release-Note)に追記する(書き方は既に書かれている過去のものを参考にすると良い)

## <img src="https://user-images.githubusercontent.com/42469701/95278772-ea575380-088b-11eb-96e7-61443c2b10d1.png" width="20px"> How to debug

1. スマホorタブレットにExpoアプリ([iOS](https://apps.apple.com/jp/app/expo-client/id982107779), [Android](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=ja))をインストールする
2. Expoアカウントを作成し，ログインする
3. [Docker](https://www.docker.com/get-started)をPCにインストールする
4. VS Codeに拡張機能[Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)をインストールする(おそらく前回のDixit開発時に入れているはず)
5. VS Codeでcard-game-simulatorを開いた状態で，画面左下にある緑のボタンを押して，`Remote-Containers: Reopen in Container`を選択するとdockerのセットアップが始まるので，終わるまで待つ(2回目以降は，ターミナルから`code ${card-game-simulatorリポジトリのフォルダ}`でVS Codeを開くと，右下に`Reopen in Container`とリコメンドが出るのでそれを選択する)
6. VS Code上でターミナルを開き，`yarn install --frozen-lockfile`を実行してnode modulesをインストールする
7. (2回目以降はここから)`expo start`を実行して，`Expo DevTools is running at http://localhost:19002/`となってると思うので，`cmd + クリック`でブラウザから開く
8. 開いたブラウザ上のページで左のサイドバー(白い部分)にある`CONNECTION`がデフォルトでは`LAN`になっていると思うので，そこを`TUNNEL`を選択する(手順7で`expo start --tunnel`にすると直接`TUNNEL`にできる)
9. iPhoneのカメラからQRコードを読み取って，Expoアプリで開くとビルドが始まりアプリのデバッグが可能となる(2回目以降はQRを読まずとも．Projectsタブの`RECENTLY OPENED`またはProfileタグの`PUBLISHED PROJECTS`からできる)
10. その後，VS Code上でApp.tsxのTSX内をいじれば(例えば\<TEXT\>タグを複製するなど)，Expoアプリ上の画面も変わり，リアルタイムでプレビューが可能となる