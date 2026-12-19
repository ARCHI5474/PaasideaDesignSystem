# Pasidea DesignSystem 4.0（PDS4）技術仕様書

* **バージョン**: 4.0.0
* **適用範囲**: PasideaSpace の Web サイト・Web アプリケーション、管理・設定画面
* **基本コンセプト**: 明確で一貫性があり、快適に操作できる UI
* **設計基盤**: Material 3 を参考にした色・面の階層と、弾性・流光による操作フィードバック
* **資料区分**: アーカイブ・再構成版

> 旧版の原本は紛失しています。本書は [5.0 の仕様書](pasidea_designsystem_5_0.md)から逆算した再構成版です。5.0 には「4.0.0 からのメジャーアップデート」「4.0から引き継いだ規約」「4.0 のベースCSS」への言及があります。一方、旧版の具体的なID、トークン、カラー値、寸法、モーションの数値や導入時期は確認できません。本書の規約と参考実装は、5.0 との連続性を意識して復元した案です。

---

## 第1部：判断基準と共通化

### 1.1 設計判断の優先順位

| 順位 | 判断基準 | 内容 |
| :---: | :--- | :--- |
| 1 | 安全性 | 誤操作、入力消失、二重実行を防止する |
| 2 | アクセシビリティ | 入力手段や利用環境を問わず操作できる |
| 3 | 理解しやすさ | ラベルと情報階層を明確にする |
| 4 | 操作性 | 十分な操作領域と間隔を確保する |
| 5 | 一貫性 | 同じ操作に同じ反応を返す |
| 6 | 快適性 | 過剰な刺激や待ち時間を抑える |
| 7 | 表現力 | ブランドの個性を伝える |

### 1.2 規格の強制レベルとID

* **MUST**: 必須
* **SHOULD**: 推奨
* **MAY**: 任意
* **MUST NOT**: 禁止

規約IDは `PDS4-[カテゴリ]-[連番]` と表記します。本書でのID割り当ては5.0に合わせた再構成案であり、実際に継承されたIDの一覧ではありません。

### 1.3 統一の範囲

| 領域 | 方針 |
| :--- | :--- |
| 共通 | 操作の意味、コンポーネントの構造、アクセシビリティ |
| 調整可能 | テーマ、配色、レイアウト、モーションの強度 |
| 固有 | ロゴ、イラスト、各サービス独自の表現 |

---

## 第2部：色・面・タイポグラフィ

### 2.1 色の管理

* **PDS4-COL-001 [MUST]**: 共通色は `--pasidea-` で始まる CSS 変数で定義する。
* **PDS4-COL-002 [MUST]**: 状態を色だけで伝えない。
* **PDS4-COL-003 [SHOULD]**: テーマが変わっても成功・警告・エラーの意味を維持する。

### 2.2 面の階層

| 階層 | トークン | 用途 |
| :--- | :--- | :--- |
| Lowest | `--pasidea-surface-container-lowest` | 入力欄、フラット面 |
| Base | `--pasidea-surface` | ページ背景 |
| Low | `--pasidea-surface-container-low` | カード、パネル |
| Mid | `--pasidea-surface-container` | セグメント、スケルトン |
| High | `--pasidea-surface-container-high` | ヘッダー、固定ナビ |
| Highest | `--pasidea-surface-container-highest` | ダイアログ、メニュー |

これらのトークンは5.0の定義を参考に復元しました。4.0で全階層が導入済みだったかは不明です。

### 2.3 テーマ（再構成例）

| 系統 | Light Primary / Surface | Dark Primary / Surface |
| :--- | :--- | :--- |
| Blue | `#2B5BB5` / `#F8F9FC` | `#A8C7FA` / `#111318` |
| Green | `#3B6E52` / `#F5F8F6` | `#8FD1AE` / `#101512` |
| Warm | `#8A653E` / `#FAF7F2` | `#E6C29A` / `#171411` |

配色値は5.0から転用した参考値です。5.0が定める正式5種のカラーコンビと、4.0当時の採用数・名称は区別します。

### 2.4 フォントと寸法

* UI・本文: `Inter, "Noto Sans JP", system-ui, sans-serif`
* コード・等幅値: `"JetBrains Mono", monospace`
* ブランド見出し: `Outfit, "Noto Sans JP", sans-serif`

| 役割 | サイズ（参考） | 太さ |
| :--- | :--- | :--- |
| Display | 36px | 700 |
| Headline | 28px | 700 |
| Title | 22px | 700 |
| Heading | 17px | 700 |
| Body | 15px | 400 |
| Label | 14px | 600 |
| Caption | 12px | 500 |

