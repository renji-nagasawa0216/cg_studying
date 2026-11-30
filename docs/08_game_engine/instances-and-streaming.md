# インスタンス・ストリーミング・VFX

2D・3D共通。再利用可能なデータ定義、実行時の個体、描画用インスタンスは別概念です。

プレハブ（prefab）や再利用可能なシーンは、キャラクター、敵、扉、UI等の構造と初期設定をテンプレートとして保持します。インスタンス化により同じ定義から複数の個体を作ります。インスタンスごとの状態（体力や位置）と、共有する資源（画像や材質等）を区別します。例えばGodotのPackedSceneはこの考え方の一つの実装です。GPUインスタンシングは描画処理の最適化であり、プレハブとは別です。

レベルストリーミングは世界を区画に分けて、必要な範囲の資源を読み込み、不要な範囲を解放する設計です。読み込み・デコード・GPU転送とゲームオブジェクトの生成は別の段階であり、非同期読み込みだけでは処理停止を防げません。永続する進行状態と、再生成できる表示物も区別します。

オブジェクトプールは頻繁に生成・破棄する個体を再利用する仕組みです。弾、粒子、表示効果などに使えますが、状態、イベント登録、タイマー等を初期化しないと前回の状態が残ります。未使用個体もメモリを消費するので、常に速いとは限りません。

VFX（visual effects）システムは粒子、デカール、画面効果、タイミングなどをまとめて演出を作ります。戦闘上の命中判定や状態変化を演出そのものに依存させるかは、ゲームロジックと表示の責務に関わります。

関連：[シーンと資源](systems.md)・[エフェクトとパス](../03_rendering/effects-and-passes.md)・[モバイルの負荷](../10_optimization/mobile.md)。

参考：[Godot: Nodes and scene instances](https://docs.godotengine.org/en/stable/tutorials/scripting/nodes_and_scene_instances.html)、[Godot: Background loading](https://docs.godotengine.org/en/stable/tutorials/io/background_loading.html)。
