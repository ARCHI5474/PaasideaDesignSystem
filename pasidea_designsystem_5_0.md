# Pasidea DesignSystem 5.0（PDS5）内部技術仕様書

* **バージョン**: 5.0.0（4.0.0 からのメジャーアップデート）
* **適用範囲**: PasideaSpace 公式Webサイト、LifeTop、Kinlove AI、GameBox Fumi、管理・設定画面、PWA、実験的プロダクトを含む全プロダクト
* **基本コンセプト**: **「迷わないUI」**（明確さ・一貫性・快適性・表現力の4本柱）
* **設計基盤**: Google Material 3 の整理された階層構造と色設計を土台に、弾性表現 **Gummy Tactility 2.0** と実用流光アニメーション **Lumina 2.0** を統合し、使う人・設計する人・実装する人（AI含む）の全員が迷わず扱える体験を実現する。

---

## 第1部：判断基準・強制レベル・統一レベル

### 1.1 設計判断の優先順位
設計や実装の判断が衝突した場合は、必ず以下の番号が若い項目を優先します。見た目の美しさや演出を理由に、安全性・アクセシビリティ・操作性を犠牲にしてはなりません。

| 順位 | 判断軸 | 具体的な基準 |
| :---: | :--- | :--- |
| **1** | **安全性** | 誤操作・二重送信・データ消失・不適切な表示の防止 |
| **2** | **アクセシビリティ** | WCAG 2.2 AA準拠、キーボード操作、文字拡大、省モーション対応 |
| **3** | **理解しやすさ** | 具体的な日本語ラベル、明確な情報階層、自然な視線誘導 |
| **4** | **操作性** | 最小 `48×48px` の操作領域、隣り合う部品との `8px` 以上の間隔 |
| **5** | **予測可能性と一貫性** | 同義同形・同操作同反応・配置の予測しやすさ |
| **6** | **快適性と応答性** | `100ms` 以内の初期反応、`60fps` 目標、刺激を抑えた落ち着き |
| **7** | **視覚的な美しさ・表現力** | ブランド感、弾性モーション、流光演出などの心地よい装飾 |

### 1.2 規格の強制レベルとID管理
* **MUST（必須）**: 例外承認がない限り必ず守る。
* **SHOULD（推奨）**: 合理的な理由がある場合のみ変更できる。
* **MAY（任意）**: 用途に応じて自由に採用できる。
* **MUST NOT（禁止）**: いかなる場合も行ってはならない。
* **ID管理ルール**: 各規格には `PDS5-COL-001` や `PDS5-MOT-001` のように `PDS5-[カテゴリ]-[連番]` のIDを振ります。**一度発行したIDは廃止後も再利用しません**（4.0から引き継いだ規約は `PDS5-` へ番号を継承）。

### 1.3 統一レベル（どこまで揃えるか）

| 統一レベル | 定義 | 該当する領域 |
| :--- | :--- | :--- |
| **Core（固定）** | 全プロダクトで共通化する土台 | 操作の意味、標準コンポーネント構造、アクセシビリティ、フォーカス・無効状態の挙動、モーションの意味、基本寸法、Z-index階層 |
| **Adaptive（調整可）** | 規定の範囲内で画面や好みに応じて切り替えられる領域 | ライト／ダークテーマ、5種類のカラーコンビ、情報密度（Spacious / Comfortable / Compact / Focus）、モーション強度（Reduced / Standard / Expressive）、快適性（Calm / Standard） |
| **Identity（固有）** | プロダクトごとの個性を出す領域 | ロゴ、ブランドイラスト、固有の演出（ただし共通の操作体系は変えない） |

---

## 第2部：色・面階層・タイポグラフィ・寸法

### 2.1 Surface（面）の階層設計
影（`box-shadow`）に頼りすぎるのを避け、Material 3 に準拠したベース面＋5段階のコンテナ階層と明度差によって、情報の重なりと役割を示します。

