# 今回のテーマ

- OpenUPM
- 高度なアニメーションシステムの使い方

# OpenUPM

OpenUPM (Open Unity Package Manager) を使うと、アセットストアとは別にアセットパッケージをプロジェクトに追加することができる。これは以下のバージョンの Unity で使うことができる。

- Unity 2019 - 2019.4.12f1 以上
- Unity 2020 - 2020.1.8f1 以上
- Unity 2021

## 使ってみよう

Edit メニュー > Project Settings から Package Manager を見つけ、以下のように設定します。

![https://user-images.githubusercontent.com/4126881/151705866-ffca7acc-1fe9-4679-8d2c-064eb3df083b.png](https://user-images.githubusercontent.com/4126881/151705866-ffca7acc-1fe9-4679-8d2c-064eb3df083b.png)

以下はコピペ用です。

- Name: OpenUPM (任意)
- URL: https://package.openupm.com
- Scope(s):
  - com.demigiant
  - com.neuecc
  - com.cysharp

Scopes は、com と入力するとすべてのパッケージをリストできますが、そうするとダウンロードにとても時間がかかるので、上の例では絞っています。

すると、Package Manager の項目に My Registries が増え、以下のようにパッケージがリストされます。リストはインターネットからダウンロードするため、この状態になるまで時間がかかることがあります。

![](https://user-images.githubusercontent.com/4126881/151706075-2619313a-b33b-4768-ada4-f4f04f3e3678.png)

OpenUPM にどのようなパッケージが登録されているかは、[OpenUPM の Packages ページ](https://openupm.com/packages/)から見られる。DOTween や UniGit など、Asset Store と同じアセットが登録されていることもある。

（アセットとして、つまり My Asset からプロジェクトにインポートするのではなく）Package としてインポートするメリットは以下の通り。

1. 複数のバージョンがリリースされている場合、バージョンを選ぶことができる
2. Project ウインドウ上では Packages に入るので、git に（大量のファイルを）コミット・プッシュする必要がない
   - ProjectSettings/PackageManagerSettings.asset と Packages/manifest.json が更新されるので、それをコミット・プッシュすること（コンフリクトに注意）

### 備考

通常はアセットストアからインポートしたアセットは git のリポジトリにコミット・プッシュしない。AssetStoreTools フォルダに入れて、[.gitignore のこの行](https://github.com/github/gitignore/blob/main/Unity.gitignore#L21)をアンコメントして追跡しないようにする。開発する時は各自でアセットをプロジェクトにインポートする。ただしこの場合、アセットストアでアセットが更新された時にトラブルが起きることがある。パッケージとしてインポートする場合はバージョンを指定するので、このようなトラブルは避けられる。

## 参考

[UnityでOpenUPMを簡単に利用できるようになった](https://zenn.dev/shiena/articles/unity-openupm)

# アニメーション レイヤー・アバターマスク・ブレンドツリー

特にキャラクターをアニメーションさせる時、Animator, Animator Controller, Animation にこれらを使うと以下のような高度なアニメーション処理をさせることができる。

1. アニメーション レイヤー - 複数のアニメーションを重ねることができる
2. アバターマスク - アニメーション レイヤーを使ってアニメーションをブレンドする時に、一部は重ねて、その他の場所は重ねないようにマスキングできる
3. ブレンドツリー - パラメーターに応じて複数のアニメーションをブレンドしながら遷移させられる

## 準備

以下のアセットとパッケージを使います。

1. [Basic Motions FREE](https://assetstore.unity.com/packages/3d/animations/basic-motions-free-154271)
2. [Melee Warrior Animations FREE](https://assetstore.unity.com/packages/3d/animations/melee-warrior-animations-free-165785
   )
3. ProBuilder
4. Cinemachine
5. [GameDev1-4-5.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2021/raw/master/UnityPackages/GameDev1-4-5.unitypackage)

## 参考資料

- [Unityゲーム プログラミング・バイブル](https://www.borndigital.co.jp/book/6633.html) - 02：3D RUN&射撃ゲーム
- Unity ユーザーマニュアル
  - [アニメーションのレイヤー](https://docs.unity3d.com/ja/2019.4/Manual/AnimationLayers.html)
  - [アバターマスク](https://docs.unity3d.com/ja/2017.4/Manual/class-AvatarMask.html)
  - [アバターマスク ウインドウ](https://docs.unity3d.com/ja/2021.2/Manual/class-AvatarMask.html)
  - [ブレンドツリー](https://docs.unity3d.com/ja/2019.4/Manual/class-BlendTree.html)
  - [サブステートマシン](https://docs.unity3d.com/ja/2019.4/Manual/NestedStateMachines.html) - 今回の教材では扱っていませんが、合わせて知っておくとよい

## アニメーション レイヤーとアバターマスク

1. インポートした /4-5 Advanced Animation/Animation Layer and Avatar Mask/Animation Layer and Avatar Mask シーンを開き、実行する
2. 以下のように、実行中に Animator Controller のトリガーをクリックすると、上半身は剣を振るが、下半身は走ったままになる
   - ![](https://user-images.githubusercontent.com/4126881/151708166-17b5819f-0961-4cca-b8e1-3509e8f410fc.gif)

これはレイヤーを使って「走る」アニメーションに「剣を振る」アニメーションを重ねている。その時に、アバターマスクを使って「上半身のみ」に「剣を振る」アニメーションを上書きしている。

## ブレンドツリー

1. インポートした /4-5 Advanced Animation/Blend Tree/Blend Tree シーンを開き、実行する
2. ロボットが前進するが、加速するに従って以下のようにアニメーションが変化していく
   - ゆっくり歩く
   - 歩く
   - 走る (Run)
   - 速く走る (Sprint)

これはブレンドツリーを使って、Animator Controller のパラメータに従って再生するアニメーションとその再生速度を変化させている。ブレンドツリーを使うと、アニメーションの切り替えが急に切り替わるのではなく、パラメータに応じて徐々に変化してゆくので、自然な動きを表現できる。
