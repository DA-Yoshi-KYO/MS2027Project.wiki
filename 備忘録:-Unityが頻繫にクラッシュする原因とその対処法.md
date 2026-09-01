# Unity Editorが頻繁にクラッシュする(D3D12 Device Removed / TDR)

## 症状

- Unity Editorでライティング/ポストプロセスのVolume Profileや HDRP Asset を編集・保存した直後にEditorが突然クラッシュする
- `Editor.log` に以下のようなスタックトレースが残る

```
D3D12Fence::Wait(xxxx) error: got 18446744073709551615. Device removal.
d3d12: swapchain present failed (887a0005).
d3d12: Device removed reason (887a0005).
d3d12: Unrecoverable GPU device error! Run with -force-d3d12-debug and see logs for more info.
Crash!!!

0x00007FFXXXXXXXXX (KERNELBASE) RaiseException
0x00007FFXXXXXXXXX (Unity) LaunchBugReporter
...
0x00007FFXXXXXXXXX (Unity) CheckDeviceStatus
0x00007FFXXXXXXXXX (Unity) D3D12SwapChain::Present
0x00007FFXXXXXXXXX (Unity) GfxTaskExecutorD3D12::DoPresent
```

- `887a0005` = `DXGI_ERROR_DEVICE_REMOVED`
- クラッシュ発生タイミングは決まって **アセットの再インポート/シェーダー再構築の最中**(例: `HDRenderPipelineAsset.asset` や `HDRP High Fidelity.asset` などをインポートしているログ行の直後)

## 原因の切り分け(やったこと・分かったこと)

最初は「GPUスペック不足(Ray Tracing / Water Rendering / Volumetric Cloudsの負荷)」を疑ったが、以下の検証で否定された。

| 試したこと | 結果 |
|---|---|
| NVIDIAドライバを最新(Studioドライバ)に更新 | クラッシュ再発。エラーコード・発生箇所は更新前と完全に同一 |
| HDRP Assetの `supportRayTracing` / `supportWater` / `supportVolumetricClouds` を全て無効化 | それでもクラッシュ再発 |
| クラッシュ時のVRAM使用量を確認 | `CurrentUsage` はBudget(3.3GB)に対して 700MB前後しか使っておらず、VRAM不足ではなかった |

→ GPU自体やドライバの不具合ではなく、**Windowsの GPU応答タイムアウト(TDR: Timeout Detection and Recovery)の誤爆**と判明。

### TDR誤爆の仕組み

1. HDRP AssetやVolume Profileを変更すると、Unityはシェーダーバリアントの再構築など重い処理をメインスレッドで行う
2. その間、画面描画(`Present`)が数秒間止まる
3. Windowsは既定で「GPUが2秒応答しなければフリーズ」とみなし、**ディスプレイドライバを強制リセット**する(TDR)
4. UnityのD3D12バックエンドはこのリセットからの復帰に対応しておらず、`Device Removed` としてクラッシュする

GPU/ドライバ自体は壊れていない。Windows側のタイムアウト(既定2秒)が、Unity側の重い処理に対して短すぎることが根本原因。

## 対処法: TdrDelayレジストリ値を延長する

GPU応答待ちのタイムアウトを既定の2秒から延長する。

1. `Win + R` → `regedit` → Enter(管理者確認は「はい」)
2. 以下のパスに移動
   ```
   HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers
   ```
3. 右側で右クリック → **新規 → DWORD (32ビット) 値**、名前を `TdrDelay` にする(既にあれば流用)
4. ダブルクリックし、基数を **10進数** にして値を `10`(秒)に設定
5. PCを **再起動**

これでUnity側の重いインポート/シェーダー再構築処理が数秒〜10秒程度かかっても、Windowsが誤ってGPUをリセットしなくなる。

> ⚠️ これはWindows全体に効くシステム設定。あくまで「重い処理中の誤リセットを防ぐ」ワークアラウンドであり、それ以上に長時間GPUが本当にハングした場合は従来通りTDRが働く。

## 補足: 切り分けの参考になったログの見方

- `%LOCALAPPDATA%\Unity\Editor\Editor.log` / `Editor-prev.log` にクラッシュ時のスタックトレースとD3D12エラーが記録される
- `d3d12: Local memory usage: / Budget: / CurrentUsage:` の行でVRAM逼迫かどうかを確認できる(今回は逼迫していなかった)
- クラッシュ直前の `[WorkerN] Start importing ...` の行を見ると、何をインポート中にクラッシュしたかが分かる → 今回は毎回HDRP系アセットのインポート中だったことが決め手になった

## 環境

- Unity 6000.3.23f1
- GPU: NVIDIA GeForce RTX 3050 Laptop GPU (VRAM 4GB)
- OS: Windows 11
