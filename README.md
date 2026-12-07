# 箱根駅伝 3Dコースビュー（非公式）

箱根駅伝の全10区間を3Dの街並みの中で走るように眺める、個人・非商用のビューアです。大会主催者とは関係ありません。

公開ページ: https://tsukky0430.github.io/hakone-ekiden-3d/

- 3D景観: Google Photorealistic 3D Tiles（Cesium ion 経由、無料枠は月1,000回の起動まで）
- 経路: © OpenStreetMap contributors（Valhalla / FOSSGIS で経路計算し、公開情報をもとに再構成）
- 標高: 国土地理院 標高タイルを加工して作成
- 描画: CesiumJS

`index.html` 1枚で動きます。コースは実際の走行ラインと数十メートルずれる箇所があります。
