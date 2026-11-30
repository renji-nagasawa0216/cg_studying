# 表情・リップシンク・二次運動

フェイシャルアニメーション（facial animation）は眉、目、口、頬などの変形で表情を作る技術です。3Dでは顔の骨格やブレンドシェイプ、2Dでは画像差し替え、パーツ移動、変形メッシュを使用できます。表情の組合せによって意図しない形が生じる場合は補正形状や同時使用制約が必要です。

リップシンク（lip sync）は音声や発話情報を口の動きに対応付けます。音素（phoneme）は音の区別、ビジーム（viseme）は見た目の口形の区別です。複数の音素が同じ口形に対応することがあり、時刻、前後の発話、言語、表情によって動きが変わります。

セカンダリモーション（secondary motion）は主動作に追従する髪、衣服、装備等の動きです。キーアニメーション、ばね、物理シミュレーションなどで作れます。揺れの振幅、減衰、慣性によってキャラクターの重量感が変わります。

クロスシミュレーション（cloth simulation）は布の伸縮・曲げ・重力・衝突を近似します。布の分割、拘束、時間刻み、衝突形状により貫通と計算量が変化します。事前計算してキャッシュに記録する方式と実行時に計算する方式があります。固定ポーズで適合した衣服でも移動や急な姿勢変更時に干渉することがあります。小画面では簡易骨格や事前作成モーションの方が適する場合もあります。

関連：[骨格とスキニング](deformation.md)・[時間とブレンド](timing.md)・[構造検証](../11_visual_qa/structure.md)。

参考：[glTF 2.0仕様（morph targets）](https://raw.githubusercontent.com/KhronosGroup/glTF/main/specification/2.0/Specification.adoc)、[VRM仕様（表情等）](https://github.com/vrm-c/vrm-specification)、[Blender: Cloth](https://docs.blender.org/manual/en/latest/physics/cloth/introduction.html)。