| 形状トークン | 値（参考） |
| :--- | :--- |
| `--pasidea-radius-sm` | 8px |
| `--pasidea-radius-md` | 16px |
| `--pasidea-radius-lg` | 24px |
| `--pasidea-radius-xl` | 28px |
| `--pasidea-radius-full` | 9999px |

* 余白: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64px。
* **PDS4-DIM-001 [MUST]**: 操作領域は48×48pxを基本とし、隣接部品との間隔を8px以上確保する。

---

## 第3部：インタラクション状態

| 状態 | 規約（参考） |
| :--- | :--- |
| Default | 標準トークンによる表示 |
| Hover | 明度や重ね色で操作可能性を示す |
| Active | 縮小・色変化で操作を受理したことを伝える |
| Focus | `:focus-visible` による明確な枠線 |
| Disabled | 操作不可を明示し、実行しない |
| Error | エラー色の枠線と修正案内 |

* **PDS4-STA-001 [MUST]**: キーボードによるフォーカスを代替なしで消さない。
* **PDS4-STA-002 [SHOULD]**: ホバーと押下にそれぞれ適切な視覚的反応を返す。
* **PDS4-STA-003 [MUST]**: 無効状態では発火させず、必要に応じて理由を説明する。
* **PDS4-STA-004 [MUST]**: 入力エラーには具体的なメッセージを添える。

---

## 第4部：レイアウトと日本語UI

| 区分 | 画面幅 | レイアウト |
| :--- | :--- | :--- |
| Compact | 599px以下 | 1カラム、モバイルナビ、余白16px |
| Medium | 600〜1023px | 1〜2カラム、余白24px |
| Expanded | 1024px以上 | 2〜3カラム、最大幅1200pxを基本 |

オーバーレイは通常コンテンツ、固定ナビ、メニュー、ダイアログ、通知の順に管理します。任意の大きな z-index を追加して競合を解決する設計は避けます。

* **PDS4-TXT-001 [SHOULD]**: 操作結果を具体的に説明するボタン文言を使う。
* **PDS4-TXT-002 [SHOULD]**: 空状態には現状の説明と必要な次の行動を示す。
* 時刻や金額などの変化する数値には等幅数字を推奨する。

---

## 第5部：モーション — Gummy Tactility / Lumina

以下では5.0の名称「Gummy Tactility 2.0」「Lumina 2.0」を踏まえ、その前段階にあたる表現を参考設計として再構成します。4.0での正式名称・仕様は確認できていません。

### 5.1 Gummy Tactility（弾性表現）

ボタンや選択部品に、押したときの軽い縮小と自然な復帰を加えます。

| 表現 | 動作（参考） |
| :--- | :--- |
| Press | `scale(0.97)` に縮小 |
| Release | 220ms程度で弾性的に復帰 |
| Pop | フェードと軽い拡大で登場 |
| Slide | 12〜16px程度の移動を伴う遷移 |

押下時も操作領域を維持するため、可能な限り外側の操作部品と内側の視覚コンテナを分離します。

### 5.2 Lumina（流光表現）

| 表現 | 状態 | 使い方 |
| :--- | :--- | :--- |
| Shimmer | 読み込み中 | スケルトンに淡い光を通過させる |
| Aura | 処理中 | 対象部品の周りを柔らかく強調する |
| Sweep | 完了 | 光が一度通過して静止する |

流光は機能の状態を伝える補助表現とし、文字による状態説明を置き換えません。不要になったアニメーションは停止します。

* **PDS4-MOT-001 [MUST]**: モーションによって操作の遅延や視認性の低下を生じさせない。
* **PDS4-MOT-002 [MUST]**: 省モーション設定を尊重し、動きを止めても機能を維持する。

---

## 第6部：標準コンポーネント

| コンポーネント | 基本規約 |
| :--- | :--- |
| ボタン | 主操作と補助操作を区別する |
| カード | Surface Low、角丸24pxを基本とする |
| 入力欄 | ラベルを常時表示し、エラーを直下に示す |
| セグメント | 少数の排他的な選択肢に使用する |
| Choice Card | 選択済みの枠線やチェックを表示する |
| 設定行＋スイッチ | 項目名、補足、スイッチを一つの行に整理する |
| Disclosure | 詳細を必要に応じて展開する |
| スケルトン | 読み込み中の構造を示す |
| ダイアログ | 重要な確認、入力、選択に使用する |
| トースト | 一時的な結果通知を表示する |
| プログレスバー | 進捗率や処理中であることを示す |

