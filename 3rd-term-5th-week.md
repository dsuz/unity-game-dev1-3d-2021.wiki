# 今回のテーマ

1. アニメーション イベント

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
   4. [GameDev1-3-5.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2021/raw/master/UnityPackages/GameDev1-3-5.unitypackage) パッケージ
3. Assets/3-5 Melee Attack/MeleeAttack シーンを開いて実行できるか確認して下さい

# 近接攻撃の作り方（アニメーション イベント）

キャラクターにキックやパンチをさせたり、剣で攻撃させる「近接攻撃 (melee attack)」をさせる時は、アニメーションの中から当たり判定を発生させるのが典型的なやり方である。こうすれば、モーション内の適切なタイミングで攻撃判定を発生させることができる。

Animation ウインドウを開いて Hierarchy から Enemy Variant オブジェクトを選び、Punch というアニメーション クリップを選ぶと、以下のようにアニメーション イベントが設定されている様子を見ることができる。

![](https://user-images.githubusercontent.com/4126881/140653387-d4b00ca7-f2ee-401f-b979-a0b57ddc0473.png)

アニメーション イベントを使うと、アニメーション クリップ内の任意のフレームから任意の関数を呼び出すことができる。これにより、「パンチした時」「キックした時」に「攻撃処理」を実行することができる。

Animator ウインドウのヘッダーを動かすと、適切な姿勢 (pose) の時に攻撃判定を発生させていることがわかるでしょう。

<u>アニメーション イベントに指定できる関数は「Animator コンポーネントと同じ GameObject にアタッチされたスクリプト コンポーネントの関数」である</u>ことに注意すること。その関数を public にする必要はない。

ここでアニメーション イベントに設定している関数は AttackingRobot.Attack() であるが、この関数内では Physics.OverlapSphere() を使って攻撃範囲内にあるコライダーを全て取得し、コライダーに Rigidbody が付いていたら AddForce() により力を加えている。また、攻撃範囲を Gizmo として表示するために OnDrawGizmosSelected() 関数を使っている。

## 参考資料

- [アニメーションイベントの使用 (Unity マニュアル)](https://docs.unity3d.com/ja/current/Manual/script-AnimationWindowEvent.html)

## 注意点

アニメーション イベントに割り当てられた関数がない時、**"AnimationEvent 'A' on animation 'B' has no receiver!"** というエラーが出力される。ここで 'A' はアニメーション イベントに割り当てられた関数名、'B' はアニメーション クリップの名前である。これは該当のアニメーションに割り当てられたアニメーション イベントに設定された関数が見つからないという意味である。Asset Store からインポートしたアニメーションにはしばしばアニメーション イベントが既に設定されていて、このエラーを起こすことがある。エラーをよく読んで対応すること。

アセットとしてインポートしたアニメーションが .fbx ファイルである場合、Animation ウインドウから編集ができずアニメーション イベントが追加できない。そのような場合は次の方法を取る。

1. .fbx から Animation を duplicate することで .anim ファイルを作り、.anim ファイルの方を使う
2. Project ウインドウから .fbx を選び、Inspector から Animation タブを選んで編集する

**参照:** [FBXに格納されたAnimationClipを取り出し編集可能にする](https://tsubakit1.hateblo.jp/entry/2015/06/01/235939)

# やってみましょう

MeleeAttack シーンで敵のロボットはパンチをしてきます。これを任意の攻撃モーションに変えてみましょう。アニメーションは [Asset Store からダウンロードできます](https://assetstore.unity.com/3d?category=3d%2Fanimations&free=true&orderBy=1)。

敵のロボットのモデルを変えてみてもよいでしょう。また、[武器を持たせても](https://www.google.com/search?q=unity+%E6%AD%A6%E5%99%A8+%E6%8C%81%E3%81%9F%E3%81%9B%E3%82%8B)よいでしょう。
