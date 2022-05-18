# SharedPreference
## 基本データ
|設定データ名|アクセスモード|
|:-:|:-:|
|preference|MODE_PRIVATE|

|キー|型|役割|
|:-:|:-:|:-:|
|token|String|IIJ mioアクセストークン|
|useMBOnly|Boolean|トークン残量表示でMB単位で表示する|
|showPhoneNumber|Boolean|ナビゲーションドロワーに電話番号を表示する|
|expandAllGroup|Boolean|ExpandableListViewのすべてのGroup（親要素）を展開する|
|couponCache|String|取得した最新のクーポンステータス情報のJSON文字列|
|packetLogCache|String|取得した最新のデータ利用量情報のJSON文字列|

## SIM表示名データ
最大レコード数はSIMの数

|設定データ名|アクセスモード|
|:-:|:-:|
|simNamePreference|MODE_PRIVATE|

|キー|型|役割|
|:-:|:-:|:-:|
|hdzサービスコード（SIM固有）|String|ユーザがSIMに付けた名前|


設定データ名，キーは simple-mio/app/src/main/res/values/strings.xml に記述．