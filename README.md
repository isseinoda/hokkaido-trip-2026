# 🚐 北海道一周キャンピングカー旅 2026

> 8人・2台・7日間の大冒険 | 2026年9月16日〜22日

## 🌐 公開URL

**https://isseinoda.github.io/hokkaido-trip-2026/hokkaido-trip.html**

## 📋 概要

早稲田大学の仲間8人で北海道をキャンピングカー2台で一周する旅行プランナーです。

| 項目 | 内容 |
|------|------|
| 期間 | 2026年9月16日（火）〜22日（月）／7日間 |
| 人数 | 8人 |
| 移動手段 | キャンピングカー2台（キャブコン） |
| ルート | 新千歳発着・反時計回り一周 |
| 総走行距離 | 約1,960km |
| テーマ | 🦞 北海道海鮮フルコース |

## 🗺️ ルート

```
新千歳空港 → 小樽 → 旭川（Day1）
→ 稚内・宗谷岬（Day2）
→ 網走（Day3）
→ 知床・ウトロ（Day4）
→ 釧路 → 帯広（Day5）
→ 函館（Day6）
→ 小樽 → 札幌 → 新千歳空港（Day7）
```

## ✨ 機能

- 🗺️ **インタラクティブマップ**（Leaflet.js + OpenStreetMap）
  - 全行程のルートを破線で描画
  - Day別カラーマーカー（クリックでポップアップ）
  - スポット登録でマーカー追加
  - Google My Maps との切り替え
- 📋 **旅程管理**（Day別スケジュール、費用概算、グルメ計画）
- ✅ **やることリスト**（進捗バー付き）
- 🎒 **持ち物チェックリスト**
- 📌 **スポットリスト**（フィルター・CSV一括インポート）
- 🤖 **AI旅程相談**（Anthropic API連携）
- ✏️ **インライン編集モード**
- 📤 エクスポート / 📥 インポート / 🔗 URLシェア

## 🛠️ 技術スタック

- 単一HTMLファイル（依存なし・オフライン動作）
- [Leaflet.js](https://leafletjs.com/) 1.9.4 — インタラクティブマップ
- [OpenStreetMap](https://www.openstreetmap.org/) — 地図タイル
- Anthropic Claude API — AI旅程相談機能
- localStorage — データ永続化

## 🚀 ローカルで起動

```bash
python3 -m http.server 8080
# → http://localhost:8080/hokkaido-trip.html
```

## 📝 更新方法

```bash
git add hokkaido-trip.html
git commit -m "変更内容"
git push
```

GitHub Pages に数分で自動反映されます。
