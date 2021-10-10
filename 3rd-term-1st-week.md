# 今回のテーマ

2. 2D 開発と 3D 開発の違いを知る
2. カメラを考慮した 3D の特殊な動きを知る
3. Cinemachine を 3D で使う

# 準備

1. 新たに Unity のプロジェクトを作る
   1. テンプレートは 3D を選ぶ
   2. プロジェクト名は適切な名前を付けること
      - 適切な名前が思いつかない時は gamedev1-3d にするとよいでしょう

# 2D/3D の違い

## 主な違い

2D/3D では以下のような違いがある。

1. 2D ではスプライト（絵）を（キャラクターとして）動かしていたが、3D ではモデル（模型）を（キャラクターとして）動かす
   1. 3D では、モデルの表面にテクスチャ（絵）を貼り付けて表現する
2. 3D では光が必要になる (Lighting)
3. 遠近法を出すためにカメラは Perspective にすることが多い
   1. 3D でも Orthographic にすることはある
4. 以下のコンポーネントやそれに関連するクラスなど、2D と 3D で別々のコンポーネント（クラス）を使うケースがある
   - Rigidbody
   - Collider
   - Physics
   - Raycast
   - Effector
   - Joint
   - Texture

## プロジェクト テンプレートの違い

プロジェクト テンプレートの 2D/3D は Project Settings > Editor から Default Behavior Mode を変更することで切り替えることができる。2D と 3D では以下のような違いがある。

### 2D モード

- 画像をインポートすると自動的に Sprite として設定される
- Scene ウィンドウのデフォルト編集モードが 2D になる
- 新しいシーンを作った時には Camera のみが設定される
- Camera を作ると既定で Orthographic モードになる

### 3D モード

- 画像をインポートした後、Sprite にするか Texture にするか設定しなければならない
- Scene ウィンドウのデフォルト編集モードが 3D になる
- 新しいシーンを作ると Camera と Directional Light が設定されている
- Camera を作ると既定で Perspective になる

## 参考

- [2D/3D モード設定](https://docs.unity3d.com/ja/2018.1/Manual/2DAnd3DModeSettings.html)

# 3D のシーンウィンドウ上でオブジェクトを配置する

3D 空間に以下のようにオブジェクトを配置してみましょう。

![](https://user-images.githubusercontent.com/4126881/65942155-ac994100-e467-11e9-9e74-3b19b2fa00b0.png)

## 手順

1. 新しいシーンを作る
2. メニューの GameObject > Plane を選び、Position (0, -3, 3) に配置する
3. メニューの GameObject > Cube を選び、Position (2, 0, 2) に配置する
4. Cube をもう一つ作り、Position (-2, 0.5, -1) に配置する
5. Cube をもう一つ作り、Position (-1, 0.5, 5) に配置する
6. メニューの GameObject > Sphere を選び、Position (1, -1, 0) に配置する
   - ここで、3D オブジェクトにはどんなものがあるか、またその作り方について把握しましょう

上記のように配置できたら、シーンを実行して、「何も起こらない」ことを確認しましょう。次に、Cube, Sphere に Rigidbody コンポーネントを追加してシーンを実行し、何が起こるか確認しましょう。

## シーンウィンドウを操作する

1. W キーを押して Move Tool を有効にしておく
2. この状態でオブジェクトを選ぶと次のようになる
   - ![](https://user-images.githubusercontent.com/4126881/65944853-94c4bb80-e46d-11e9-93a3-84c797cfeb0a.png)
   - どこをドラッグしたらどのようにオブジェクトを動かせるのか把握しましょう
3. その他、シーンウィンドウでは以下の操作を主に使います
   - オブジェクトをクリックすることで選択する
   - 左ドラッグすることで範囲指定でオブジェクトを選択する
   - 右ドラッグすることで視点を回すことができる
   - ホイールドラッグで視点の位置を変えられる
   - マウスホイールでズームを調節できる
   - 右ホールド + WASD + QE で FPS のように操作できる
   - F キーで選択中のオブジェクトにフォーカスする

## 参考

- [Unity初心者が知っておくと少しだけ幸せになれる、シーンにオブジェクトを配置する時に使える18のTips+10](https://tsubakit1.hateblo.jp/entry/2015/04/21/031048)

## 課題（2点）

ここまでに学んだ操作を使って以下のような「ダルマ落とし」を作れ。上記以外の操作でも知っているものは使ってよい。

![](https://user-images.githubusercontent.com/4126881/65945601-49aba800-e46f-11e9-9811-91e9d2b1882b.gif)

# 3D 固有の操作

## Lighting

シーンウィンドウのスイッチでシーンウィンドウのライティングの有効/無効を切り替えられる

![](https://user-images.githubusercontent.com/4126881/65946295-d0ad5000-e470-11e9-9151-b8761498a693.png)

Directional Light オブジェクトを無効にするか、Directional Light オブジェクトの Light コンポーネントを無効にすることで、シーン/Game ウィンドウのライティングを切ることができる

Light コンポーネントの Type を変更するといろいろなタイプのライティングを使える

## Skybox

Camera コンポーネントの Clear Flags が既定で Skybox になっているが、これを変更すると背景が変わる

# 参考資料
- Unity の教科書: 1-4 Unity の画面構成を知ろう, 1-5 Unity に触れて慣れよう

# 入力の受け付けとキャラクターの挙動

キャラクター移動時の処理（移動方向とカメラ位置の関係）について学ぶ。

# 準備

[GameDev1-3-1.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2021/raw/master/UnityPackages/GameDev1-3-1.unitypackage) をダウンロードしてプロジェクトにインポートする。

CharacterMove シーンを実行し、WASD で操作できることを確認する。

# 解説

シーン上には Legacy, Problematic, Modern, ModernAddForce という４つの「操作して動かす」オブジェクトがある。それぞれを動かしてみて、またそれを動かしているスクリプトを見て「どのような操作をするかによってプログラミングの方法が変わる」ことを知りましょう。

いくつかのオブジェクトは「空中にいる時、落下速度が遅い」という問題があります。これも解決していく必要があります。

# カメラの挙動

これまで学んだことで、「キャラクターやオブジェクトはカメラの挙動を考慮して動かさなくてはならない」ことを学びました。カメラの挙動を考慮した動きが実現できた所で、次はカメラを動かしましょう。カメラについては以下のリンク先の教材を使います。

1. [Unity Cinemachine 入門1 – 自動的にキャラクターを追いかけるカメラを作る (2D/3D)](http://bboydaisuke.wp.xdomain.jp/2020/06/04/post-308/)
2. [Unity Cinemachine 入門2 – FPS カメラを作る](http://bboydaisuke.wp.xdomain.jp/2020/06/05/post-313/)
3. [Unity Cinemachine 入門3 – 仮想カメラを切り替える](http://bboydaisuke.wp.xdomain.jp/2020/06/12/post-331/)
4. [Unity Cinemachine 入門5 – Freelook Camera を使う](http://bboydaisuke.wp.xdomain.jp/2020/06/12/post-339/)

