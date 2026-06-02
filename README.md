# LandscapeDeform

Unreal Engine 5.3 で制作した、Landscape の足跡・接触跡表現を検証するポートフォリオプロジェクトです。  
Render Target / Runtime Virtual Texture / Virtual Heightfield Mesh を組み合わせ、キャラクターやオブジェクトの接触情報を地形表現へ反映するワークフローを構築しています。

## Demo

| Landscape deformation demo |

<img width="356" height="200" alt="deform_demo" src="https://github.com/user-attachments/assets/a66d120c-5097-4a8b-9610-ceff47f11ce5" />


## 概要

雪や砂のような柔らかい地面を歩くと凹みが残る――そんな表現を、本プロジェクトでは GPU ベースの仕組みで検証しています。Runtime Virtual Texture (RVT) を用いて変形情報を蓄積し、元の Landscape ジオメトリを直接書き換えるのではなく、その上に配置した Virtual Heightfield Mesh に高さ変位を適用することで地形を動的に変形させます。

プレイヤーの移動に追従する正射投影カメラ (BP_Capture) がシーンの Custom Depth と Scene Depth を Render Target に描き出し、接触がある部分だけを黒、その他を白で塗りつぶしたマスクを生成します。このマスクは過去の変形情報と合成され、RVT を介して Virtual Heightfield Mesh に転送されることで、地表の色や陰影、凹凸表現に反映されます。アクター側では Custom Depth を有効にすることでカメラが接触箇所を正しく検出でき、プレイヤーや車両が動くたびにリアルタイムで足跡や走行跡が残ります。

このように、描画パイプラインを活用したワークフローにより、見た目の変化をリアルタイムに反映しつつもパフォーマンスを維持でき、Blueprint やマテリアル側で柔軟に調整可能な構成を実現しています。

## 実装ポイント

- 正射投影カメラを備えた BP_Capture により、プレイヤーの真下からシーンをキャプチャし、Custom Depth と Scene Depth を利用して接触マスクを生成する。
- RT_Capture / RT_Persistant を使用して、生成したマスクを一時的に保存し、M_DrawToPersistant で過去の変形情報と合成して蓄積する。マスクは白背景に黒い接触部が描かれ、アクターが移動するたびに更新される。
- M_DepthCheck および関連ポストプロセスマテリアルでは、Depth バッファを参照して地形とオブジェクトの接触を判定し、シーンの白黒出力を制御する。Custom Depth を有効化したアクターのみがマスクに影響を与える。
- RVT と M_Landscape / M_VHM_Landscape により、蓄積された変形マスクをランドスケープの色・陰影・高さに反映する。特に Virtual Heightfield Mesh では、RVT に蓄積された高さ情報を読み込み、Landscape の上に配置したメッシュを物理的に変位させることで凹凸を表現する。
- Scene Depth と Custom Depth の両方を利用して高さデータを取得し、実際の接触部分のみが凹む自然な足跡を実現する。
- Third Person Template をベースにした検証環境で、Enhanced Input と組み合わせてキャラクター操作を確認できる。

## 処理フロー

1. キャラクターや対象オブジェクトが Landscape 上を移動する。
2. プレイヤーの下に追従する正射投影カメラ (BP_Capture) がシーンをキャプチャし、Custom Depth と Scene Depth を参照して接触マスクを生成する。マスクはポストプロセスマテリアルにより、接触部分が黒、それ以外が白として描画される。接触対象となるアクターは Custom Depth を有効にしておく必要がある。
3. 生成されたマスクは RT_Capture に一時保存され、M_DepthCheck で深度差などを利用した補正を行った後、M_DrawToPersistant を介して RT_Persistant に合成・蓄積される。これにより過去の足跡と新しい足跡が統合された永続的な変形マップが形成される。
4. RT_Persistant に蓄積されたマスクは、Runtime Virtual Texture に書き込まれ、高さ情報として保存される。
5. M_Landscape と M_VHM_Landscape はこの RVT をサンプリングし、ランドスケープの色・陰影・マテリアルブレンドや Virtual Heightfield Mesh の Z 変位に反映する。Virtual Heightfield Mesh はランドスケープの上に配置されたメッシュであり、RVT から読み取った高さ値に基づいて動的に変位するため、凹凸を物理的に表現できる。
6. 結果として、キャラクターの足跡や車両の轍がリアルタイムで地表に残り、蓄積されたマスクが更新されることで持続的な痕跡表現が実現する。必要に応じてフェード処理を追加することで跡を徐々に消すこともできる。

## 使用技術

- Unreal Engine 5.3
- C++
- Blueprint
- Material Editor
- Render Target
- Runtime Virtual Texture
- Virtual Heightfield Mesh
- Enhanced Input
- Lumen
- Virtual Shadow Maps

## ディレクトリ構成

```text
LandscapeDeform
+-- Config
|   +-- DefaultEngine.ini
|   +-- DefaultGame.ini
|   +-- DefaultInput.ini
+-- Content
|   +-- LandscapeDeformation
|   |   +-- Blueprints
|   |   +-- Materials
|   |   +-- Textures
|   +-- Megascans
|   +-- StarterContent
|   +-- ThirdPerson
+-- Source
|   +-- LandscapeDeform
|       +-- LandscapeDeformCharacter.cpp
|       +-- LandscapeDeformCharacter.h
|       +-- LandscapeDeformGameMode.cpp
|       +-- LandscapeDeformGameMode.h
+-- LandscapeDeform.uproject
```

## セットアップ

1. Unreal Engine 5.3 をインストールする
2. このリポジトリを clone する
3. `LandscapeDeform.uproject` を開く
4. 必要に応じて Visual Studio / Rider で C++ プロジェクトファイルを生成する
5. `ThirdPersonMap` を開き、Play In Editor で動作を確認する

