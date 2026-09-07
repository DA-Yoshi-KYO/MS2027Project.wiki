# 📋 概要
このページは、主にデザイナーに向けた「Gitを採用するにあたっての説明」や「Gitの使い方」を記述しています。

# 💻 そもそもGitとは？
「何が出来るか」という意味ではGoogleDriveやOneDriveのような **「クラウド」** としての役割を担っています。  
ですがGitにはこの2つと大きく違い、そして採用する最大の利点となる特徴があります。  
それは、Gitが **「バージョン管理ツールとして特化している」** という点です。  
普通のドライブとは違い、Gitでは「いつ」「誰が」「どういった点を」「どのように更新したか」を一目で見ることが出来ます。  
また、長く行う開発においてプログラマーと使用するツールを同じである(余計なツールを増やす必要がない)という点は、スムーズな開発を行うにあたっての追い風になります。  
[参考サイト](https://qiita.com/sun_22/items/e07a93b50ca63bbe0acf)  

# ❓ 実際どんなメリット・デメリットがある？
では実際に、デザイナーがバージョン管理や素材アップにGitを使用する事になるとどのようなメリット・デメリットがあるのか、様々な視点から見てみましょう。
## メリット
### プログラマーから見たメリット
* **素材を実装するにあたってDriveなどのツールを仲介する必要がなくなる**
* Gitのノウハウがあるため不具合に強い
### デザイナーから見たメリット
* **Unityのエディター画面や実行画面で自分の素材がどのように映るかを常に確認できる**
* 最新状態のゲームだけでなく、古いバージョンもいつでもプレイできる状態である為、差分を見ながら意見を出しやすい
* プログラマーと同じツールを使用することで連携が取りやすい  
>ただ、デベロッパーとの連携が必要になったとき、以下が原因でちょっと困ったことが出てくるんです  
>デザイナーはコードを扱わないし、デベロッパーはデザインリソースを扱わないチームとしては、  
>仕事を成し遂げるのに色々とツールを使用する一緒に作業をしないといけないチームが、同じツールを使ってもいないのにどうやって連携できるのでしょうか。  
>つまるところ、共通の基盤である「信頼できる唯一の情報源（Single source of truth）」を見つけることが解決策となるのです。  
>-[Git についてデザイナーが知っておくべきこと](https://www.uxpin.com/studio/jp/blog-jp/git-for-designers/)  より引用
### チーム全体から見たメリット
* **discordと連携することで、素材を上げた際に自動的に通知を飛ばすことが出来る**
* 素材をあげた、変更した履歴を自由に見ることが出来る
## デメリット
* 学習コスト(簡単ではあるが一応...)
* GitHubDesktop,Unityのダウンロードが必要

## まとめ
**ある程度の学習コストを払い、チーム全体の透明度上昇と連携強化に貢献する事が出来るツール**  
...という認識でいてくれるとありがたいです。

# 👜 事前準備
## GitHubDesktopの準備
[リンク](https://github.com/apps/desktop?locale=ja)からGitHubDesktopをダウンロードします。  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/b8a81b8d-b97e-45a6-b663-e79f48d1361a"/>  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/5fa08a42-c253-4fa9-8089-6b4847edf22e"/>  
  
GitHubDesktopSetup-x64.exeを叩いてGitHubのアカウントでログインしたら、以下の手順を踏みこのプロジェクトと連携させましょう。  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/0bb6cad0-7293-4d42-a5e2-42dcaf9795f1"/>  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/66076761-5cd7-4608-9426-379d552da4da"/>  
※Chooseからプロジェクトを保存するローカルパスを指定しましょう(Cドライブ直下がおすすめ)  

以下のような画面になればOKです。  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/405599a3-0124-43cf-b8f8-0f8974e1ad80" />

[GitHub Desktopの使い方](https://qiita.com/yasu_qita/items/3a24322f0ebdd443ba7e)の「GitHub Desktopのインストール手順」を参考

## Unityの準備
[リンク](https://unity.com/ja/download)からUnityHubをダウンロードします。  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/83c5da0a-9982-473e-b036-940029ac3181" />  

UnityHubSetup-x64.exeを叩き、インストール先の指定やインストールが終了したらUnityHubを起動しましょう。  
まだこのままではUnity本体が入っていないので、今回の制作で使用するバージョンである **【6000.3.23f1】** をインストールします。  
モジュールはなにも必要ないので、そのままインストールしましょう。  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/ee4e4750-6d1d-484d-ac7e-05231c0c8fa4" />
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/5edba302-2bd1-4aee-8fe0-d8547b42dd25" />  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/5ee3cf0e-d6c8-4121-af3e-713d96c83167" />  

インストールが終わったら、実際にプロジェクトを追加します。  
`追加->ディスクから加える`を選択し、先ほどGitHubDesktopからローカルパスに保存したプロジェクトを開きます。  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/090150bc-f9b3-48f9-a5b3-1ae883d147bd" />
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/55a83a33-cc0d-4ffe-8a2b-c2b0efd923a6" />  
↑これらのファイルがあるフォルダを開く！  

以下のようにGCGのプロジェクトがあればOKです。  
※念のため開いてみるのも良い  
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/763c0371-7a0f-4b7b-8097-135e75844a87" />  

[Unity Hub 日本語版ダウンロード＆インストール方法・初心者向けガイド](https://webspot.info/unity-hub-japanese-download/)を参考

# 📝 使い方
## 素材のアップロード

## コミット＆プッシュ

