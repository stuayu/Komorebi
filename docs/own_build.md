# 自ビルド版 (stuayu-main)

このブランチだけの内容です。本家へ出す `features/*` / `fix/*` ブランチには入れません。
本家向けの変更は `features/*` 側で作り、こちらへマージします(逆方向には入れない)。

## 署名鍵

`local.properties`(git 管理外)に書くと、release ビルドがその鍵で署名されます。

```
komorebi.storeFile=<鍵ファイルの絶対パス>
komorebi.storePassword=<パスワード>
komorebi.keyAlias=<別名>
komorebi.keyPassword=<パスワード>
```

鍵ファイルとパスワードは必ず別の場所にも控えてください。失くすと上書き更新できる APK を作れなくなります。
鍵はリポジトリに入れないでください。

## 自動更新

更新元は `stuayu/Komorebi` の `stuayu-main` ブランチの `version.json` です。新しい版を出す手順:

1. `app/build.gradle.kts` の `versionCode` を上げる
2. `./gradlew :app:assembleRelease` でビルドする(**毎回同じ鍵**で署名する。鍵が違うと上書きできない)
3. GitHub Releases にタグ `stuayu-<versionCode>` を作り、Universal APK を
   `Komorebi-universal-release.apk` の名前で添付する
4. `version.json` の `versionCode` / `apkUrl` を更新して push する(`beta` 側も同じ内容にする)
