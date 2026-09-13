# 📋 概要

このプロジェクトのマルチプレイヤー実装には Unity公式の **[Netcode for GameObjects](https://docs-multiplayer.unity3d.com/netcode/current/about/)**(以下NGO)を使用しています。

- パッケージ: `com.unity.netcode.gameobjects` (2.13.2) / 依存パッケージ `com.unity.transport` (2.6.0)
- 導入・初期設定は [ツール: Unity MCP(mcp-unity)の使い方](ツール:-Unity-MCP(mcp-unity)の使い方) のMCPツール経由で実施済みです

# ✅ 現在のセットアップ状態

`Assets/Programmer/Scene/InGame/MainScene.unity` に以下が設定済みです。

| GameObject | コンポーネント | 内容 |
|---|---|---|
| `NetworkManager` | `NetworkManager` | ネットワーク接続全体を管理するシングルトン |
| `NetworkManager` | `UnityTransport` | 実際の通信を行うトランスポート層。`NetworkManager`の`Network Transport`欄に割り当て済み |

また `Assets/DefaultNetworkPrefabs.asset` が自動生成されています。ネットワーク越しにSpawnしたいプレハブ(Playerなど)はここに登録していきます。

> `NetworkManager`はシーンを跨いで自動的に破棄されない(内部で`DontDestroyOnLoad`相当の処理をします)ので、**シーンに複数配置しないでください**。他のシーンから起動する場合も、最初にロードされるシーンに1つだけ置く運用にしてください。

# ▶️ 使い方

## ホスト/サーバー/クライアントを開始する

`NetworkManager`のInspectorにある以下のボタン(Play Mode中のみ有効)、またはコードから呼び出せます。

| 呼び方 | 内容 |
|---|---|
| `NetworkManager.Singleton.StartHost()` | サーバー+ローカルクライアントを兼ねる。1人目・動作確認用に便利 |
| `NetworkManager.Singleton.StartServer()` | サーバーのみ(画面には映らない専用サーバー用) |
| `NetworkManager.Singleton.StartClient()` | 既に立っているホスト/サーバーへ接続するクライアント |

接続先アドレスは `NetworkManager`の`UnityTransport`コンポーネント → `Connection Data`欄で設定します(デフォルトは `127.0.0.1` : `7777`)。

> ⚠️ この`7777`番ポートは**ゲーム自体の通信ポート**です。[mcp-unityが使うポート(8090/8091)](ツール:-Unity-MCP(mcp-unity)の使い方)とは全く別物なので混同しないでください。

## ネットワーク対応スクリプトを書く

- 同期させたいGameObjectには `NetworkObject` コンポーネントを付ける(Prefab化してSpawnする場合は`DefaultNetworkPrefabs`への登録が必要)
- スクリプトは `MonoBehaviour` ではなく `NetworkBehaviour` を継承する
- サーバーだけが実行してよい処理は `IsServer` で分岐、クライアント固有処理は `IsOwner` / `IsClient` で分岐する
- 値の同期には `NetworkVariable<T>`、RPC呼び出しには `[ServerRpc]` / `[ClientRpc]` 属性を使う

```csharp
public class Example : NetworkBehaviour
{
    private NetworkVariable<int> hp = new NetworkVariable<int>(100);

    void Update()
    {
        if (!IsOwner) return; // 自分の操作対象以外は入力を受け付けない
        // ...
    }

    [ServerRpc]
    void DamageServerRpc(int amount)
    {
        hp.Value -= amount; // 値の変更はサーバー権限で行う
    }
}
```

## GameObjectをネットワーク上に生成(Spawn)する

`Instantiate`だけでは他のクライアントに反映されません。サーバー/ホスト側で以下のように呼びます。

```csharp
var obj = Instantiate(prefab, position, rotation);
obj.GetComponent<NetworkObject>().Spawn();
```

# ⚠️ 注意点

| 項目 | 内容 |
|---|---|
| Spawnはサーバー権限のみ | `NetworkObject.Spawn()` はサーバー/ホストでしか呼べません。クライアントから呼ぶと例外になります |
| プレハブ登録忘れ | Spawnしたいプレハブは事前に `Assets/DefaultNetworkPrefabs.asset` へ登録しておく必要があります(登録し忘れると接続先で正しく生成されません) |
| ローカルでの複数人テスト | Unity Editorは1プロジェクトにつき1インスタンスが基本のため、ホストとクライアントを同時にローカルでテストするには**ビルドしたexeを複数起動**するか、[ParrelSync](https://github.com/VeriorPies/ParrelSync)のようなツールでエディターを複製する必要があります(現状このプロジェクトには未導入) |
| バージョン固定 | チーム全員で `com.unity.netcode.gameobjects` のバージョンを揃えてください。バージョンがずれるとシリアライズ形式の差で接続できないことがあります |
| ファイアウォール | 実機・他PCとの接続テストでは、Windowsファイアウォールが `UnityTransport` の通信(既定7777番ポート/UDP)をブロックしていないか確認してください |
| Editor⇔Buildの混在 | Editor上のホストとビルド版クライアントなど、異なる実行形態同士でも通常は接続できますが、**NGOのパッケージバージョンが揃っていること**が前提です |

# 🛠️ 参考

- 公式ドキュメント: https://docs-multiplayer.unity3d.com/netcode/current/about/
- 公式サンプル集: https://github.com/Unity-Technologies/com.unity.netcode.gameobjects (Samples~ 以下)
