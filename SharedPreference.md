# SharedPreference
|設定データ名|アクセスモード|
|:-:|:-:|
|preference|MODE_PRIVATE|

|キー|型|役割|
|:-:|:-:|:-:|
|token|String|IIJ mioアクセストークン|
|useMBOnly|Boolean|トークン残量表示でMB表示のみ行う|
|couponCache|String|取得した最新のクーポンステータス情報のJSON文字列|
|packetLogCache|String|取得した最新のデータ利用量情報のJSON文字列|

設定データ名，キーは simple-mio/app/src/main/res/values/strings.xml に記述．