| 階層名 | トークン名 | 主な用途 |
| :--- | :--- | :--- |
| **Lowest** | `--pasidea-surface-container-lowest` | 入力欄、強調したいフラット面 |
| **Base** | `--pasidea-surface` | 画面全体のベース背景 |
| **Low** | `--pasidea-surface-container-low` | 標準カード、開閉パネル（Disclosure） |
| **Mid** | `--pasidea-surface-container` | セグメント背景、チップ、スケルトン |
| **High** | `--pasidea-surface-container-high` | 固定ナビゲーション、ヘッダー、ホバー面 |
| **Highest** | `--pasidea-surface-container-highest` | ダイアログ、ボトムシート、メニュー |

### 2.2 正式カラーコンビ（厳選5種）
ライト・ダーク両テーマで WCAG 2.2 AA（通常文字コントラスト比 `4.5:1` 以上、大きな文字・非テキストUIは `3:1` 以上）を満たす5種のみを正式採用します。**1画面につき1つのカラーコンビを使うのが原則**です。

| 名前（識別子） | 性格・向いている用途 | ライト（Primary / Surface） | ダーク（Primary / Surface） |
| :--- | :--- | :--- | :--- |
| **Blue Breeze** (`blue-breeze`) 【既定】 | 誠実で迷わない基本配色 | `#2B5BB5` / `#F8F9FC` | `#A8C7FA` / `#111318` |
| **Forest Calm** (`forest-calm`) | 穏やかで自然。長時間の閲覧・記録向け | `#3B6E52` / `#F5F8F6` | `#8FD1AE` / `#101512` |
| **Sand Milk** (`sand-milk`) | カフェのように温かく落ち着いた印象 | `#8A653E` / `#FAF7F2` | `#E6C29A` / `#171411` |
| **Lavender Mist** (`lavender-mist`) | 柔らかさがあり創作・AI対話画面向け | `#6B589E` / `#F8F6FC` | `#C8B8FA` / `#14121B` |
| **Slate Modern** (`slate-modern`) | 集中を要する業務・管理ワークスペース向け | `#4A5D75` / `#F5F7FA` | `#ACC2DE` / `#111418` |

#### 色の必須規約
* **`PDS5-COL-001` [MUST]**: すべての色は `--pasidea-` で始まるトークンで指定し、16進数コードや `rgb()` の直書きを禁止する。
* **`PDS5-COL-002` [MUST]**: 色だけで状態や選択を伝えず、文字・アイコン・チェック・境界線を必ず併用する。
* **`PDS5-COL-003` [MUST]**: カラーコンビを切り替えても、Success（成功）・Warning（警告）・Error（エラー）の意味色は固定する。

### 2.3 書体（タイポグラフィ）と文字サイズスケール
* **標準UI・本文**: `Inter, "Noto Sans JP", system-ui, sans-serif`
* **コード・等幅数値**: `"JetBrains Mono", monospace`
* **ブランド見出し**: `Outfit, "Noto Sans JP", sans-serif`

| 役割 | トークン名 | サイズ | 太さ | 行送り |
| :--- | :--- | :--- | :---: | :---: |
| **Display** | `--pasidea-text-display` | `36px` (`2.25rem`) | `700` | `1.25` |
| **Headline** | `--pasidea-text-headline` | `28px` (`1.75rem`) | `700` | `1.30` |
| **Title** | `--pasidea-text-title` | `22px` (`1.375rem`) | `700` | `1.35` |
| **Heading** | `--pasidea-text-heading` | `17px` (`1.0625rem`) | `700` | `1.40` |
| **Body Large** | `--pasidea-text-body-large` | `18px` (`1.125rem`) | `400` | `1.60` |
| **Body（標準）** | `--pasidea-text-body` | `15px` (`0.9375rem`) | `400` | `1.60` |
| **Label** | `--pasidea-text-label` | `14px` (`0.875rem`) | `600` | `1.40` |
| **Caption** | `--pasidea-text-caption` | `12px` (`0.75rem`) | `500` | `1.40` |

