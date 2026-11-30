# 重心座標・乱数・ノイズ

2D・3D共通。形状、画像、手続き型生成、再現性をつなぐ数学です。

バリセントリック座標（barycentric coordinates、重心座標）は三角形内外の点を頂点A、B、Cの重みで表します。P = uA + vB + wC、u + v + w = 1。非退化な三角形の内部なら各重みは非負です。頂点色、UV、法線等の補間や三角形内判定に利用できます。透視投影後の画面空間では属性に応じて透視補正が必要です。

疑似乱数生成器（PRNG）は内部状態から値の列を生成します。シードは状態を初期化するための値であり、同じアルゴリズム、同じ入力と呼び出し順なら同じ列を再現できます。アルゴリズムの変更、並行実行、浮動小数点演算の差などにより成果物全体の一致は保証されません。生成対象ごとに独立したシードを持たせる方法もあります。

ノイズ関数（noise function）は座標に対応した擬似ランダムな値を返し、近傍の値を滑らかに関連させる方式があります。Perlin noise、Simplex系ノイズ、セルラーノイズ（Worley系）などが例です。周波数、振幅、オクターブを組み合わせることで地形や布・汚れの模様を変化させられます。一様乱数の各画素独立の値とは見え方が異なります。

関連：[座標変換](transforms.md)・[素材の制作](../06_asset_pipeline/asset-authoring.md)。

参考：[Godot: FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html)、[Godot: RandomNumberGenerator](https://docs.godotengine.org/en/stable/classes/class_randomnumbergenerator.html)。
