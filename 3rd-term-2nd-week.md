# 今回のテーマ

1. 「マテリアル」でモデルの見た目を変える
1. 「ProBuilder」で簡易モデリングをする
1. 高速で弾を飛ばしてはいけない

# 準備

1. 前回のプロジェクトを使ってそのまま続きを作業します
   - 前回のプロジェクトがない場合は、新たに Unity のプロジェクトを作る
     - テンプレートは 3D を選ぶ
     - プロジェクト名は適切な名前を付けること
     - 適切な名前が思いつかない時は gamedev1-3d にするとよいでしょう
2. 以下をインポートします
   1. [Five Seamless Tileable Ground Textures](https://assetstore.unity.com/packages/2d/textures-materials/floors/five-seamless-tileable-ground-textures-57060) アセット
   2. [Pack Gesta Furniture #1](https://assetstore.unity.com/packages/3d/props/furniture/pack-gesta-furniture-1-28237) アセット
   3. [Free HDR Sky](https://assetstore.unity.com/packages/2d/textures-materials/sky/free-hdr-sky-61217) アセット
   4. [GameDev1-3-2.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2021/raw/master/UnityPackages/GameDev1-3-2.unitypackage) パッケージ
   5. ProBuilder パッケージ（既に入っている場合は何もしなくてよい）

# マテリアル/テクスチャ/シェーダー

マテリアルはアセットです。Mesh Renderer に設定し、そのメッシュが画面にどのように描画されるのかという設定を含んでいます。メッシュとは、そのモデルがどのような形をしているかを設定します。

テクスチャもアセットです。基本的には「絵（画像）」であり、メッシュの表面に絵を貼り付けます。テクスチャをマテリアルに設定することにより、そのテクスチャをメッシュの表面に張り付けることができます。

テクスチャがなくてもマテリアルは設定可能です。その場合、そのマテリアルは基本的に単色となりますが、質感を設定することができます。

シェーダーもアセットです。シェーダーは「描画のプロセスを記述したプログラム」です。よく知られている/わかりやすいものとしては[トゥーンシェーダー](https://ja.wikipedia.org/wiki/トゥーンレンダリング)があります。トゥーンシェーダーは、3D モデルの立体感を消してアウトラインを強調することにより、3D モデルが２次元の絵のように見える効果があります。

マテリアルは、シェーダーとテクスチャから成るアセットです。これを Mesh Renderer コンポーネントを介してメッシュに設定することにより、色や質感を表現したり、表面にテクスチャを貼り付けることができます。

## マテリアルの基礎

以下のようにしてマテリアルを作り、どの設定を変えると見た目がどのように変わるか試す。

1. メニューから Assets > Create > Material を選んでアセットを作り、名前を Red にする
2. マテリアル Red を選択して Inspector から Albedo の色を赤に変更する
   - カラーピッカーを使う
3. シーン内の Cube オブジェクトの Mesh Renderer の設定に Material があるので、そこに Red をアサインする
   - ![](https://user-images.githubusercontent.com/4126881/67284256-3a6cc700-f510-11e9-8af1-f43b03fcb29c.png)
   - マテリアルを Hirarchy の GameObject や、Scene 上のオブジェクトにドラッグ＆ドロップしてもマテリアルを適用できることは知っておくとよい

ここからマテリアルの設定を変えて、見た目がどのように変わるかを試してみる。

![](https://user-images.githubusercontent.com/4126881/67282814-794d4d80-f50d-11e9-9a1a-5a2077ad09c1.png)

### 設定の意味

- Albedo - 反射光比 色と透明度を設定する
- Metallic/Smoothness - 表面がどれくらい金属的/滑らかであるかを設定する
- Rendering Mode
  - Opaque - 不透明/光沢なし
  - Transparent - 透明度設定可
  - Fade - オブジェクトが反射していても透明度を設定できる
  - Cutout - 透明と不透明のみで、半透明がないモード

まずはデフォルトの Opaque モードで Albedo, Metallic/Smoothness を操作して見た目を変えてみる。次に Transparent モードに変えて、透明度を変えてみて、透明だったり半透明になることを確かめる。

### 参考

[Unity マニュアル: マテリアルパラメーター](https://docs.unity3d.com/ja/2019.1/Manual/StandardShaderMaterialParameters.html)

（※）マテリアル/テクスチャについては Unity マニュアルの説明がとても詳しい。

## テクスチャの基礎

マテリアルにテクスチャを貼ってみて、どの設定を変えると見た目がどのように変わるか試す。

1. 新しいマテリアルを作り、Grass（草）という名前にする
2. Floor オブジェクトに Grass マテリアルをアサインする
3. Albedo というラベルの左側にある◎をクリックしてオブジェクト ピッカーを表示する
4. Grass を選ぶ
   - テクスチャを選んだ時点で Scene, Game ウィンドウの見た目が変わる
5. Tiling/Offset の設定を変えて、どのように見た目が変わるかを試す
   - 例: Tiling > X: 2, Y: 2 / Offset > X: 0.5, Y: 0.5

以下のようになる。

![](https://user-images.githubusercontent.com/4126881/97994598-cc4c2700-1e28-11eb-9623-a4cfa6176283.png)

## 注意点

シーン実行中であってもマテリアルの設定を変えると、実行を停止してもその変更は戻らない。実行中の変更が戻るのは "Scene" だけであることに注意すること。もし設定を変えてしまって問題がある場合は、それがアセットである場合は（削除して）アセットを再インポートすることで元に戻せる。この意味では、Animation や Animator Controller アセットも（Scene ではないため）実行中に変更しても停止した時に元には戻らない。

# Skybox

以下のようにしてアセットストアの Skybox を試しましょう。

1. メニューの Window > Rendering > Lighting Settings を選び、Lighting ウィンドウを表示する
2. Skybox Material に "Skybox_Daytime" または "Skybox_Sunset" を設定する（アセットとしてインポートしたマテリアルです）
   - ![](https://user-images.githubusercontent.com/4126881/67289541-be777c80-f519-11e9-991a-eee7c831b17d.png)
3. カメラを回転させ、Skybox の効果を確かめる

# アセットストアでの探し方

アセットストアでテクスチャ/マテリアル/Skybox を探すときは、以下のカテゴリから探せます。

- 無料のテクスチャ/マテリアル アセットを探す
  - [2D > Textures & Materials](https://assetstore.unity.com/?category=2d%2Ftextures-materials&free=true&orderBy=1)
- 無料の Skybox アセットを探す
  - [2D > Textures & Materials > Sky](https://assetstore.unity.com/?category=2d%2Ftextures-materials%2Fsky&free=true&orderBy=1)

マテリアルや Skybox はテクスチャの品質が高いほど容量が大きいので、ダウンロードサイズが大きくなりがちなことに注意しましょう。

# モデル

Furniture_ges1 フォルダからダウンロードしたモデルをシーンに配置し、以下を確認せよ。

- マテリアル
- テクスチャ
- モデルの大きさ

モデルは「大きさがおかしい」ことが時々あります。大きさを確認してから使いましょう。

# ProBuilder

ProBuilder を使うと、[課題](#課題各10点) のマップのような3Dオブジェクトを作ることができる。マップは多くの3Dオブジェクトを組み合わせて作られている。ProBuilder では複雑なものを作るのはできないが、シンプルな3Dオブジェクトを簡易的に作ることができる。複雑なものや、アニメーションする人型のキャラクター（ボーンの入ったメッシュ）は、Maya や Blender など別のツールで作る必要があり、これらは扱わない。

## 参考資料

1. [現場ですぐに使える！ Unity 2019逆引き大全319の極意](https://www.shuwasystem.co.jp/book/9784798058702.html) - 第23章 ProBuilderの極意
2. [Unity デザイナーズ・バイブル](https://www.borndigital.co.jp/book/18319.html) - 05 : ProBuilderによるモデル制作とレベルデザインでの活用
3. [ProBuilderでモデリング入門](https://www.youtube.com/watch?v=IeUNvMAA84k) - Unity Japan による動画
4. [誰でも簡単にプロ並みのワールドを。ProBuilderでワールド制作](https://creator.cluster.mu/2020/05/04/howtocreate-probuilder-world/)

その他、[ProBuilder で検索](https://www.google.com/search?q=probuilder)すれば入門レベルの記事はたくさん見つかります。

## ProBuilder ウインドウを起動する

- ProBuilder をプロジェクトにインポートすると、ProBuilder 用の新しいメニューが Tools > ProBuilder に追加されるので、これを選んで ProBuilder Window を起動する
- ProBuilder Window 上で右クリックすると以下の設定を変更できる
  - アイコンモード/テキストモード
  - ウィンドウをドッキングするか、しないか

## オブジェクトを作る: Shape Tool

ProBuilder ウインドウの New Shape の右にある + を選んで Shape Tool を起動し、Cube, Stair, Door などのいろいろな Shape を作ってみましょう。なお、New Shape と書かれている所をクリックすると、Cube が作られます。ProBuilder 全体の決まりとして、ボタンに + がある場合、+ をクリックすると設定画面が開きます。+ がついているボタンの文字列（またはアイコン）をクリックすると、命令が既定の設定で実行されます。

## 頂点(Vertex)・辺(Edge)・面(face)を編集する

ProBuilder ウインドウを表示すると、シーンビューに ProBuilder 用ツールボックスが表示される。左から「オブジェクト全体/頂点/辺/面」を編集することを意味する。それぞれを選択して編集してみましょう。
  - ![](https://user-images.githubusercontent.com/4126881/72359541-c9fdcc80-3731-11ea-931f-b24a4e060cef.png)

面や辺を選択して動かす時に、Shift を押しながら操作すると、「押し出す (exclude)」ことができます。これは多用するので覚えておきましょう。

1. Shift を押さないで操作した場合
   - ![](https://user-images.githubusercontent.com/4126881/101500904-6c5e1880-39b2-11eb-92f2-75832598260e.gif)
2. Shift を押しながら操作した場合
   - ![](https://user-images.githubusercontent.com/4126881/101500843-5a7c7580-39b2-11eb-999b-d91a457237fe.gif)

## ProBuilder のさまざまな機能を使う

ProBuilder 用のツールボックスからオブジェクト・頂点・辺・面を選ぶと、ProBuilder ウインドウに表示される機能（メニュー・ボタン）が変わる。これはそれぞれに対して使える機能が変わるためである。特によく使う機能をいくつか挙げておくので、試してみましょう。

1. オブジェクト
   1. Flip Normals - メッシュを裏返すことができる。大きい Cube を Build してこれを行うだけで、部屋を作ることができる。
   2. Subdivide Object - 全ての面を4つに分割するように頂点と辺が作られる。Cube を作った後に編集して形を作りたい時などに使う。
   3. Mirror Objects - 選択しているオブジェクトを反転させる
   4. Export - ProBuilder で作ったオブジェクトは、通常のオブジェクトのようにドラッグ＆ドロップでプレハブ化することができないのでここからプレハブ化する
   5. ProBuilderize - ProBuilder で作ったものではないメッシュを ProBuilder で編集できるように変換する
   6. Merge Objects - 複数のメッシュを一つにまとめる。しかし、これをやると編集できなくなることが多いので要注意。
2. 頂点
   1. Set Pivot - 選択した頂点をオブジェクトの Pivot にする
   2. Weld Vertices - 選択している複数の頂点が近くにある時、一つにまとめる
   3. Connect Vertices - 選択している２つの頂点を繋ぐように辺を作る
3. 辺
   1. Subdivide Edges - 選択している辺を分割するように頂点を作る
   2. Bevel - 選択している辺を削るように面を作る
4. 面
   1. Delete Faces - 選択している面を削除して穴をあける
   2. Flip Face Normals - 選択している面を裏返す
   3. Set Pivot - 選択している面の中央をオブジェクトの Pivot に設定する
   4. Bevel - 選択している面の周囲を面取りする
   5. Subdivide Faces - 選択している面を4分割するように頂点と辺を作る

# ProGrids を使う

ProGrids パッケージを使うと、「ドラッグした時にオブジェクトを1mごとに動かす」など、指定した単位でしかオブジェクト（や頂点・辺・面）を動かせないようにすることができる。これをうまく使うと、シーンにオブジェクトを効率的に並べることができる。

## インポート（インストール）する

ProGrids (Preview Package) はパッケージなので Package Manager からインストールする。preview package であるため、通常は Package Manager に表示されないが、以下のように "Show preview package" にチェックを入れると表示される。

![](https://user-images.githubusercontent.com/4126881/101510809-b8628a80-39bd-11eb-941d-635b42ef592b.png)

## ProGrids を使う

ProGrids をインストールすると以下のようにシーンビュー左上に ProGrids ウインドウが表示される。表示されない場合はメニューから Tools > ProGrids > ProGrids Window を選ぶと表示される。

![](https://user-images.githubusercontent.com/4126881/101512769-b8af5580-39be-11eb-9235-66bf2243050e.png)

使い方としては、一番上（上の画像で「1」と表示されている所）のボタンをクリックして Snap Value（単位はメートル）を設定し、上から３番目のトグルスイッチを ON にした状態でオブジェクトをドラッグで移動させると、設定した Snap Value ごとに動くようになる。

# その他の使い方

ProBuilder の使い方として、他に以下のようなことができる。

1. Poly Shape を作る - 頂点を自分で打つことで自由な形を作ることができる。[ProBuilderで超適当に超適当なステージを作る](http://tsubakit1.hateblo.jp/entry/2018/02/22/232426) のような「研究所のような閉鎖空間を簡単に作る」といった使い方もできる。
2. Bezier Shape を作る - ベジェ曲線を使って筒を作ることができる。Flip Normals と組み合わせて通路のようなものを作れる。
3. 色を着ける - Vertex Color という機能を使うと、作ったモデルに色を塗ることができる。面に対して色を着けると面を一色で塗れる。頂点に対して使うと頂点を中心に周囲をぼかした色が付けられる。ただし、Vertex Color を使う場合は Shader に ProBuilder の Shader を指定したマテリアルを指定しなければならない。もっと細かく色を塗りたい場合は [Polybrush](https://unity3d.com/jp/unity/features/worldbuilding/polybrush) パッケージを使う。Polybrush にはモデルの表面を整えたりする機能もある。

# 高速で弾を飛ばしてはいけない

高速で弾を飛ばすと、Rigidbody がコライダーをすり抜けてしまう。そのため、高速で弾を飛ばしてはいけない。速い弾を飛ばして当てたい場合は、Raycast して「Ray が当たった」対象のメソッドを呼んだりして当たり判定をする。

Rigidbody の Collision Detection を Discrete から Continuous に変えるとすり抜けにくくなるが、負荷が高く、またそれでも速すぎるとすり抜けてしまう。

Assets/3-2 Shooting/Shooter シーンを開き、左クリックで弾を飛ばしてみましょう。BulletPrefab の Bullet Controller - Speed により弾の速度を変えられるので、弾の速度や Collision Detection の設定を変えて、「弾がすり抜ける」様子を観察してみましょう。

右クリックすると、Raycast による当たり判定を行います。Cinemachine を使って FPS のようなカメラを作るとよいでしょう。

FPS のような動きをさせる場合は、Main Camera のやや右下・やや前方に Empty Object を作り、それを Muzzle とするとよいでしょう。

# 課題（各10点）

以下のようなマップを作り、Gyazo を使ってマップの動画をキャプチャして URL を提出せよ。

1. ProBuilder を使って「螺旋階段を上って頂上に辿り着く」マップを作り、キャラクターを動かせ。
   - 例
     ![](https://user-images.githubusercontent.com/4126881/101490265-7594b880-39a5-11eb-8c83-acaa25bd178b.gif)
   - この例では [Yughues Free Ground Materials](https://assetstore.unity.com/packages/2d/textures-materials/floors/yughues-free-ground-materials-13001) と [Fantasy Skybox FREE](https://assetstore.unity.com/packages/2d/textures-materials/sky/fantasy-skybox-free-18353) アセットを使っている
2. ProBuilder を使って「閉鎖空間」に「Door」と「何らかの坂道」があるマップを作り、キャラクターを動かせ。
   - 例
     ![](https://user-images.githubusercontent.com/4126881/101486197-9f4ae100-399f-11eb-8cbf-3777b0ad9b1f.gif)
   - この例では [Yughues Free Metal Materials](https://assetstore.unity.com/packages/2d/textures-materials/metals/yughues-free-metal-materials-12949) アセットを使っている
