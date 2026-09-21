# CS_Matching

概要: CS_Matchingに関連する実装をまとめたページです。

実装物:
| クラス名 | ファイル |
|---|---|
| ? | Assets\Programmer\Script\NetWork\CS_Matching.cs |

## CS_Matching
概要: NetworkManager を使用したマッチングホスト/クライアントの起動処理を担当する MonoBehaviour。
実装場所: Assets\Programmer\Script\NetWork\CS_Matching.cs
作成者: 不明
作成日: 不明

主要なフィールド:
| フィールド名 | 型 | 説明 |
|---|---|---|
| _maxPlayers | int | マッチング参加者最大数（定数：4）|
| _matchingWaitingSceneName | string | マッチング待ちのシーン名（シーンは [SerializeField] で外部設定可能）|
| MaxPlayers | int | _maxPlayers のゲッタープロパティ |

メソッド:
- StartAsHost(): ホストとしてマッチングを開始する。NetworkManager をホスト起動し、MatchingWaitingScene に遷移させる。
- StartAsClient(string ip): クライアントとしてマッチングに参加する。指定 IP の 7777 ポートに接続してクライアント起動。
---