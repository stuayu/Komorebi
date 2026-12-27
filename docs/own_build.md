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

## CI と自動更新

`stuayu-main` に push すると `.github/workflows/own-release.yml` が APK を作り、
プレリリース `stuayu-latest` の中身(APK と `version.json`)を差し替えます。
初回の手動インストールには短縮 URL https://is.gd/komorebi_tv (Universal APK)が使えます。
アプリの更新元はこの `version.json` です。`versionCode` は `1000 + 実行番号` になります。

署名には次の Secrets を使います(Variables は暗号化されないので使わないこと)。

| 名前 | 内容 |
|---|---|
| `KOMOREBI_KEYSTORE_BASE64` | 鍵ファイルを base64 にしたもの |
| `KOMOREBI_KEYSTORE_PASSWORD` | 鍵ファイルのパスワード |
| `KOMOREBI_KEY_ALIAS` | 鍵の別名 |
| `KOMOREBI_KEY_PASSWORD` | 鍵のパスワード |

手元でビルドした版は `versionCode` が 20 なので、CI 版の更新通知が出ます。
CI 版から手元の版へ戻すには、一度アンインストールする必要があります。
