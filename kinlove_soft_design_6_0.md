# Kinlove Soft Design 6.0

* **バージョン**: 6.0.0
* **基本コンセプト（再構成）**: 柔らかさ、使いやすさ、一貫性。
* **適用範囲**: Kinlove 系のWebサイト・Webサービス（想定）
* **資料区分**: 旧世代アーカイブ・再構成版

> 本書は Pasidea DesignSystem 以前、Google Design を参考にする前の Kinlove Soft Design を記録するための再構成資料です。旧版の原本、公開日、当時の具体的な実装は確認できていません。以下の設計思想、仕様、コード、世代ごとの変更内容は、独自デザイン体系として再構成した参考案であり、当時の確定仕様ではありません。

---

## 第1部：設計の概要 — 独自デザイン体系の統合

Kinlove Soft Designの考え方を、色・形・余白・部品・動き・実装ルールとしてまとめた最終世代の参考仕様です。柔らかさを単なる装飾ではなく、明快な情報構成と穏やかな操作体験に結び付けます。外部デザインシステムを設計基盤とするのではなく、独自のCSSと共通部品で構成します。

### 1.1 基本方針

* 分かりやすさ・操作性・快適性・見た目の順に判断する。
* 色は --soft- トークンで管理し、同じ役割には同じ値を用いる。
* カード、入力、ボタンの外観と状態をサービス間で統一する。
* ブランドの個性はテーマ色、イラスト、背景表現で調整する。
* 強い影・ぼかし・装飾を避け、低性能端末でも使用できるようにする。

## 第2部：色と形状

### 2.1 カラー（参考値）

| 役割 | 値 | 用途 |
| :--- | :--- | :--- |
| メイン（Blue） | `#306DB3` | 青系の主操作 |
| メイン（Green） | `#357C63` | 緑系の主操作 |
| 背景 | `#F2F6FB` | 全体 |
| パネル | `#FFFFFF` | コンテンツ |
| 選択 | `#E0EDFA` | 選択・強調 |
| 文字 | `#233548` | 本文 |
| 補助文字 | `#506376` | 説明 |
| 線 | `#D5E1ED` | 枠線・区切り |

### 2.2 タイポグラフィ・寸法

日本語を読みやすく表示できるシステム標準のサンセリフ体を基本とします。

| 項目 | 参考仕様 |
| :--- | :--- |
| 大見出し | 30px / 700 |
| 見出し | 22px / 600 |
| 本文 | 16px / 1.6 |
| ラベル | 14px |
| 角丸 | 8 / 12 / 18 / 24px |
| 余白 | 4 / 8 / 12 / 16 / 24 / 32 / 48px |
| 操作領域 | 48×48pxを基本 |
| 項目間隔 | 8px以上 |

## 第3部：レイアウト

* 600px未満は原則として一列、600px以上では必要に応じ複数列を採用する（参考）。
* 本文の横幅は読みやすさを優先し、画面全幅に引き伸ばさない。
* カードで分ける必要がない情報には見出しや余白を使う。
* 固定ナビゲーションや通知が本文・主要操作を覆わないようにする。

## 第4部：コンポーネント

| 部品 | ガイド |
| :--- | :--- |
| Primary Button | 主操作を明確に示し、同じ操作グループでは多用しない。 |
| Secondary Button | 淡色または枠線で補助操作を示す。 |
| Icon Button | 意味の分かる名前を付け、十分な操作領域を設ける。 |
| Soft Card / Panel | 関連する情報をまとめ、透明感は任意とする。 |
| Text Field / Search | ラベルと入力エラーの説明を備える。 |
| Toggle / Checkbox | 有効・無効、選択・未選択を明確に区別する。 |
| Tabs / Navigation | 現在地や切り替え先を明示する。 |
| Dialog | フォーカスを適切に管理し、閉じ方を明示する。 |
| Toast / Progress | 結果・処理中・進捗を文字でも伝える。 |

## 第5部：操作と動き

通常の操作反応は150〜280msを目安にする。押下の弾性、フェード、小幅スライドを統一する。読み込み時の淡い光は処理中の補助に限定し、完了時には停止する。省モーション設定では移動・弾性・流光を止める。

* 選択状態やエラーは色だけで判断させない。
* キーボード操作時のフォーカス表示を残す。
* 無効部品は実行できない状態にする。

## 第6部：CSS実装例

以下は本書の参考仕様を表現するための抜粋です。旧版の実際のCSSではありません。

```css
:root {
  --soft-accent: #306db3;
  --soft-on-accent: #fff;
  --soft-bg: #f2f6fb;
  --soft-panel: #fff;
  --soft-text: #233548;
  --soft-muted: #506376;
  --soft-border: #d5e1ed;
  --soft-selected: #e0edfa;
  --soft-radius-sm: 8px;
  --soft-radius-md: 12px;
  --soft-radius-control: 18px;
  --soft-radius-panel: 24px;
  --soft-space: 8px;
  --soft-shadow: 0 6px 20px rgb(35 53 72 / 8%);
  --soft-ease: cubic-bezier(.22, .85, .3, 1);
  --soft-return: cubic-bezier(.3, 1.2, .6, 1);
}
[data-color="green"] { --soft-accent: #357c63; }
[data-theme="dark"] {
  --soft-accent: #9bc8fa;
  --soft-on-accent: #13283d;
  --soft-bg: #15202d;
  --soft-panel: #233143;
  --soft-text: #edf3fa;
  --soft-muted: #bbc8d8;
  --soft-border: #4d6074;
  --soft-selected: #324c68;
}
[data-theme="dark"][data-color="green"] {
  --soft-accent: #9ed7b9;
  --soft-on-accent: #163326;
}
.soft-card {
  padding: calc(var(--soft-space) * 3);
  border-radius: var(--soft-radius-panel);
  background: var(--soft-panel);
  color: var(--soft-text);
  box-shadow: var(--soft-shadow);
}
.soft-button {
  min-height: 48px;
  min-width: 48px;
  padding: 0;
  border: 0;
  background: transparent;
  font: inherit;
}
.soft-button-inner {
  display: grid;
  min-height: 48px;
  padding: 0 20px;
  place-items: center;
  border-radius: var(--soft-radius-control);
  background: var(--soft-accent);
  color: var(--soft-on-accent);
  transition: transform 220ms var(--soft-return);
}
.soft-button:active:not(:disabled) .soft-button-inner {
  transform: scale(.97);
}
.soft-button:disabled { opacity: .5; cursor: not-allowed; }
:where(button, a, input, select, textarea):focus-visible {
  outline: 2px solid var(--soft-accent);
  outline-offset: 3px;
}
@media (prefers-reduced-motion: reduce) {
  .soft-button-inner { transition: none; }
  .soft-button:active:not(:disabled) .soft-button-inner { transform: none; }
}
```

## 第7部：世代の位置付け（再構成）

1.0〜5.0の各要素を共通化する段階として再構成した。以降のPasidea DesignSystemでは設計基盤が変化するが、独自の柔らかな表現や操作のしやすさとのつながりを意識する。直接の改名・移行順序や実際の差分は未確認。

* 前の版: [Kinlove Soft Design 5.0](kinlove_soft_design_5_0.md)
* 後のデザイン体系: [Pasidea DesignSystem 1.0](pasidea_designsystem_1_0.md)

---

本書は歴史整理用の参考資料です。原本が見つかった場合は原本を優先してください。
