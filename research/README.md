# 出典・調査記録

確認日 2026-11-30（日本時間）。調査の根拠と取得結果を記録しています。本文は [教材目次](../docs/) から独立して参照できます。

## CG-ARTS 検定

| 調査対象 | 公式掲載先 | 結果 |
| --- | --- | --- |
| CGクリエイター検定 ベーシック・エキスパート | [CGクリエイター検定](https://www.cgarts.or.jp/kentei/cc/) | プロキシの CONNECT が HTTP 403 |
| CGエンジニア検定 ベーシック・エキスパート | [CGエンジニア検定](https://www.cgarts.or.jp/kentei/ce/) | プロキシの CONNECT が HTTP 403 |

www なしのホストへの接続も拒否されました。これは実行環境で観測した結果です。公式ページの現行掲載内容、公開出題範囲、過去問・解答、公開教科書目次、公開学習教材とその他の公式資料はいずれも未確認です。どの章が各級の範囲に含まれるか、公開資料だけでどこまで原理を説明できるかも未確認です。以下は教材の現行構成と独立資料の確認結果です。

## 独立資料と教材の対応

| 章 | 取得・確認した情報 | 参照先 |
| --- | --- | --- |
| 1・2 | SVG の仕様作業、glTF 2.0 の材質・伝達関数・チャネル。粗さは G、金属度は B | [W3C SVG WG](https://github.com/w3c/svgwg) · [glTF 仕様本文](https://raw.githubusercontent.com/KhronosGroup/glTF/main/specification/2.0/Specification.adoc) |
| 3 | DXR のレイと加速構造、pbrt 第4版の資料・実装 | [DXR 仕様本文](https://raw.githubusercontent.com/microsoft/DirectX-Specs/master/d3d/Raytracing.md) · [pbrt-v4](https://github.com/mmp/pbrt-v4) |
| 4 | skin のジョイント順、inverseBindMatrices とアニメーション | [glTF 仕様本文](https://raw.githubusercontent.com/KhronosGroup/glTF/main/specification/2.0/Specification.adoc) |
| 5・9 | 画面情報の可読性を考える補助資料。WCAG はウェブの標準であり、ゲームシーン用の画風規格とは適用対象が異なる | [W3C WCAG](https://github.com/w3c/wcag) |
| 6 | 交換形式の仕様、実装と制作側の参照資料。Blender 日本語・英語マニュアルの内容は今回の環境で未確認 | [VRM 仕様](https://github.com/vrm-c/vrm-specification) · [OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD) · [Blender](https://github.com/blender/blender) · [PNG](https://github.com/w3c/png) · [libwebp](https://github.com/webmproject/libwebp) |
| 7 | 物理とナビゲーションの参照実装 | [Box2D](https://github.com/erincatto/box2d) · [Recast Navigation](https://github.com/recastnavigation/recastnavigation) |
| 8 | Godot の固定物理刻みと表示補間。記述例の挙動は資料の対象実装に依存 | [Godot 文書本文](https://raw.githubusercontent.com/godotengine/godot-docs/master/tutorials/physics/interpolation/physics_interpolation_introduction.rst) |
| 10 | ASTC のブロック寸法と設定、モバイル向け資料と API 仕様の入口 | [Arm ASTC](https://raw.githubusercontent.com/ARM-software/astc-encoder/main/README.md) · [Android ゲームサンプル](https://github.com/android/games-samples) · [Vulkan](https://github.com/KhronosGroup/Vulkan-Docs) |
| 11 | LPIPS は距離が小さいほど近い。glTF の構造検証の参照実装。SSIM 原著の取得はプロキシで拒否 | [LPIPS 著者実装](https://raw.githubusercontent.com/richzhang/PerceptualSimilarity/master/README.md) · [glTF Validator](https://github.com/KhronosGroup/glTF-Validator) |

この表のリンク先は公開応答を確認しました。仕様本文と参照実装の入口では確認の深さが異なります。glTF 2.0 の規格上の要件、製品のドキュメントにある特定実装、教材の一般原理を区別しています。Markdown の本文と図は独自に記述・生成しました。外部画像、公開試験資料、有料教材の内容は同梱していません。

## 図の比較条件

- surfaces は同じ平行投影、球の半径、カメラ、光、背景で比較。Matte が基準。Glossy は鏡面ローブを追加し、UV checker は拡散色に経緯度由来のチェッカーを適用。Wireframe は前面の格子を描いた概念図。
- lighting は背景、カメラ、球の材質と大きさを固定。Lower right は面内の光方向だけ反転し、Toon は Upper left の拡散応答を 4 値に量子化。
- sampling は同一の連続座標から三角形を各条件でサンプリング。最初の二つは 22 px、最後は 88 px を同寸のパネルへ最近傍拡大。8×8 SSAA は各軸に 8 倍の格子を取り、ボックス平均で基底解像度へ変換。
- SVG は図解用の手続き生成。商用レンダラーの製品比較を行った画像はありません。

## 追補

[2026-11-30 網羅性監査](coverage-audit-2026-11-30.md) でCG-ARTSの公式PDFを別の閲覧環境から確認し、不足概念を補完しました。上記の接続失敗記録は当初の調査の履歴として維持します。


## 教科書としての再構成（2026-11-30）

過去の調査結果は当時の接続状況を示す記録です。最新の調査範囲・制約・レビュー結果は [教科書再構成記録](textbook-reconstruction-2026-11-30.md) にまとめます。

## データフローを軸とした読解性の改善（2026-12-02）

[全章の改訂・レビュー記録](concrete-data-flow-2026-12-02.md) に変更理由、検査内容と制約を記録しました。
