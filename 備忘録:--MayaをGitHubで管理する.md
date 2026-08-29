# 📋 概要
このページではMayaをGitHubで管理し、共同開発する為の手順についてまとめています。

# ➡️ 手順
| 目次 |
| :--- |
| [リポジトリを作成する(作成者向け)](#リポジトリを作成する) |
| [リポジトリに招待する(作成者向け)](#リポジトリに招待する) |
| [リポジトリの招待を受ける(利用者向け)](#リポジトリの招待を受ける) |
| [リポジトリをクローンする(利用者向け)](#リポジトリをクローンする) |
| [作業する](#作業する) |

## リポジトリを作成する
GitHubDesktopを開き、FileからNew repositoryを選択します。
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/8605485d-ad86-4dc4-85d5-dad7cb10512f" />  
リポジトリの名前、作業環境のローカルパスを決めます。ここで決めたローカルパス以降のフォルダの変更が追跡されるようになります。  
画像の場合、C:\ModelCreate\以降の階層が全て追跡されるようになります。すでにある開発環境(ローカルフォルダ)を指定することも出来ます。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/397306b6-8065-44ca-9b2d-adfef947dd4e" />   
作成後、publish repositoryを選択することでリポジトリがリモート上に作成されます。 
リモート上の名前等の設定はデフォルトのままで結構です。
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/c247e639-1162-4224-ad68-fe1e6291e3d1" />  
<img width="900" height="450" alt="スクリーンショット 2026-06-19 135415" src="https://github.com/user-attachments/assets/c70bfc80-b5e9-47e0-920e-a44333183851" />

## リポジトリに招待する
[GitHubのホームページ](https://github.com/)の左上にあるハンバーガーメニューを開くと、先ほど作成したリポジトリがあるのでそれを開きます。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/48741f17-b8f7-498d-ac25-930c5987718a" />  
これがリポジトリのページになります。先ほどの作成の確認をそのまま行っていれば、private(非公開のリポジトリ)の設定になっているはずです。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/e8020295-2afc-46a2-9205-9ba9ffd9e6ff" />  
タブのSettingsを開き、Access内のCollaboratorsを選択すると、リポジトリに招待する事が出来ます。  
Add peopleをクリックし、招待したい相手のGithubユーザー名を入力しましょう。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/f17bf09a-743a-48ea-b6ef-2b6e8248dc09" />  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/6f6da2ba-6bfc-4ae6-9451-82466838060f" />  

## リポジトリの招待を受ける
招待を受け取ると画面右上のメールボックスに届きます。開いて招待を受けましょう
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/55d25436-19bc-40d9-beb6-34071a88e73a" />
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/63896cfe-0fb0-408d-9b2b-937ceadebbba" />

## リポジトリをクローンする
GitHubDesktopを開き、FileからClone repositoryを選択します。
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/a8b4476b-6438-4765-a62d-be2eb7e0ad88" />  
クローンできるリポジトリの一覧が出るので、保存するローカルパスを選択してCloneを選びます。  
リポジトリ作成時にすでにある開発環境を指定していた場合、ローカルフォルダ内に該当のデータがあるので確認してみてください。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/bec9584f-d528-4770-b330-e5f64d6153c4" />  

## 作業する
手元にMayaが無いのでBlenderで試します...  
### GitIgnoreの追加
今のままでは全てのファイルの変更が追跡されてしまいます。  
文字通り「全て」です。追う必要のない一時ファイルやバックアップファイルまで追跡されるので、上げるデータが肥大化してしまいます。  
その為、必要のないファイルは.gitignoreというファイルに記述して追跡しないようにしましょう。  
コードは以下になります、基本的にキャッシュを弾いているような感じです。(ファイルを渡します)  
```
# ==========================================
# OS
# ==========================================
.DS_Store
Thumbs.db
Desktop.ini

# ==========================================
# Blender
# ==========================================
*.blend1
*.blend2
*.blend3
*.blend4
*.blend5

# 自動保存
*.blend@

# 一時ファイル
quit.blend

# ==========================================
# Maya
# ==========================================

# Autosave
autosave/

# Mayaログ
*.log

# 一時ファイル
*.swatches
*.tmp

# Crash
MayaCrashLog*

# ==========================================
# Houdini
# ==========================================

# Houdini Temp
temp/
tmp/

# Backup
*.hip~
*.hipnc~
*.hiplc~

# Houdini Cache
cache/
flip/
pyro/
sim/

# ==========================================
# 共通キャッシュ
# ==========================================

cache/
Cache/
Caches/

# ==========================================
# IDE
# ==========================================

.vscode/
.idea/

# ==========================================
# Python
# ==========================================

__pycache__/
*.pyc`
```
このフォルダをクローン時に指定したローカルフォルダに保存します。  
するとGitHubDesktopに追加が反映されるのでCommitとPushを行います。CommitとPushについては[データの作成](#データの作成)で詳しく解説しています。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/fa7234f0-1f44-4d1b-85da-4f95552dc863" />

### データの作成  
Maya等で作成したSceneのファイルをクローン時に指定したローカルフォルダに保存します。  
今回は作成時のデータを保存するDevelopフォルダというものを作成し、そこに保存してみます。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/0b2e7319-f5c5-4c96-907d-e3bc437111e3" />  
すると、GitHubDesktop上に追加項目として「Develop\Untitled.blend」というファイルが追加されているのが確認できます。  
コミットメッセージを書いてCommitボタンを押すとローカル上のリポジトリに変更が反映されます。この時の緑のマークはファイルの追加を表します。  
**この段階ではリモート上にアップロードされていないので、相手は変更を見ることが出来ません**  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/82c7e73f-da0c-4310-b92a-4699fdf81475" />  
Commit後、画面上部のPushボタンを押すことでリモート上にデータがアップロードされます。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/2d26f352-8e32-45fa-8e08-4f0ed8d7ab73" />  

### データの変更
とりあえずPositionを移動させてScaleを適当に弄ります  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/fe1ea68c-0dbc-4e8e-8f16-d0eae627b848" />  
すると、追加時は緑のマークでしたが今回はオレンジのマークになっているはずです。  
これが変更を表すマークとなっているので、先ほどと同じようにCommit→Pushを行います。
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/3a6644f4-c02b-405d-845e-3131e2fcbf10" />

### データの受け取り
画面上部のFetchボタンを押すことで、リモート上に追加や変更が無いかを確認する事が出来ます。
後述しますが基本的最新データで作業を行うことになるので、**必ずFetchを行い最新データであることを確認してから作業してください。**
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/ddcd27ba-e24c-4d46-af8d-862ce163fb94" />  
もし変更があった場合はFetchボタンがPullボタンに変わります。しっかりと押して変更を受け取りましょう。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/a7b6f624-b94b-403a-973f-5bd726ec9c81" />　　
変更の履歴はHistoryから見ることが出来ます。  
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/bff5880c-6921-4a5c-b164-5b83903ae9d1" />

### 諸注意・おまけ
* **同じファイルを同時に弄る事はやめましょう**  
例えばAさんがCharA.mbのポジションを変更、BさんがCharA.mbの骨付けを同時に行った時、同じファイル内の変更が2つ来る為Gitがどちらの変更を優先すればよいか分からなくなります。  
するとPush時にエラーが出るので、基本的には後にPushした方の作業を取り消さなければなりません。(ブランチを切ることでどちらを優先するか選ぶ、または両方いい感じに適用することも出来ますが、作業が増える & Mayaのデータはバイナリデータなので基本的に後者が出来ないのでここでは割愛します。[気になる場合](https://zenn.dev/shunsuke_stack/articles/git-conflict-basics-for-beginners))  
違うファイルならばどれだけ触っても問題ないので、作業環境(操作するScene)は必ず分けましょう。  

* **フォルダの追加がGitHubDesktopに変更として追加されない？**  
フォルダはGitの追跡対象外です。中にデータ(txtでもmbでもfbxでも)が追加されることで初めて追跡されます。  
[データの作成](#データの作成)でも緑マークの傍をよく見ると、フォルダは変更内容に無いですがデータのパスは追跡されています。  

* **Discordを使った進捗確認について**  
Discordのチャンネル編集にあるウェブフックを使うことで、PushしたことをDiscordに通知する事が出来ます。  
+αのような要素なのでここでは[参考サイト](https://qiita.com/NaritaShosei/items/1be61bd0bf31caada692)を載せるだけに留めますが、便利なのでぜひやってみてください。  
(こういうやつ)  
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/9cbff557-ed1f-435d-8652-70a72348b0c0" />


