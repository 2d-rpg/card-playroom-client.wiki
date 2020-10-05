# card-game-simulator wiki

## Release Note

Jump to [here](https://github.com/2d-rpg/card-game-simulator/wiki/Release-Note)!

## Meeting Log

Jump to [here](https://github.com/2d-rpg/card-game-simulator/wiki/Meeting-Log)!

## How to debug

1. スマホorタブレットにExpoアプリ([iOS](https://apps.apple.com/jp/app/expo-client/id982107779), [Android](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=ja))をインストールする
2. Expoアカウントを作成し，ログインする
3. [Docker](https://www.docker.com/get-started)をPCにインストールする
4. VS Codeに拡張機能[Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)をインストールする(おそらく前回のDixit開発時に入れているはず)
5. VS CodeでcardGameSimulatorを開いた状態で，画面左下にある緑のボタンを押して，`Remote-Containers: Reopen in Container`を選択するとdockerのセットアップが始まるので，終わるまで待つ
6. VS Code上でターミナルを開き，`yarn install --frozen-lockfile`を実行してnode modulesをインストールする
7. `expo start`を実行して，`Expo DevTools is running at http://localhost:19002/`となってると思うので，`cmd + クリック`でブラウザから開く
8. 開いたブラウザ上のページで左のサイドバー(白い部分)にある`CONNECTION`がデフォルトでは`LAN`になっていると思うので，そこを`TUNNEL`を選択するとビルドが始まるので，終わるまで待つ
9. ビルドが終わったら，iPhoneのカメラからQRコードを読み取って，Expoアプリで開くとアプリのデバッグが可能となる
10. その後，VS Code上でApp.tsxのTSX内をいじれば(例えば\<TEXT\>タグを複製するなど)，iPhone上の画面も変わり，リアルタイムでプレビューが可能となる