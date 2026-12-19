# Kinlove Soft Design 5.0

* **バージョン**: 5.0.0
* **基本コンセプト（再構成）**: 見た目だけでなく、操作も柔らかく。
* **適用範囲**: Kinlove 系のWebサイト・Webサービス（想定）
* **資料区分**: 旧世代アーカイブ・再構成版

> 本書は Pasidea DesignSystem 以前、Google Design を参考にする前の Kinlove Soft Design を記録するための再構成資料です。旧版の原本、公開日、当時の具体的な実装は確認できていません。以下の設計思想、仕様、コード、世代ごとの変更内容は、独自デザイン体系として再構成した参考案であり、当時の確定仕様ではありません。

---

## 第1部：設計の概要 — 柔らかな操作フィードバック

4.0までの角丸と質感を維持しつつ、操作状態を動きによって自然に伝える設計です。押下・切り替え・表示・通知にそれぞれ短く穏やかな動きを付け、操作の結果が分かるようにします。

### 1.1 基本方針

* 操作への反応は入力直後から始める。
* 押下による変形は視覚部分にとどめ、操作できる範囲を維持する。
* 動きのある部品でも文字は読めるようにする。
* 省モーション設定では縮小や移動を無効にする。

## 第2部：色と形状

### 2.1 カラー（参考値）

| 役割 | 値 | 用途 |
| :--- | :--- | :--- |
| 主操作 | `#306DB3` | ボタン |
| 背景 | `#EFF5FA` | 全体 |
| カード | `#FFFFFF` | 情報面 |
| 選択 | `#DDECFB` | 選択部品 |
| 文字 | `#233548` | 本文 |
| 補助文字 | `#506376` | 補足 |

### 2.2 タイポグラフィ・寸法

日本語を読みやすく表示できるシステム標準のサンセリフ体を基本とします。

| 項目 | 参考仕様 |
| :--- | :--- |
| ボタン高さ | 44–48px |
| カード角丸 | 20px |
| ボタン角丸 | 18px |
| 操作間隔 | 8px以上 |
| 押下縮小 | 0.97倍 |
| 表示移動距離 | 8–12px |

## 第3部：レイアウト

* 変形する部品には周囲と十分な間隔を取る。
* 操作のたびに他の要素の位置が変わるレイアウトを避ける。
* アニメーションが終わるまで次の操作を強制的に待たせない。

## 第4部：コンポーネント

| 部品 | ガイド |
| :--- | :--- |
| Soft Button | 押下でわずかに縮み、離すと滑らかに戻る。 |
| Soft Switch | つまみが短い距離を移動し、状態を示す。 |
| Soft Tabs | 選択項目を色と表示で区別する。 |
| Soft Dialog | 小幅のフェード・移動で現れる。 |
| Loading | 静的な説明または淡い読み込み表現を表示する。 |
| Toast | 保存などの結果を短く通知する。 |

## 第5部：操作と動き

押下復帰220ms、登場240ms、切替200msを参考値とする。柔らかな減速やわずかな弾性を使うが、強い反復バウンドは避ける。

* 選択状態やエラーは色だけで判断させない。
* キーボード操作時のフォーカス表示を残す。
* 無効部品は実行できない状態にする。

## 第6部：CSS実装例

以下は本書の参考仕様を表現するための抜粋です。旧版の実際のCSSではありません。

```css
:root {
  --soft-ease: cubic-bezier(.22, .85, .3, 1);
  --soft-ease-return: cubic-bezier(.3, 1.2, .6, 1);
}
.soft-button {
  min-width: 44px;
  min-height: 44px;
  padding: 0;
  border: 0;
  background: transparent;
  font: inherit;
}
.soft-button-inner {
  display: grid;
  min-height: 44px;
  padding: 0 18px;
  place-items: center;
  border-radius: 18px;
  background: #306db3;
  color: white;
  transition: transform 220ms var(--soft-ease-return);
}
.soft-button:active:not(:disabled) .soft-button-inner {
  transform: scale(.97);
}
.soft-enter {
  animation: soft-enter 240ms var(--soft-ease) both;
}
@keyframes soft-enter {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}
@media (prefers-reduced-motion: reduce) {
  .soft-button-inner { transition: none; }
  .soft-button:active:not(:disabled) .soft-button-inner { transform: none; }
  .soft-enter { animation: none; }
}
```

## 第7部：世代の位置付け（再構成）

4.0の半透明パネルや質感に操作フィードバックを組み合わせる。6.0ではそれらを共通仕様として統合する。

* 前の版: [Kinlove Soft Design 4.0](kinlove_soft_design_4_0.md)
* 次の版: [Kinlove Soft Design 6.0](kinlove_soft_design_6_0.md)

---

本書は歴史整理用の参考資料です。原本が見つかった場合は原本を優先してください。
