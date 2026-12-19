# Changelog

## 0.6.0

### 破壊的変更

- `BrowserName`型から`"line"`を削除しました。Android版LINEを判定するには、`checkBrowser()`の戻り値の`inAppBrowser`が`"line"`かどうかを見てください。
- Android版LINEでも、`browser`、`renderingType`、`version`を通常のブラウザと同じ条件で判定するようになりました。そのため、`version`はLINEアプリのバージョンを返さなくなりました。
- `BrowserInfo`型に必須のプロパティ`inAppBrowser`を追加しました。この型のオブジェクトを自分で作る際、アプリを判別できない場合は`inAppBrowser: null`を指定してください。

### 追加

- `checkBrowser()`の戻り値に`inAppBrowser`を追加しました。アプリ内ブラウザで開かれているときにそのアプリを示します。

### 修正

- iOS版Edgeの`renderingType`を`"chromium"`から`"webkit"`に修正しました。
