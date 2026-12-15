# CHRONO-VAULT
３Dプログラムの後期課題プロジェクト

3本のマスターキーを集め、警備AIの目を盗んで保管庫から脱出する 3Dステルス脱出アクションです。

| 項目 | 内容 |
|---|---|
| エンジン | Unreal Engine 5.7 |
| 実装 | ブループリントのみ（C++なし） |
| プラグイン | UE標準内蔵のみ（追加インストール不要） |
| 起動 | `ChronoVault.uproject` をダブルクリック → `L_Title` または `L_ChronoVault` を開いてプレイ |

## 操作

| 操作 | キーボード・マウス | ゲームパッド |
|---|---|---|
| 移動 / 視点 | WASD / マウス | 左 / 右スティック |
| ジャンプ | Space | A |
| ダッシュ | Shift（長押し） | LB |
| 操作（レバー） | E | X |
| 構える（銃の入手後） | 右クリック（長押し） | LT |
| 撃つ | 左クリック（長押しで連射） | RT |
| リロード | R（短押し） | B |
| ポーズ | P / Tab | Menu |
| メニュー選択 | ↑↓ / W・S / Tab、決定は Enter / Space（マウスも可） | 十字キー / 左スティック、決定は A |
| 開発用リセット | R（1秒長押し） | なし |

## 進め方
1. **エントランスホール** 光るスイッチを踏んで扉を開け、Key001 を取る
2. **監視回廊** 入口でハンドガンを拾う（正面の的で試し撃ちできる）。警備AIはやり過ごしても、撃って倒してもよい（4発）。移動床で縦穴を渡って Key002 を取る
3. **中央制御室** 2本のレバーを引いて隔壁を開け、Key003 を取る
4. **脱出ゲート** 3本の鍵で最終マスター扉を開け、高所と柵の向こうにある2つの的を撃ってゲート隔壁を開ける。脱出ポッドに入ればクリア

弾は12発（予備は無限）。撃たれた警備AIは撃った場所を調べに来ます。

緑の光はセーブポイントです。HPが0になるとゲームオーバーになり、最後のセーブ時点から再開できます。

## フォルダ構成

```
ChronoVault.uproject
Config/                  プロジェクト設定
Documents/               仕様書・課題資料・実装ガイド・作業メモ
SourceArt/Audio/         効果音の元ファイル（wav、自作音源）
Content/
├ ChronoVault/           このゲームで制作したアセット
│ ├ Core/               GameMode, GameInstance, PlayerController
│ ├ Player/             BP_Player, BPI_Player
│ ├ Enemy/              BP_MyCharacter, AIController, BT, BB, BTT, BTD
│ ├ Gimmick/            扉, 鍵, スイッチ, レバー, 移動床, ダメージ床, ゴール, 射撃の的
│ ├ Weapon/             BP_Bullet, BP_GunPickup
│ ├ Save/               BP_SavePoint, BP_MySaveGame
│ ├ Data/               DT_KeyStatus, S_KeyStatus
│ ├ UI/                 タイトル, HUD, ポーズ, ゲームオーバー, クリア
│ ├ Input/              IMC_MyDefault, IA_*
│ ├ Environment/        BP_TileField（壁・床パネルの自動配置）
│ ├ Materials/          Master / Instances
│ ├ Characters/         Belica 用の IK リグ・リターゲッター・リターゲット済みアニメ、M_Hidden
│ ├ Meshes/             SM_Key
│ ├ Effects/            N_SaveLight, M_SaveLight
│ ├ Audio/              BGM / SE
│ └ Levels/             L_Title, L_ChronoVault
├ Characters/            UE標準マネキン（アニメーションのリターゲット元）
└ Fab/                   Fabの無料素材（使用分のみ・1024px以下に軽量化）
  ├ MagmaSciFiPistol/
  ├ ParagonLtBelica/
  ├ SciFiHallway_Apoc/
  └ SciFiLite_LumaxStudio/
```

## 使用素材
- Magma - Scifi Pistol（AF Creations / Fab 標準ライセンス）：ハンドガン
- Paragon: Lt. Belica（Epic Games / Fab 標準ライセンス）：プレイヤー（標準スキン）と警備AI（HeavyArmor スキン）
- Sci FI Hallway Asset Pack（Apoc / Fab 標準ライセンス）
- Sci-Fi Lite Sample Pack（Lumax Studio / Fab 標準ライセンス）

このリポジトリは課題提出のため、担当教員の指定により公開しています。`Content/Fab/` の素材は Fab 標準ライセンスに基づくもので、このプロジェクト以外での再利用・再配布はできません。

仕様書の各項目と実装の対応は [Documents/実装ガイド.md](Documents/実装ガイド.md) を参照してください。
