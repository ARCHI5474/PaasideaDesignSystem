# Kinlove Soft Design 2.0

* **バージョン**: 2.0.0
* **基本コンセプト（再構成）**: 見やすく、触れやすく。
* **適用範囲**: Kinlove 系のWebサイト・Webサービス（想定）
* **資料区分**: 旧世代アーカイブ・再構成版

> 本書は Pasidea DesignSystem 以前、Google Design を参考にする前の Kinlove Soft Design を記録するための再構成資料です。旧版の原本、公開日、当時の具体的な実装は確認できていません。以下の設計思想、仕様、コード、世代ごとの変更内容は、独自デザイン体系として再構成した参考案であり、当時の確定仕様ではありません。

---

## 第1部：設計の概要 — 丸みとカード型インターフェース

1.0の淡い配色を引き継ぎ、情報を区切るカードと角丸を中心に画面全体の統一感を高める設計です。柔らかな影や大きめの余白によって、内容のまとまりを分かりやすくします。

### 1.1 基本方針

* カードを同じ角丸・内側余白でそろえる。
* 白いカードと淡色の背景を使い分ける。
* 影はカードと背景の境界を補うために使う。
* 主操作と補助操作を色の強さで区別する。

## 第2部：色と形状

### 2.1 カラー（参考値）

| 役割 | 値 | 用途 |
| :--- | :--- | :--- |
| メイン | `#3672B9` | 主ボタン |
| 背景 | `#EEF3F9` | 全体 |
| カード | `#FFFFFF` | 情報カード |
| 淡色 | `#E0EDFC` | 選択・補助操作 |
| 文字 | `#263548` | 本文 |
| 境界線 | `#D9E4F0` | 区切り |

### 2.2 タイポグラフィ・寸法

日本語を読みやすく表示できるシステム標準のサンセリフ体を基本とします。

| 項目 | 参考仕様 |
| :--- | :--- |
| 見出し | 26px / 700 |
| 本文 | 16px |
| 補足 | 14px |
| ボタン角丸 | 12px |
| カード角丸 | 16px |
| 余白 | 8 / 12 / 16 / 24 / 32px |

## 第3部：レイアウト

* カード一覧は横幅に応じ自動的に折り返す。
* 少数のアイテムは十分な余白を取って配置する。
* 画面をカードで埋める必要はなく、長い本文は通常の文章として表示する。

## 第4部：コンポーネント

| 部品 | ガイド |
| :--- | :--- |
| Primary Button | 青背景・白文字。 |
| Secondary Button | 淡色背景・濃い文字。 |
| Soft Card | タイトル、内容、必要な操作をまとめる。 |
| Search Field | 検索欄と検索を実行する操作を組み合わせる。 |
| Link List | 項目を一定間隔で並べる。 |
| Notice | 成功・注意・失敗を短い文とともに表示する。 |

## 第5部：操作と動き

ホバー時に色や影を変化させ、押下時にはごく軽く縮小する。150〜180ms程度を参考とする。

* 選択状態やエラーは色だけで判断させない。
* キーボード操作時のフォーカス表示を残す。
* 無効部品は実行できない状態にする。

## 第6部：CSS実装例

以下は本書の参考仕様を表現するための抜粋です。旧版の実際のCSSではありません。

```css
.soft-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr));
  gap: 16px;
}
.soft-card {
  background: #fff;
  padding: 20px;
  border-radius: 16px;
  box-shadow: 0 4px 14px rgb(39 69 105 / 8%);
}
.soft-button {
  min-height: 44px;
  border: 0;
  border-radius: 12px;
  padding: 10px 18px;
  background: #3672b9;
  color: #fff;
  font: inherit;
  transition: transform 160ms ease;
}
.soft-button:active:not(:disabled) {
  transform: scale(.98);
}
@media (prefers-reduced-motion: reduce) {
  .soft-button { transition: none; }
  .soft-button:active:not(:disabled) { transform: none; }
}
```

## 第7部：世代の位置付け（再構成）

1.0の単純な情報ボックスをカード型に整理し、操作部品の種類と外観を増やす。3.0では色や寸法を共通変数として管理する。

* 前の版: [Kinlove Soft Design 1.0](kinlove_soft_design_1_0.md)
* 次の版: [Kinlove Soft Design 3.0](kinlove_soft_design_3_0.md)

---

本書は歴史整理用の参考資料です。原本が見つかった場合は原本を優先してください。