### 2.4 角丸・余白グリッド・操作領域

| トークン名 | 値 | 適用する部品 |
| :--- | :---: | :--- |
| `--pasidea-radius-sm` | `8px` | バッジ |
| `--pasidea-radius-md` | `16px` | 入力欄、スケルトン |
| `--pasidea-radius-lg` | `24px` | 標準カード、開閉パネル、トースト |
| `--pasidea-radius-xl` | `32px` | ダイアログ、ボトムシート上部、選択済みのChoice Card |
| `--pasidea-radius-full` | `9999px` | ボタン、アイコンボタン、ナビ項目、セグメント |

* **余白グリッド**: 最小単位を `4px`、基本単位を `8px` とし、`4 / 8 / 12 / 16 / 24 / 32 / 48 / 64px` の8段階で組む。
* **`PDS5-DIM-001` [MUST] 操作領域**: すべての操作部品で最小 `48×48px`（大型部品やFABは `56px`）を確保し、隣り合う部品とは `8px` 以上の間隔を空ける。

---

## 第3部：インタラクション状態（States）

操作部品の見た目が実装者やAIごとにブレないよう、5つの状態を規格化します。

* **`PDS5-STA-001` [MUST] キーボードフォーカス**: マウス操作では表示せず、キーボード操作時（`:focus-visible`）のみ `outline: 2px solid var(--pasidea-primary); outline-offset: 2px;` を必ず表示する。ブラウザ既定のフォーカス枠を代替なしで消してはならない。
* **`PDS5-STA-002` [SHOULD] ホバーと押下**: ホバー時は Surface 階層を1段上げる（または `color-mix()` で Primary を 8% 重ねる）。押下（Active）時は後述の `.pasidea-button-face` の縮小バウンスで反応を返す。
* **`PDS5-STA-003` [MUST] 無効状態（Disabled）**: `opacity: 0.38` とし、操作できない理由が文脈から分かりにくい場合は、ツールチップ任せにせず部品の直近に1行の補足文を添える。
* **`PDS5-STA-004` [MUST] 入力エラー**: 入力欄の枠線を `--pasidea-error` に変更し、直下にエラーアイコンと「どう直せばいいか」を具体的な1行テキストで示す（例：「8文字以上で入力してください」）。

---

## 第4部：レイアウトと重なり順（Layout & Z-index）

### 4.1 ブレイクポイント（画面幅の切り替え基準）

| 区分 | 画面幅 | カラム目安 | ナビゲーション・左右余白・最大幅 |
| :--- | :--- | :--- | :--- |
| **Compact** | `599px` 以下 | 1カラム | 下部モバイルナビを表示、左右余白 `16px` |
| **Medium** | `600px` 〜 `1023px` | 2カラム | 上部またはサイドナビ、左右余白 `24px` |
| **Expanded** | `1024px` 以上 | 2〜3カラム | デスクトップナビ、標準最大幅 `1200px`（記事・単体設定画面は `720px`） |

### 4.2 重なり順トークン（`PDS5-LAY-001` [MUST]）
`z-index` の数値直書きを禁止し、以下の6層トークンのみを使用します。

| トークン名 | 値 | 担当する要素 |
| :--- | :---: | :--- |
| `--pasidea-z-base` | `0` | 通常コンテンツ、カード |
| `--pasidea-z-sticky` | `100` | スティッキーヘッダー、下部モバイルナビ |
| `--pasidea-z-popover` | `200` | ドロップダウン、メニュー、ツールチップ |
| `--pasidea-z-modal` | `300` | ダイアログ、ボトムシート、背面オーバーレイ |
| `--pasidea-z-toast` | `400` | トースト通知 |
| `--pasidea-z-skip` | `500` | スキップリンク（キーボードフォーカス時） |

