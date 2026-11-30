# 教科書再構成・調査記録（2026-11-30）

## 対象と方針

一般IT（FE・AP・SC相当）の知識を持つCG初学者向け。第1章から順に読める11章の本文とし、定義・必要性・例・仕組み・用途・制約を対応させた。旧章ディレクトリは削除し、技術選定索引は第11章へ移した。既存のAnkiカード528枚を維持し、定義の修正と25枚の追加を行った。素材制作・実行・描画・評価の区別を維持した。

## CG-ARTS公式資料との対応

2026-11-30に次の公式出題範囲PDFを取得し、本文と各ページの紙面を確認した。

- [CGエンジニア検定 出題範囲](https://www.cgarts.or.jp/wp-content/uploads/2025/03/ce_testrange.pdf)（エキスパート、ベーシック）
- [CGクリエイター検定 出題範囲](https://www.cgarts.or.jp/wp-content/uploads/2025/03/cc_testrange.pdf)（エキスパート、ベーシック）
- [CG技術体験教材 公開目次](https://www.cgarts.or.jp/v1/book/tmlist/cgexp/contents.html)
- [公式過去問題一覧](https://www.cgarts.or.jp/kentei/past_download/)

| 公式の領域（要約） | 対応章 | 扱い |
| --- | --- | --- |
| エンジニア：カメラ、画像、座標、描画処理 | 1、3、7 | 基礎とゲームへの応用 |
| エンジニア：形状、境界表現、曲線、曲面、体積 | 2 | 主な表現方式と使い分け |
| エンジニア：隠面、反射、影、マッピング、大域照明、非写実 | 2、3 | 基本原理・リアルタイムの制約 |
| エンジニア：アニメーション、画像処理、可視化、撮影と計算 | 1、4、7 | 主要概念。映像合成は概要 |
| エンジニア：システム、入出力、知覚、知財・セキュリティ、歴史 | 1、5、6、8、10 | ゲーム開発に関係する部分。一般ITと重なる項目、機器・歴史の細部は対象外 |
| クリエイター：CGの基本、表現、写真、編集 | 1、5 | 画面設計、撮影・色の概念。実写制作の実務細目は対象外 |
| クリエイター：モデリング、リギング、動作、シーン構築 | 2、3、4、5 | 主な制作技法と仕組み |
| クリエイター：リアルタイムCG、制作工程、規格、数理造形 | 2、6、7、8、10 | ゲームへの転用を重視 |
| クリエイター：知的財産権 | 6 | 素材の権利と利用条件。法制度の細目は対象外 |

公開過去問は2026年前期のエンジニア・ベーシックの一部と解答、およびエキスパートの一部のテキストを確認した。全問題・解説の取得はできていない。公式書籍紹介ページ4冊分と公開目次の一部を確認したが、市販教科書の全文や未公開解説を取得したわけではない。本教材は検定対策書ではなく、試験範囲を知識体系の網羅性の手掛かりとして用いる。

## 検定外を含む根拠資料

以下は実際に本文または公開記述を参照した代表的な資料。各章末にも参考資料を配置した。

| 対応章 | 資料・確認箇所 |
| --- | --- |
| 1、3、7 | [PBRT 4th：Sampling Theory](https://www.pbr-book.org/4ed/Sampling_and_Reconstruction/Sampling_Theory)、[Projective Camera Models](https://www.pbr-book.org/4ed/Cameras_and_Film/Projective_Camera_Models)、[Transformations](https://www.pbr-book.org/4ed/Geometry_and_Transformations/Transformations) |
| 2、4、6、11 | [Khronos glTF 2.0仕様](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)（材質チャンネル、形状・スキン、アニメーション、座標・単位）、[glTF Validator](https://github.com/KhronosGroup/glTF-Validator)、[VRM仕様](https://github.com/vrm-c/vrm-specification) |
| 3 | [PBRT：Reflection Models](https://www.pbr-book.org/4ed/Reflection_Models)、[Light Transport I](https://www.pbr-book.org/4ed/Light_Transport_I_Surface_Reflection)、[Volume Scattering](https://www.pbr-book.org/4ed/Volume_Scattering)、[Godot描画方式](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html) |
| 4、6 | [Godot 2D sprite animation](https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html) |
| 5、9 | [WCAG 2.2の文字コントラスト解説](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)（ウェブ向け）、[Xbox Accessibility Guidelines](https://learn.microsoft.com/en-us/xbox/accessibility/guidelines)（ゲーム向け） |
| 7 | [Box2D Collision](https://box2d.org/documentation/md_collision.html)、[Godot FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html) |
| 8 | [Godot Physics interpolation](https://docs.godotengine.org/en/stable/tutorials/physics/interpolation/physics_interpolation_introduction.html)、[Nodes and scene instances](https://docs.godotengine.org/en/stable/tutorials/scripting/nodes_and_scene_instances.html)、[Background loading](https://docs.godotengine.org/en/stable/tutorials/io/background_loading.html)、[Unity Prefabs](https://docs.unity3d.com/Manual/Prefabs.html)、[Unreal Level Streaming](https://dev.epicgames.com/documentation/en-us/unreal-engine/level-streaming-in-unreal-engine) |
| 10 | [Godot Optimization](https://docs.godotengine.org/en/stable/tutorials/performance/general_optimization.html)、[Pipeline compilations](https://docs.godotengine.org/en/stable/tutorials/performance/pipeline_compilations.html)、[Android ADPF](https://developer.android.com/games/optimize/adpf)、[Arm ASTC Encoder](https://github.com/ARM-software/astc-encoder)、[Apple WWDC26 Metal games](https://developer.apple.com/videos/play/wwdc2026/388/?time=1138) |
| 11 | [SSIM原著の公開抄録](https://pubmed.ncbi.nlm.nih.gov/15376593/)、[LPIPS著者実装](https://github.com/richzhang/PerceptualSimilarity) |

Blender公式マニュアルの一部は検索結果の公開抜粋のみ確認、OpenCV公式本文は403のため取得不可。参考資料のすべての節・本文の全命題を個別に照合したことを意味しない。公式資料の大分類と公開資料に基づく重点的な照合を行った。製品・版に固有の仕様を一般原理と区別した。図は自作概念図と既存比較画像を利用した。

## レビュー記録

執筆後の読み返しで、未定義用語、見出しの二重化、カードと本文の用語差、被写界深度の定義、座標・描画処理の説明順、衝突判定の例などを修正した。連続合格の判定対象は修正後の版とする。同じAIによる自己レビューであり、独立した第三者レビューや完全なバイアス排除は保証できない。

後続の検査では、座標系の手系の表記漏れ、AABBを必ず最小とする誤解、視野角と遠近感の関係などを修正した。レビューは修正ごとに合格の連続回数をリセットする。内容を全命題単位で一次資料照合した独立レビューとは異なる。

## 最終検査と未達項目

検査対象コミット: `e313f2feccfd4c4d0c9ffd6940220c4d5c04b004`（この記録の追記前の教材・Anki版）。

| 検査 | 結果 |
| --- | --- |
| 全Markdown 16ファイルの構造、章・節番号、目次、内部リンク、画像参照、コードフェンス | 検出事項0。11章・50節・画像参照17・Mermaid 12 |
| 各章の具体例・図解の存在 | 全11章に存在 |
| 全Anki CSVの再取得・形式、表面30文字以内、章内用語の表記一致 | 553枚、検出事項0（文字列照合。定義の意味的正しさまでは保証しない） |

上記は最後の本文修正後の異なる観点の検査であり、同一のAIによる自己レビューを含む。ユーザー指定の「バイアスのない状態で全内容を2〜3周連続で問題なしと判定」は達成済みとみなさない。全命題の独立した事実確認、すべての図のブラウザ描画、全カードの実インポートは未実施。独立レビューの未達を理由としてDraft PRで提出し、mainは変更しない。
