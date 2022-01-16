# 今回のテーマ
- Visual Scripting を使ってゲームを制御する

# 何ができるのか
Visual Scripting を使うと、ノードを繋ぐことで処理を書いたり、条件分岐させたりすることができます。

# 参考資料
1. [Unity Japan によるチュートリアル動画](https://www.youtube.com/c/Unity3DJapan/search?query=Visual%20Scripting) - GUI のツールなので、文章を読むより動画などで学ぶのが効率的だと思います

# セットアップ
## Unity 2018 ~ 2020 の場合 (Bolt Asset)
1. [Asset Store から Bolt をダウンロード](https://assetstore.unity.com/packages/tools/visual-scripting/bolt-163802)してプロジェクトに追加します
2. Bolt の Setup Wizard が始まります
3. Naming Scheme は Human Naming がデフォルトなのでそちらにしておくとよいでしょう
4. Assembly Options はそのままで Next ボタンを押します
5. Type Options はそのままで Generate ボタンを押します
6. Setup Wizard を再度起動したい場合は、メニューの Tools > Bolt > Setup Wizard を選びます

## Unity 2021 の場合 (Visual Scripting Package)
- Package Manager から Visual Scripting パッケージを追加します。

# Visual Scripting を使う
## 最初の一歩 - Cube を回してみる
その場でくるくる回る Cube を作ります。
1. Cube を原点に置き、ちょっと向きを変えます（垂直方向を軸として回した時にわかりやすくするため）
2. Bolt の場合は Flow Machine, Visual Scripting の場合は Script Machine コンポーネントをアタッチします
3. Source を Embed にします（※1）
4. Edit Graph ボタンをクリックして、以下のようにグラフを設定します
   - ![](https://user-images.githubusercontent.com/4126881/149659307-4d5dbff6-0a32-4693-be8b-3a2a0418a365.png)
5. 再生ボタンをクリックすると、Cube が回転します
6. 実行中のグラフの様子も見ておきましょう。動いている様子がリアルタイムに表示されます。

（※1）Source が Embed にすると、Visual Scripting の設定はシーンやプレハブに埋め込まれます。Source を Macro/Graph にすると、Visual Scripting の設定はアセットとして保存されます。

## 入力を受け付ける
入力 (WASD) を受け付けて動く Cube を作ります。
1. 先程の Cube は原点から動かして、別の Cube を作って原点に置きます
2. Cube に Flow Machine/Script Machine コンポーネントをアタッチします
3. 以下のようにグラフを設定します
   - ![](https://user-images.githubusercontent.com/4126881/149660521-dcf0e65f-c78a-40dd-a2ba-a57a4d432ec1.png)
4. 再生ボタンをクリックして実行すると、WASD で Cube が動きます

## ポイント
1. グラフ内の処理のスタート地点はイベントです
2. グラフには、処理の流れ（矢印）とデータの流れ（両端が丸い線）の両方を設定します
   - 処理の流れが繋がっていないと実行されません
3. 四角いものを「ノード (node)」と言います
4. ノードを繋いで処理を作る仕組みは他にもたくさんあります（※2）
5. 変数（値、Variables）はグラフ、オブジェクト、シーン、アプリケーション単位でそれぞれ設定できます
   - 例えば、グラフはローカル変数、オブジェクトは Serialize したメンバ変数と同じような感じで使えます
   - Saved の変数はアプリケーションが終了しても保存されます
6. Source を Embed にするか Macro/Graph にするかは、その処理を使いまわすかどうかで決まります

![](https://user-images.githubusercontent.com/4126881/149660891-413e450c-b293-4dfa-af84-eb17da98d194.png)

（※2）例えば、Unity では Animator Controller, Shader Graph, VFX Graph などがあります。Unreal Engine では Blueprint がこのような仕組みになっています。

# State Machine を使う
## 状態が切り替わった時に処理を実行する
先程まではグラフを設定しましたが、ここから Visual Scripting のもう一つのメイン コンポーネントである State Machine を学びます。「WASD を使って動く Cube」が近づいたら「追いかけてくる」 Cube を作ります。

1. WASD で動く Cube の Tag を Player に設定します
2. もう一つ Cube を作って原点から離れた所に置きます
3. 新しく作った Cube に State Machine コンポーネントをアタッチし、以下のようにグラフを設定します
   - ![](https://user-images.githubusercontent.com/4126881/149662385-0c17339c-7042-42e7-88b2-61a975dc293f.png)
4. ① の Transition を以下のように設定します
   - ![](https://user-images.githubusercontent.com/4126881/149662427-5754ca5b-cd9b-4cc2-84d1-1b97d37fb422.png)
5. ② の Transition を以下のように設定します。これは「このオブジェクトと Player の距離が 5m 未満になったら遷移する」という処理です。
   - ![](https://user-images.githubusercontent.com/4126881/149662928-53a20c4f-bad5-4483-93d5-e4e9eb5803c5.png)
6. ③ の Transition を以下のように設定します。コピペをうまく利用しましょう。
   - ![](https://user-images.githubusercontent.com/4126881/149663083-b940b0f3-0cc9-4d05-9f82-f2d5a8d7e358.png)
7. 実行して、Cube に近づいたり離れたりすると以下のように State が切り替わります
   - ![](https://user-images.githubusercontent.com/4126881/149663232-1bed3d88-dcff-4cd2-aa0e-23183cce7cfb.gif)

## 各ステート内で処理を実行する
上の State は「プレイヤーとの距離が 5m 以上の時」であり、下の State は「プレイヤーとの距離が 5m 未満の時」となっています。下の State に入った時にプレイヤーを追いかけるようにします。

プログラミングができる人にとっては、プレイヤーを追いかける処理を Visual Scripting で作るのも面倒でしょうから、Visual Scripting から C# スクリプトを呼んでみましょう。

[GameDev1-4-3.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2021/raw/master/UnityPackages/GameDev1-4-3.unitypackage) をダウンロードしてインポートし、VisualScriptingTest コンポーネントを Cube にアタッチします。

⑤ のステート（下の State）を以下のように設定すれば、プレイヤーが近づくと Cube はプレイヤーを追いかけます。しかし、このままでは VisualScriptingTest コンポーネントがグラフで設定できないので、Visual Scripting で扱えるコンポーネントとして設定します。

![](https://user-images.githubusercontent.com/4126881/149664378-7ce47b2e-95aa-4c29-a126-d4878746617e.png)

### カスタムスクリプトを Visual Scripting で扱えるように設定する
#### Bolt の場合
Bolt Setup Wizard を起動し、Type Options に Visual Scripting Test コンポーネントを追加し、Generate ボタンをクリックする。該当のスクリプトに外部から呼び出せるプロパティやメソッドを追加する度にこの操作が必要です。

#### Visual Scripting の場合
Project Settings から Visual Scripting の設定 Type Options に Visual Scripting Test コンポーネントを追加し、"Regenerate Nodes" ボタンをクリックする。該当のスクリプトに外部から呼び出せるプロパティやメソッドを追加する度にこの操作が必要です。

### Visual Scripting Test が Visual Script から使えるようになったら
Type Options の設定を Generate/Regenerate したら、直前の画像のようにグラフを設定し、実行して挙動を確かめましょう。

## その他
Visual Scripting Test コンポーネントには DistanceFromPlayer() メソッドがある。これは「自分とプレイヤーの距離」を返す。
Transition を設定する時、全て Visual Scripting で「自分とプレイヤーの距離」を求めたが、代わりにこの関数を使うこともできる。
練習として、Transition の Visual Scripting の処理を DistanceFromPlayer() メソッドを使ったやり方に置き換えてみるとよいでしょう。

グラフが Embed の場合、実行中に変更した内容は実行を停止すると戻ります。注意すると共に上手に利用して効率よく制作しましょう。

# まとめ
1. Visual Scripting を使うと、ノードを接続することで C# でプログラミングしなくても処理を作ることができる
2. C# で作ったコンポーネントの処理を Visual Script から呼ぶことができる
3. Visual Script で扱う変数 (Variables) は様々なスコープ (Graph, Object, Scene, App, Saved) で宣言することができる
4. スクリプトをシーンやプレハブに Embed すると、アセットを増やさずに機能を作れる
   - 例えば、Cube を回転する処理をスクリプトでやろうとするとスクリプトアセットを作る必要がある。Animation でやろうとすると Animator Controller と Animation アセットを作らなければならない。Embed を上手に使うとファイル（アセット）が無暗に増えることを防げる。