**PDS4-CMP-001 [SHOULD]**: ブラウザ標準の確認ダイアログよりも、共通デザインのアクセシブルなダイアログおよび通知を優先する。

---

## 第7部：ベースCSS（参考抜粋）

5.0に旧4.0ベースCSSへの言及があることから、ここでは復元用の CSS 例を示します。実際の旧CSSファイルではなく、全コンポーネントを収録する完全版でもありません。

```css
:root {
  --pasidea-primary: #2b5bb5;
  --pasidea-on-primary: #ffffff;
  --pasidea-surface: #f8f9fc;
  --pasidea-surface-container-lowest: #ffffff;
  --pasidea-surface-container-low: #f0f3f9;
  --pasidea-surface-container: #eaeef6;
  --pasidea-surface-container-high: #e2e7f0;
  --pasidea-surface-container-highest: #dce1eb;
  --pasidea-on-surface: #191c23;
  --pasidea-error: #b3261e;
  --pasidea-radius-md: 16px;
  --pasidea-radius-lg: 24px;
  --pasidea-radius-full: 9999px;
  --pasidea-ease-bounce: cubic-bezier(0.34, 1.3, 0.64, 1);
  --pasidea-ease-standard: cubic-bezier(0.2, 0, 0, 1);
  --pasidea-lumina-beam: rgb(255 255 255 / 30%);
}

html[data-theme="dark"] {
  --pasidea-primary: #a8c7fa;
  --pasidea-on-primary: #10284f;
  --pasidea-surface: #111318;
  --pasidea-surface-container-lowest: #0d0f13;
  --pasidea-surface-container-low: #191c22;
  --pasidea-surface-container: #20242b;
  --pasidea-surface-container-high: #292d34;
  --pasidea-surface-container-highest: #343941;
  --pasidea-on-surface: #e5e8ef;
  --pasidea-error: #ffb4ab;
}

.pasidea-button {
  min-width: 48px;
  min-height: 48px;
  padding: 0;
  border: 0;
  border-radius: var(--pasidea-radius-full);
  background: transparent;
  font: inherit;
}

.pasidea-button-face {
  display: grid;
  min-height: 48px;
  padding: 0 24px;
  place-items: center;
  border-radius: inherit;
  background: var(--pasidea-primary);
  color: var(--pasidea-on-primary);
  transition: transform 220ms var(--pasidea-ease-bounce);
}

.pasidea-button:active:not(:disabled) .pasidea-button-face {
  transform: scale(0.97);
}

:where(button, a, input, select, textarea):focus-visible {
  outline: 2px solid var(--pasidea-primary);
  outline-offset: 2px;
}

.pasidea-button:disabled {
  opacity: 0.38;
  cursor: not-allowed;
}

.pasidea-lumina-sweep {
  position: relative;
  overflow: hidden;
}

.pasidea-lumina-sweep::after {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: linear-gradient(110deg, transparent 30%,
    var(--pasidea-lumina-beam) 50%, transparent 70%);
  transform: translateX(-120%);
  animation: pasideaSweep 500ms var(--pasidea-ease-standard) 1 both;
}

@keyframes pasideaSweep {
  to { transform: translateX(120%); }
}

@media (prefers-reduced-motion: reduce) {
  .pasidea-button-face { transition: none; }
  .pasidea-button:active:not(:disabled) .pasidea-button-face {
    transform: none;
  }
  .pasidea-lumina-sweep::after { display: none; }
}
```

---

## 第8部：運用と 5.0 への移行

### 8.1 運用ルール

* **PDS4-OPS-001 [SHOULD]**: デザイン規格から外れる場合には理由を記録する。
* **PDS4-OPS-002 [SHOULD]**: 共通トークン・部品の仕様変更はバージョン単位で管理する。
* AIによる実装でも既存のコンポーネントと規格を優先する。

### 8.2 5.0 との関係

後続の [Pasidea DesignSystem 5.0](pasidea_designsystem_5_0.md) では、少なくとも以下が明文化されています。**これらがすべて5.0で初めて追加されたという意味ではありません。**

* 設計判断の優先順位と Core / Adaptive / Identity の3段階
* 正式5種のカラーコンビと6段階のSurface
* 規格IDの管理、操作領域、状態、Z-indexの統一
* Gummy Tactility 2.0 と機能的流光 Lumina 2.0
* Calm Mode と省モーション連動
* AI実装用ルール集とベースCSSの要件

実際の差分、追加・廃止の履歴は原本が見つかるまで未確定とします。現行の実装には5.0の正式仕様を優先してください。
