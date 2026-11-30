# エフェクト・コンポジット・レンダーパス

2D・3D共通の画像合成と、主に3Dの中間情報を利用する描画を扱います。

パーティクルシステムは多数の要素の発生位置、速度、寿命、大きさ、色などを時間発展させる仕組みです。煙、火花、雨などに利用されます。CPUまたはGPUで状態を更新し、板状画像（ビルボード）やメッシュ等で描画します。画面を覆う半透明粒子は数が少なくてもオーバードローを増やします。ソフトパーティクルでは深度を利用して壁などとの交差をなじませます。

デカール（decal）は傷、血痕、汚れ等の画像や材質情報を既存の表面に重ねます。投影方式、別メッシュ、UVへの焼き込みなどがあり、動くキャラクターへの追従や曲面の歪みが異なります。2Dでは背景やキャラクターに重ねる画像レイヤーが類似の役割を持ちます。

## パスと合成

レンダーパス（render pass）は影、表面、合成などの描画処理単位、AOV（arbitrary output variable）はレンダラーから取り出す補助出力です。両者は同義ではありません。コンポジット（compositing）は複数の画像やマスクを色・透明度・深度などに従って組み合わせる処理です。

| 出力例 | 表すデータ | 用途 |
| --- | --- | --- |
| Beauty / Combined | 最終的な色 | 全体外観 |
| Depth | 距離や深度（規約に依存） | 遮蔽・被写界深度・形状の比較 |
| Normal | 法線方向 | 輪郭抽出・陰影の原因分析 |
| Albedo / Base color | 材質の基本色など | 光による変化と素材色の分離 |
| Object / Material ID | 対象を識別する値・マット | 部位別の画像分析・合成 |
| Motion vectors | 画面上での前後フレーム間の変位等 | 時間方向の描画処理 |

中間出力の定義はレンダラーで異なり、すべての出力を単純加算して最終色が再現できるわけではありません。法線の座標系、深度の線形性、IDの補間、アルファ規約、露出前後を区別します。Cryptomatteは複数の対象の被覆を保持して合成用マットを取り出す方式の例です。リアルタイムエンジンで同じ出力が得られるとは限りません。

関連：[画像処理](../01_fundamentals/image-processing.md)・[中間出力による品質評価](../11_visual_qa/render-diagnostics.md)。

参考：[Godot: Particle systems](https://docs.godotengine.org/en/stable/tutorials/3d/particles/index.html)、[Godot: Using decals](https://docs.godotengine.org/en/stable/tutorials/3d/using_decals.html)、[Blender: Passes](https://docs.blender.org/manual/en/latest/render/layers/passes.html)。
