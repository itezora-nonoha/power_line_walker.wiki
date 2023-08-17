
## FlutterでGoogleMapsを扱う

### import内容
`import 'package:google_maps_flutter/google_maps_flutter.dart';`

### GoogleMapクラスのプロパティ

#### mapType:
- 地図のタイプを変更する
  - MapType.normal（標準）
  - MapType.terrain（地形データ）
  - MapType.satellite（衛星写真）
  - MapType.hybrid（衛星写真＋地図情報）

#### Markers: Set<Marker>
- 地点アイコンを置く

#### polylines: Set<Polyline>
- 線を引く

#### polygons: Set<Polygon>
- 多角形を描画する

#### circles: Set<Circle>
- 円を描画する

### GoogleMapを用いたページのスクロール操作が上手くいかないとき

`webGestureHandling: WebGestureHandling.greedy,`を追加する

### コンストラクタ引数で「必須でない引数」を定義する

- requiredを外し、当該変数をNullable（?付き）で定義する。（名前付き引数の場合は{}で括る）

```
  AddPowerLinePoint({required this.title, this.latlng});
  final String title;
  LatLng? latlng;
```

### 参考演算子でWidgetを切りかえ

```
@override
  Widget build(BuildContext context) {
    return const Center(
      child: (true)?Text("a"):Text("b")
    );
  }
```


### jsonデータをMap<String, dynamic>に変換

```
import 'dart:convert';

String jsonRawData = '{"test":"value"}';
dynamic jsonData = json.decodejsonRawData 

```

### 変数の定義における`late`修飾子

- 遅延初期化
- 宣言後に初期化されるnon-nullable変数の宣言

> https://qiita.com/nukotsuka/items/66236723bf17c4574608
> https://dart.dev/language/variables#late-variables

### Mapを操作する

#### 定義

```
Map<String, String> frameworks = {
 'Flutter' : 'Dart',
 'Rails' : 'Ruby',
};
```

#### 長さの取得

```
frameworks.length
```

#### 追加

```
frameworks['React'] = 'JavaScript';
```

#### 削除（remove）

```
frameworks.remove('Rails'); 
```


#### 各要素に対して処理

```
frameworks.forEach((key, value) {
 print('$key --- $value');
});
```

### 他ページへの移動

```
      onTap: () => {
        Navigator.of(context).push(
          MaterialPageRoute(
            builder: (BuildContext context) => const PokeDetail(),
          ),
        ),
      },
```

> https://zenn.dev/sugitlab/books/flutter_poke_app_handson/viewer/step3
> [FlutterでWidget間やページ間でデータを共有する方法まとめ](https://qiita.com/meltyyyyy/items/b931f0fbdef26038fdbe)

### テキストをdoubleに変換

```
double val = double.parse('123.456');
```

### doubleをテキストに変換（小数桁数指定）

```
double val = 123.456
String str = val.toStringAsFixed(1)
```

> https://pregum-fox.hatenablog.jp/entry/2019/08/21/223900

### GoogleMapAPIとlocationライブラリで現在地を取得

[Flutter で Google Map に現在位置を表示する](https://qiita.com/kurararara/items/78709987460024b72b04)

### その他リンクメモ

#### FutureBuilderについて

- [[Flutter] FutureBuilderを使って非同期でWidgetを生成する](https://qiita.com/ysknsn/items/76c6326c74dc9059ff20)
- [【Flutter】FutureBuilderの正しい使い方](https://zenn.dev/dk96424/articles/be472304846f08)

#### Firestore
- https://zenn.dev/joo_hashi/books/ddceed5b07c26a/viewer/d0b930
- [やるぜ！Flutter！結局FirebaseだよFirestore編](https://qiita.com/apricotcomic/items/a657396d1c745e0a54c8)