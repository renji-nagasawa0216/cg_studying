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


## 2026-12-01 追加レビュー（前日の記録に対する追記）

### 修正履歴

前日のDraft PRを再開し、全11章と既存カードを読み直した。問題が見つかるたびに本文を修正し、連続合格のカウントをリセットした。

| コミット | 内容 |
| --- | --- |
| d45d748 | 1〜4章：前乗算アルファ、投影、法線と頂点対応、光の方向、BRDF、AA、スキニングの条件 |
| 96bc893 | 5〜8章：補色、素材のメタデータ、glTF、外積・A*、入力イベントと固定更新 |
| 6be7ecf | 9〜11章：アナログ入力、画角と移動方向、GPU処理方式、画像比較と検査の限界 |
| 5f8230e | 正投影・透視投影とUV展開の図解を改訂 |
| 9a5c9ee | CG-ARTS公開資料と再照合し、濃淡変換、曲線・曲面、環境・ソリッドテクスチャリング、自由形状変形を補足。Anki 13枚追加 |
| 933ecd9 | 形状スイープの保証範囲、クォータニオンの条件、制作工程の任意性、PSNRの最大値などの表現を最終修正 |

既存553枚を削除せず、18枚の定義・表現を修正し、13枚を追加。現行は566枚。

### 修正後の固定版に対する再レビュー

対象は `933ecd940e124b311939a8afbf53275aa17199bc` の教材・Anki・図解。前段で取得した全章の本文、更新差分、最終版の再取得結果に基づく。同じAIによる再評価であり、執筆者と完全に切り離された別のレビュー担当者による判定ではない。

- 第1巡：技術的正確性。定義・数式・条件・一般原理と製品固有仕様の区別、誤った保証や断定を反例の観点から全章確認。
- 第2巡：教材としての整合性。初学者向けの説明、概念間のつながり、要求範囲、図解と本文・カードの対応を全章確認。第1巡と同一の教材スナップショットを使用。

| 章 | 第1巡の重点 | 第2巡の重点 | 追加の修正必須事項 |
| --- | --- | --- | --- |
| 1 | 色・標本化・座標・投影 | 画像と形状、2D/3D/2.5Dの区別 | 両巡とも検出なし |
| 2 | 形状・トポロジー・材質・UV | 素材の構成と再利用、図との対応 | 同上 |
| 3 | 描画・反射・光輸送・AA | 形状と陰影の区別、方式と品質の関係 | 同上 |
| 4 | 補間・骨格変形・ウェイト | 画像列と骨格、動作再利用 | 同上 |
| 5 | 色と画面設計、表現の条件 | 人物・背景・可読性の判断 | 同上 |
| 6 | ファイル形式、変換、権利 | 原本・交換・実行資源の関係 | 同上 |
| 7 | ベクトル・回転・衝突・探索 | 数式の記号とゲームでの用途 | 同上 |
| 8 | 時刻、イベント、物理の責務 | 描画とゲーム状態、資源管理 | 同上 |
| 9 | 入力、投影、操作時の状態 | モバイルでの操作と見え方 | 同上 |
| 10 | 時間予算、圧縮、GPU、熱 | 性能の原因切り分け、品質との交換 | 同上 |
| 11 | 比較指標、構造検査の限界 | 1〜10章の知識を使う診断の索引 | 同上 |

ここでの「検出なし」は、今回の自己レビューで新たな修正必須事項を特定しなかったという意味であり、全命題の真偽を独立に証明したものではない。単なる機械的検査の合格回数とは区別する。

### 機械的な検査・資料の再照合

| 検査 | 結果 |
| --- | --- |
| Markdown 16ファイル、本文11章50節（約6.97万文字） | 構成、目次、内部リンク、画像参照、コードフェンスで検出事項0 |
| 要求範囲に対応する主要91語の章内存在確認 | 不足0（文字列確認であり、それ自体は説明品質の証明ではない） |
| Anki CSV 11ファイル・566枚 | 形式、空欄、表面30文字以内、章内用語対応、章内重複で検出事項0 |
| 図解 | 画像参照17、Mermaid 12。比較PNG 3枚を画像として確認、SVG 11点のソース・対応内容・タグの整合を確認 |
| 数値例 | sRGB 0.73535698、60 FPS 16.6667 ms、30 FPS 33.3333 ms、RGBA8 2048² 16 MiB、ASTC 6×6 約1.7847 MiB、PSNR 31.1411 dB等を再計算し一致 |

カードの章別枚数：69、85、103、42、34、43、51、37、26、46、30。

CG-ARTS公式のCGクリエイター・CGエンジニア検定のベーシック／エキスパート出題範囲PDF（計4ページ）を再取得し、ページの表示と公開CG技術体験教材目次を再確認。glTF規格、Godot 4.6の描画方式、Godot 4.5の入力・物理補間、Apple Metalのタイル処理、ASTC、PBRTの反射、Blenderの格子変形、GIMPの階調変換なども修正箇所の根拠と照合した。試験対策として全出題細目を網羅するという意味ではない。

### 終了条件と残る制約

今回の範囲の自己レビューは修正後に2巡行い、新規の修正必須事項を検出しなかった。独立した別エージェントによるブラインドレビュー、全参考文献の全命題単位の照合、全図のGitHubブラウザ実表示、Ankiアプリでの実インポートは未実施。バイアスの完全排除や誤りゼロは保証しない。前日の未達記録は履歴として残す。mainは変更せず、PR #2に成果を保存する。