---

## 第5部：日本語UIライティングとデータ表示

* **`PDS5-TXT-001` [SHOULD] 結果が分かるボタン文言**: 「OK」「送信」「はい」のような曖昧な表現を避け、「設定を保存」「下書きを削除」のように**動詞＋対象**で押した後の結果を示す。
* **`PDS5-TXT-002` [MUST] 空状態（0件画面）の型**: データが0件の画面では「項目がありません」だけで終わらせず、**現状の簡潔な説明＋次に押すべきアクションボタン1つ**を配置する。
* **`PDS5-TXT-003` [SHOULD] 等幅数値の適用**: 時刻、金額、カウント、進捗率など変化する数値には `font-variant-numeric: tabular-nums;`（`.pasidea-tabular`）を当て、桁の横揺れを防ぐ。

---

## 第6部：モーションと流光表現（Gummy Tactility 2.0 & Lumina 2.0）

### 6.1 基本原則（`PDS5-MOT-001` [MUST]）
* 描画負荷を抑え `60fps` を維持するため、アニメーションは **`transform` と `opacity` のみ**を動かす（開閉パネルのみ `grid-template-rows` を許可）。
* 通常の操作アニメーションは **`700ms` を超えてはならない**。

### 6.2 滑らかなバウンス（Gummy Tactility 2.0）
ボタンや選択部品を押すときは、操作領域（当たり判定）の外枠は縮めず、内側の視覚コンテナ（`.pasidea-button-face`）だけを `scale(0.96)` まで縮小し、ソフトバウンスで戻します。

| トークン / クラス | 時間・曲線 | 用途 |
| :--- | :--- | :--- |
| `--pasidea-ease-bounce-soft` | `220ms` / `cubic-bezier(0.34, 1.56, 0.64, 1)` | ボタン・スイッチ・カードの押し返し（`.pasidea-button-face`） |
| `--pasidea-ease-bounce-pop` | `320ms` / `cubic-bezier(0.22, 1.28, 0.36, 1)` | ダイアログ・バッジ・トーストの登場（`.pasidea-pop-in`） |
| `--pasidea-ease-slide` | `180〜260ms` / `cubic-bezier(0.2, 0, 0, 1)` | 滑らかな減速スライド、および Calm Mode 時の自動代替曲線 |

### 6.3 スライドアニメーション（Directional Slide）
視覚的な負担や画面酔いを防ぐため、移動距離は `12px〜16px` の小幅に抑えます。

| クラス名 | 動きと時間 | 用途 |
| :--- | :--- | :--- |
| `.pasidea-slide-up` | 下から `16px` 浮上＋フェード（`260ms`） | ボトムシート、トースト、カードの新規登場 |
| `.pasidea-slide-down` | 高さを `0fr → 1fr` で展開（`220ms`） | Disclosure（開閉パネル）、ドロップダウンメニュー |
| `.pasidea-slide-x` | 横方向 `16px` 移動＋フェード（`240ms`） | タブ切替、セグメント移動、ステップ前後移動 |
| **連続登場の上限** | 1件 `35ms` 遅れ、**最大5件（計175ms）まで** | 一覧リストの順次表示（6件目以降は待たせず同時表示） |

### 6.4 超実用 Lumina 2.0（機能的な流光アニメーション）
Lumina は「飾り」ではなく、**待機・思考中・完了・進行・注目という状態を伝える合図**として使います。飾りだけで画面全体を光らせ続けることは禁止です。

* **`PDS5-LUM-001` [MUST] 実用3原則**
  1. **同時稼働は1画面につき最大2箇所まで**に絞り、視線の迷いを防ぐ。
  2. **光量はテーマ色から `color-mix()` で自動算出**し、ライト／ダーク・5種カラーコンビのすべてで眩しすぎないコントラストを保つ。
  3. **状態遷移を完結させる**：処理中（`aura`）が終わったら、完了の閃光（`sweep`）を1回だけ走らせて**必ず静止状態へ戻す**。

