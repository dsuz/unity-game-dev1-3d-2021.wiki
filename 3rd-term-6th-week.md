# 今回のテーマ

- NavMesh（ナビメッシュ、ナビゲーション メッシュ）
  - 経路計算のための移動可能部分と移動不可部分などの設定 (NavMesh)
  - NavMesh 上で経路計算と移動を制御する NavMeshAgent コンポーネント

# 準備

1. 前回のプロジェクトを使ってそのまま続きを作業します
   - 前回のプロジェクトがない場合は、新たに Unity のプロジェクトを作る
     - テンプレートは 3D を選ぶ
     - プロジェクト名は適切な名前を付けること
     - 適切な名前が思いつかない時は gamedev1-3d にするとよいでしょう
2. 以下をインポートします。※のアセットはこれまでにも使っているので、既に入っている場合は入れる必要はありません。
   1. ProBuilder パッケージ※
   2. Cinemachine パッケージ※
   3. [Basic Motions Free](https://assetstore.unity.com/packages/3d/animations/basic-motions-free-154271) アセット※
   4. [GameDev1-3-6.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2021/raw/master/UnityPackages/GameDev1-3-6.unitypackage) パッケージ
3. Assets/3-6 NavMesh/1 Basics/NavMeshBasic シーンを開いて実行できるか確認して下さい

# 何ができるのか

NavMesh + NavMeshAgent を使うと、以下のことができる。

- NavMesh を設定することで、平面上に「移動できる所 (Walkable)」と「移動できない所 (Not Walkable)」を設定できる
  - これはシーンに関連付けられた「アセット」として保存される
- NavMeshAgent コンポーネントを使うことで、経路を計算し、それに沿ってオブジェクトを移動させることができる
  - NavMeshAgent は NavMesh の Walkable だけを移動して目的地 (Destination) へ到達するための経路を計算し、移動する

高度な使い方としては以下のことができる。

- 移動可能・不可能な坂の角度 (Max Slope) を指定できる
- 移動可能・不可能な段差の高さ (Step Height) を指定できる
- 平面として分割されていても移動可能なポイント (Jump, OffMeshLink) を指定できる

高度な使い方については[こちら](https://github.com/dsuz/unity-game-dev1-3d-2019/wiki/3rd-term-5th-week)を参照せよ。

# 参考資料

1. [ナビゲーションと経路探索（Unity マニュアル）](https://docs.unity3d.com/ja/current/Manual/Navigation.html)
1. [現場ですぐに使える！ Unity 2019逆引き大全319の極意](https://www.shuwasystem.co.jp/book/9784798058702.html) - 第8章 ナビゲーション処理の極意
2. [Unityゲーム プログラミング・バイブル](https://www.borndigital.co.jp/book/6633.html) - 08：NavMesh Can Kickers
3. [Getting Started with AI Pathfinding](https://learn.unity.com/project/beginner-ai-pathfinding) - 3時間半の公式コース（英語、サンプルアセット付）

# 実際にナビゲーションシステムを使ってみる

ナビゲーションシステムを使うためには、「マップへの NavMesh の設定 (Bake)」と「NavMesh Agent コンポーネントへの Destination の設定」が少なくとも必要である。以下でそれを行う。

## マップを作る

ナビゲーションシステムを使うためには、マップに NavMesh を設定する必要がある。以下でマップを作り、NavMesh を設定する。

1. 新しくシーンを作り、名前を付けて保存する
2. 以下のように適当にオブジェクトを並べて「障害物のある平面」を作る
   - ![](https://user-images.githubusercontent.com/4126881/100749785-79b25a80-3428-11eb-9cba-84df9af3c488.png)
3. マップを構成するオブジェクト（地面と障害物）を全て選び、以下のように "Navigation Static" に設定する
   - ![](https://user-images.githubusercontent.com/4126881/100751470-b3846080-342a-11eb-8084-9e0e42238c47.png)
   - この設定がポイントで、Pathfinding の対象にするには Static である必要がある
4. メニューから Window > AI > Navigation を選んで Navigation ウインドウを表示し、"Object" ボタンをクリックして、各々の（Navigation Static な）オブジェクトに対して、Walkable / Not Walkable を指定する
   - ![](https://user-images.githubusercontent.com/4126881/100752105-808e9c80-342b-11eb-9a05-f8203eaef890.png)
   - ![](https://user-images.githubusercontent.com/4126881/100752200-a4ea7900-342b-11eb-9989-009359373bf2.png)
5. Navigation ウインドウの "Bake" ボタンをクリックし、設定を焼き付ける
   - ![](https://user-images.githubusercontent.com/4126881/100752512-0c082d80-342c-11eb-8da2-aa7edd870077.png)
6. Bake が完了すると、Scene ビューに以下のように水色で Walkable な範囲が表示される
   - ![](https://user-images.githubusercontent.com/4126881/100752860-6c976a80-342c-11eb-973c-869af7071edf.png)
   - この表示は「Navigation ウインドウが前面に表示されている時」のみ表示されることを覚えておくこと

## マーカーを作る

今回は「クリックした位置にプレイヤーを移動させる」ように作る。ここからは目標物となるマーカーを作る。

1. 新しく Cube オブジェクトを作り、以下のように設定する

   - ![](https://user-images.githubusercontent.com/4126881/100754394-673b1f80-342e-11eb-85ac-cfa48de0225d.png)
   - 名前を Marker にする
   - Scale を小さくする
   - 色を変える
   - 影の設定を無効にする
   - 衝突判定を無効にする

2. Marker オブジェクトに Marker Controller スクリプトをアタッチし、以下のように設定する

   - ![](https://user-images.githubusercontent.com/4126881/100754664-aec1ab80-342e-11eb-93cf-bf20ccd1925b.png)
   - Marker プロパティに自分自身のオブジェクト (Marker) をアサインする

3. シーンを実行し、Game ウインドウのクリックした位置に Marker が移動することを確認する

   - ![](https://user-images.githubusercontent.com/4126881/100754914-f47e7400-342e-11eb-940d-c20207b7f0a1.gif)

   

## NavMesh Agent を設定する

NavMesh Agent を使うと「指定した座標」に NavMesh を使って移動することができる。今回は先ほど設定した Marker の座標にオブジェクトを移動させる。

1. Capsule オブジェクトを作り、以下のように設定する（実際は Capsule でなくとも、Cylinder, Cube, Sphere など何でもよい）
   - ![](https://user-images.githubusercontent.com/4126881/100756384-8a66ce80-3430-11eb-87c2-45077435f124.png)
   - 名前を Player にする
   - Collider を無効にする（移動に対する当たり判定は NavMesh Agent によって制御されるので Collider は必要ない）
   - NavMeshAgent コンポーネントをアタッチする（設定はデフォルトでよい）
   - PlayerControllerAi コンポーネントをアタッチし、Target プロパティに Marker オブジェクトをアサインする
2. シーンを実行し、Player が Marker に向かって移動することを確認する
   - ![](https://user-images.githubusercontent.com/4126881/100756959-24c71200-3431-11eb-84a4-fd5a8de55c48.gif)
3. Navigation ウインドウを前面に表示し、かつ NavMesh Agent コンポーネントがアタッチされたオブジェクトを選択した状態で NavMesh Agent を動かすと、以下のように Scene ビューに経路などが表示されることを確認しておくこと
   - ![](https://user-images.githubusercontent.com/4126881/100759687-41187e00-3434-11eb-83b6-bec26d3e1386.gif)
   - ナビゲーションシステムを使っていて、期待通りに動かない場合はこの画面を見ることで何が起きているか調べることができる

## スクリプトの解説

今回は以下の２つのスクリプト コンポーネントを使っている。

1. [MarkerController.cs](https://github.com/dsuz/unity-game-dev1-second-half-2020/blob/0cdcdf53e2011d4a5ae620a8c488593b6efd216f/Assets/Scripts/MarkerController.cs) - クリックした位置に Marker となるオブジェクトを移動させる。「クリックした位置」を判定するために Raycast を使っている。
2. [PlayerControllerAi.cs](https://github.com/dsuz/unity-game-dev1-second-half-2020/blob/0cdcdf53e2011d4a5ae620a8c488593b6efd216f/Assets/Scripts/PlayerControllerAi.cs) - Target として指定したオブジェクトの座標を NavMesh Agent の Destination として指定する。Animator を指定すればアニメーションする。

## やってみましょう

1. NavMeshSample シーンを参考に、Player に任意の人型 (Humanoid) モデルを指定して、モデルをアニメーションさせよ
2. ProBuilder を使って「坂 (slope)」や「段差 (step)」のあるマップを作り、NavMesh を適切に設定して「登れる坂と登れない坂」「登れる段差と登れない段差」があるようにせよ

# 備考

今回は平面上の最も簡単な Pathfinding を行ったが、以下を知っておく必要がある。

1. NavMesh は実行前に Bake する
   - つまり動かないオブジェクトにしか設定できない
   - 実行中に NavMesh を生成したい場合は NavMesh とは別の [NavMeshSurface](https://www.google.com/search?q=navmesh+surface+unity) コンポーネントを使わなければならない
2. マップを変更して障害物などの位置を変えたらまた Bake しなければならない
3. 動くオブジェクトを NavMesh Agent の障害物にしたい場合は、NavMeshObstacle コンポーネントを使う
4. 立体的なマップに頭がぶつかって移動できない場合は、Agent Height を適切に指定し、頭がぶつからないようにする
5. Walkable / Not Walkable に加えて Jump を指定し、繋がっていない地点へジャンプしたり飛び降りる設定ができる
6. Drop Height, Jump Distance を指定して、飛び降りることができる高さ、ジャンプできる距離を指定する
7. Max Slope を指定することで、登ることができる坂の角度を指定できる
8. Step Height を指定することで、登ることができる段差の高さを指定できる

5~8. については[こちら](https://github.com/dsuz/unity-game-dev1-3d-2019/wiki/3rd-term-5th-week)を参照せよ。
