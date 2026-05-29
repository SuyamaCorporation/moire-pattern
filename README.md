# Moiré Pattern Generator

- rank: 140
- slug: moire-pattern
- category: P-art-experimental
- bucket: visual
- date: 2026-05-30

## 機能
- SVG で 2 レイヤ（上層/下層）を mix-blend-mode multiply で重ねモアレ発生
- 各レイヤ 3 種パターン（平行線/同心円/格子）・密度/角度/色を独立操作
- ドラッグで上層を平行移動・ホイールで上層回転（リアルタイム干渉縞変化）
- タッチ対応（1 本指ドラッグ）
- 位置リセット / SVG エクスポート

## 永続化
- localStorage キー: 未使用（純粋ビジュアル）

## 倫理ガード
- 著作権侵害なし（モアレ干渉模様は物理現象、自前 SVG 実装）