| クラス名 | 伝える状態 | 動きの仕様と使いどころ |
| :--- | :--- | :--- |
| `.pasidea-lumina-shimmer` | **待機（読み込み）** | 淡い光の帯が左から右へ約 `2.0〜2.2秒` 周期で通過（スケルトン・データ取得待機） |
| `.pasidea-lumina-aura` | **思考・処理中** | 枠線周囲をテーマカラーの淡い光輪が呼吸するように循環（AI応答生成中カード、選択中カード） |
| `.pasidea-lumina-sweep` | **完了の合図** | 斜めの光の筋が `480〜500ms` で1回だけ表面を通過（保存成功ボタン、コピー・タスク完了） |
| `.pasidea-lumina-guide` | **進行中** | プログレスバーや実行中ボタンの塗りの中を進行方向へ光が流れる |
| `.pasidea-lumina-focus` | **静かな注目案内** | 更新された項目や初回ガイドの枠を2回だけ淡く縁取って自動停止 |

### 6.5 快適性（Calm Mode）と省モーション連動（`PDS5-MOT-002` [MUST]）
* **Calm Mode（`html[data-comfort="calm"]`）**: バウンス曲線を跳ねのない減速（`--pasidea-ease-slide`）へ自動で切り替え、Lumina の光沢とコントラストを半減させる。
* **省モーション（`html[data-motion="reduced"]` または OS の `prefers-reduced-motion: reduce`）**: 移動・バウンス・スライド・流光のすべてのアニメーションを停止する。

---

## 第7部：標準コンポーネント構造（`PDS5-CMP`）

### 7.1 禁止事項とページ基本骨格
* **`PDS5-CMP-001` [MUST NOT]**: 装飾のないネイティブUI、およびブラウザ標準の `alert()`・`confirm()`・`prompt()` は使用禁止。必ず PDS5 のダイアログまたはトーストを使う。
* **標準ページ骨格**:
  1. スキップリンク（キーボードでメイン本文へ直接移動）
  2. スティッキー配置のヘッダーとデスクトップ用ナビゲーション
  3. メインコンテンツ領域
  4. 下部モバイルナビゲーション（画面幅 `600px` 未満で表示）
  5. トースト通知領域（`aria-live` 対応）

### 7.2 標準部品リストと主要ルール

| コンポーネント | 構造・運用上の主なルール |
| :--- | :--- |
| **ボタン** | 1つの操作グループに主ボタン（`.pasidea-button-primary`）は原則1つ。操作領域と視覚変形を分けるため、全ボタンに `.pasidea-button-face` を内包させる |
| **カード / バッジ** | カードは Surface `Low`・角丸 `24px`。バッジは角丸 `8px` |
| **プログレスバー** | 進行中は `.pasidea-lumina-guide` を併用し、等幅数値で進捗を併記 |
| **入力欄** | Surface `Lowest`・角丸 `16px`。ラベルを常時表示し、エラー時は直下に修正ガイド |
| **セグメント** | 2個〜4個の排他切替に使用。背景は Surface `Mid`、角丸 `9999px` |
| **Choice Card** | 説明文付きの選択肢カード。選択済み時は角丸 `32px`＋枠線やチェックを併用 |
| **設定行＋スイッチ** | 左に項目名と補足、右にスイッチを配置し行全体で分かりやすく操作可能にする |
| **Disclosure（開閉パネル）** | 初期状態は閉じておき、`.pasidea-slide-down` で滑らかに開閉する |
| **AI生成中カード＆スケルトン** | 生成中は `.pasidea-lumina-aura`、読み込み中は `.pasidea-lumina-shimmer` を適用 |
| **標準ダイアログ** | Surface `Highest`・角丸 `32px`・出現時 `.pasidea-pop-in`・`Esc` キーで閉じられる |

---

