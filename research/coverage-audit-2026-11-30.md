# 網羅性監査と補完（2026-11-30）

対象: 既存 main のコミット `4bb69f00d27842afcc17582be436a7218bb9f20b`。11章を維持し、説明量の増大ではなく、技術選定・原因分析に必要な概念の欠落を補完した。既存の本文・図は削除していない。

## CG-ARTS 公式資料の確認

以前の実行環境では接続できなかったが、今回のウェブ閲覧では次の公式PDFを取得し、両級の各ページを表示して確認した。

- [CGエンジニア検定出題範囲](https://www.cgarts.or.jp/wp-content/uploads/2025/03/ce_testrange.pdf)（紙面 p.4 エキスパート、p.5 ベーシック）
- [CGクリエイター検定出題範囲](https://www.cgarts.or.jp/wp-content/uploads/2025/03/cc_testrange.pdf)（紙面 p.6 エキスパート、p.7 ベーシック）

次の対応は公式の大分類と教材の関係を要約したもので、個々の追加用語が特定の級に出題されると認定したものではない。教科書全文・全過去問・検定の全範囲は未照合。

| 公式範囲に関係する知識 | 対応章 | 補完 |
| --- | --- | --- |
| デジタル画像・座標・画像の変換 | 01、07 | 標本化、量子化、画像処理 |
| 形状の数値表現・曲面・立体の生成 | 02 | ソリッド、境界表現、体積、生成方式 |
| 描画・光の計算・合成 | 03 | 間接光、体積、コンポジット |
| 動き・キャラクターの変形 | 04 | 顔、二次運動 |
| デザイン・撮影・色・文字 | 05、09 | 形状言語、文字、色調整 |
| 制作・規格・権利・CGシステム | 06、08、10 | 原本と派生素材、資源管理 |
| ゲーム固有の知識・自動評価 | 08〜11 | 検定だけでの網羅を主張せず独自補完 |

実写撮影の詳細、歴史、映像編集専用技法、入出力機器の詳細などは、今回のゲーム開発技術リファレンスの目的上優先度を下げた。

## 追加教材

- [画像処理・標本化・量子化](../docs/01_fundamentals/image-processing.md)
- [形状表現・ソリッド・手続き型生成](../docs/02_modeling/shape-representations.md)
- [キャラクターの共通化・パラメトリック制作](../docs/02_modeling/character-construction.md)
- [リアルタイム描画方式・間接光・ボリューム](../docs/03_rendering/lighting-methods.md)
- [エフェクト・コンポジット・レンダーパス](../docs/03_rendering/effects-and-passes.md)
- [表情・リップシンク・二次運動](../docs/04_animation/facial-and-secondary.md)
- [形状言語・文字・色による演出](../docs/05_art_direction/visual-language.md)
- [DCC・派生素材・プロシージャルテクスチャ](../docs/06_asset_pipeline/asset-authoring.md)
- [重心座標・乱数・ノイズ](../docs/07_game_math/interpolation-and-noise.md)
- [インスタンス・ストリーミング・VFX](../docs/08_game_engine/instances-and-streaming.md)
- [アクセシビリティ・バランス・導入](../docs/09_game_design/accessibility-and-balance.md)
- [シェーダーコンパイル・GPU変形](../docs/10_optimization/shader-and-deformation-cost.md)
- [中間出力による原因分析・品質の限界](../docs/11_visual_qa/render-diagnostics.md)

## 根拠と限界

補足資料末尾の参照先は、公式検定資料、公式技術文書、公開技術書、既存教材の参照規格を中心とした。CG-ARTSの出題範囲は範囲確認用であり、個別技術の原理を説明する一次資料とは区別した。一般的な技術説明・比較は独自に記述したもので、各主張の網羅的な一次資料照合や実装検証までは行っていない。製品名は具体例であり、採用や動作保証ではない。図・実行サンプル・学習計画・PoCは追加していない。