## 第8部：実装基盤と運用ガイドライン（`PDS5-OPS`）

### 8.1 ベースCSS（`pasidea-5.0.css`）の要件と5.0コアCSS
ベースCSS `pasidea-5.0.css` は**未定義トークンを含まない完結版**として管理し、全コンポーネント、5種カラーコンビ、ライト／ダークテーマ、状態、ブレイクポイント、Z-index、Gummy Tactility 2.0、Lumina 2.0、Calm Mode、省モーションをひと通り網羅します。

以下は 4.0 のベースCSSへ追加・更新する 5.0 コアCSSの完成形です。

```css
:root {
  /* 5.0 イージング */
  --pasidea-ease-bounce-soft: cubic-bezier(0.34, 1.56, 0.64, 1);
  --pasidea-ease-bounce-pop: cubic-bezier(0.22, 1.28, 0.36, 1);
  --pasidea-ease-slide: cubic-bezier(0.2, 0, 0, 1);

  /* 5.0 Z-index 階層 */
  --pasidea-z-base: 0;
  --pasidea-z-sticky: 100;
  --pasidea-z-popover: 200;
  --pasidea-z-modal: 300;
  --pasidea-z-toast: 400;
  --pasidea-z-skip: 500;

  /* Lumina 2.0 光量（テーマ色から自動計算） */
  --pasidea-lumina-glow: color-mix(in srgb, var(--pasidea-primary) 28%, transparent);
  --pasidea-lumina-beam: color-mix(in srgb, #ffffff 38%, transparent);
}

/* Calm Mode：跳ねと光量を自動で抑制 */
html[data-comfort="calm"] {
  --pasidea-ease-bounce-soft: cubic-bezier(0.2, 0, 0, 1);
  --pasidea-ease-bounce-pop: cubic-bezier(0.2, 0, 0, 1);
  --pasidea-lumina-glow: color-mix(in srgb, var(--pasidea-primary) 14%, transparent);
  --pasidea-lumina-beam: color-mix(in srgb, #ffffff 18%, transparent);
}

/* 状態：フォーカス・無効・等幅数値 */
:where(button, a, input, select, textarea, [tabindex]):focus-visible {
  outline: 2px solid var(--pasidea-primary);
  outline-offset: 2px;
}
:where(button, input, select, textarea):disabled,
[aria-disabled="true"] {
  opacity: 0.38;
  cursor: not-allowed;
}
.pasidea-tabular {
  font-variant-numeric: tabular-nums;
}

/* Gummy Tactility 2.0：滑らかバウンス */
.pasidea-button-face {
  transition: transform 220ms var(--pasidea-ease-bounce-soft), background-color 160ms ease;
}
.pasidea-button:active:not(:disabled) .pasidea-button-face {
  transform: scale(0.96);
}
.pasidea-pop-in {
  animation: pasideaPopIn 320ms var(--pasidea-ease-bounce-pop) both;
}
@keyframes pasideaPopIn {
  from { opacity: 0; transform: scale(0.94); }
  to   { opacity: 1; transform: scale(1); }
}

/* Directional Slide：小幅スライド・開閉 */
.pasidea-slide-up {
  animation: pasideaSlideUp 260ms var(--pasidea-ease-slide) both;
}
@keyframes pasideaSlideUp {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}
.pasidea-slide-x {
  animation: pasideaSlideX 240ms var(--pasidea-ease-slide) both;
}
@keyframes pasideaSlideX {
  from { opacity: 0; transform: translateX(16px); }
  to   { opacity: 1; transform: translateX(0); }
}
.pasidea-slide-down {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  transition: grid-template-rows 220ms var(--pasidea-ease-slide), opacity 200ms ease;
}
.pasidea-slide-down.is-open {
  grid-template-rows: 1fr;
  opacity: 1;
}
.pasidea-slide-down > .pasidea-slide-down-inner {
  overflow: hidden;
}

/* Lumina 2.0：完了の1回通過・注目パルス */
.pasidea-lumina-sweep {
  position: relative;
  overflow: hidden;
}
.pasidea-lumina-sweep::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(110deg, transparent 30%, var(--pasidea-lumina-beam) 50%, transparent 70%);
  transform: translateX(-120%);
  animation: pasideaSweep 480ms var(--pasidea-ease-slide) 1 forwards;
  pointer-events: none;
}
@keyframes pasideaSweep {
  to { transform: translateX(120%); }
}
.pasidea-lumina-focus {
  animation: pasideaFocusPulse 900ms ease-in-out 2;
}
@keyframes pasideaFocusPulse {
  0%, 100% { box-shadow: 0 0 0 0 transparent; }
  50%      { box-shadow: 0 0 0 4px var(--pasidea-lumina-glow); }
}

/* 省モーション完全対応 */
html[data-motion="reduced"] *,
html[data-motion="reduced"] *::before,
html[data-motion="reduced"] *::after {
  animation-duration: 0.01ms !important;
  animation-iteration-count: 1 !important;
  transition-duration: 0.01ms !important;
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 8.2 例外承認とバージョン管理（`PDS5-OPS`）
* **`PDS5-OPS-001` [MUST] 例外の記録**: MUST 規約から外れる実装を行う場合は、CSSや設計メモの直上に「対象ID・外す理由・影響範囲」の3点をコメントで残す。
* **`PDS5-OPS-002` [SHOULD] セマンティックバージョニング**:
  * **メジャー（5.x → 6.0）**: Core 規約や既存クラス名に破壊的変更が入るとき
  * **マイナー（5.0 → 5.1）**: 新コンポーネントや新トークンの後方互換追加
  * **パッチ（5.0.0 → 5.0.1）**: バグ修正・コントラスト微調整・誤字修正

### 8.3 AIコーディング用 短縮ルール集（`PDS5_RULES.md`）
AIを使って画面を実装する際は、以下のブロックをそのままシステム指示やリポジトリ内のルールファイルとして渡します。

```markdown
# Pasidea DesignSystem 5.0 (PDS5) AI実装ルール

1. 優先順位：安全性 ＞ アクセシビリティ(WCAG 2.2 AA) ＞ 理解しやすさ ＞ 操作性 ＞ 一貫性 ＞ 快適性 ＞ 視覚表現
2. トークン徹底：色・余白・角丸・Z-indexの直書き禁止。必ず `--pasidea-*` を使う。1画面1カラーコンビ（既定: `blue-breeze`）。
3. 色と状態：色だけで状態を伝えず文字・アイコン・枠線を併用。`:focus-visible` を消さない。無効時は `opacity: 0.38` とし理由を明記。
4. 寸法と部品：操作領域は最小 `48×48px`・間隔 `8px` 以上。`alert()` / `confirm()` / `prompt()` 禁止。主ボタンは1グループ原則1つ、全ボタンは `.pasidea-button-face` を内包。
5. 配置と階層：影に頼らずSurface階層（lowest/base/low/mid/high/highest）で重なりを表現。Z-indexは `base(0)〜skip(500)` のトークンのみ使用。600px未満は下部モバイルナビ。
6. 日本語と空状態：ボタンは「動詞＋対象」。データ0件の空状態は「現状説明＋次アクションボタン1つ」。変化する数値は `.pasidea-tabular`。
7. モーションとLumina：`transform` と `opacity` のみ使用（開閉のみ `grid-template-rows`）、通常 `700ms` 以内。Luminaの飾り常駐禁止・同時稼働2箇所まで（待機=`shimmer`、思考中=`aura`→完了時 `sweep` 1回で停止、進行=`guide`、注目=`focus` 2回で停止）。`data-comfort="calm"` と `prefers-reduced-motion` に連動。
8. 設計尊重：既存コンポーネントで組める場合に独自クラスや頼まれていない機能を勝手に追加しない。
```