# Pasidea DesignSystem 3.0（PDS3）技術仕様書

* **バージョン**: 3.0.0
* **適用範囲**: PasideaSpace の Web サイト・Web アプリケーション
* **基本コンセプト**: 分かりやすさと心地よさを両立する UI
* **資料区分**: アーカイブ・再構成版

> 旧版の原本は未確認です。[5.0 の仕様書](pasidea_designsystem_5_0.md)にある Material 3、Gummy Tactility 2.0、Lumina 2.0 などの設計思想から遡って作成した参考仕様です。どの技術が最初に 3.0 で導入されたかは不明です。

---

## 第1部：設計思想

### 1.1 優先事項

* **理解しやすさ**: 見出し、ラベル、配置によって行動の意味を伝える。
* **一貫性**: 共通部品と共通トークンを使用する。
* **快適性**: 読みやすい配色、余白、控えめな動きを採用する。
* **表現力**: サービスの個性を伝える。ただし操作性を損なわない。

### 1.2 共通設計と固有表現

操作の意味、基本的な寸法、入力状態は共通化します。ロゴ、イラスト、アクセントカラーなどはサービスの目的に応じて調整します。

---

## 第2部：色と面の階層

### 2.1 面の役割

Material 3 の考え方を参考に、背景とその上のコンテナを明度差によって区別します。

| 面 | トークン | 用途 |
| :--- | :--- | :--- |
| Base | `--pasidea-surface` | ページ背景 |
| Container Low | `--pasidea-surface-container-low` | カード、コンテンツ群 |
| Container | `--pasidea-surface-container` | 選択部品、補助面 |
| Container High | `--pasidea-surface-container-high` | ナビゲーション、ダイアログ |

影だけに頼らず、余白、境界線、面の明度差も使います。

### 2.2 テーマカラー（参考例）

| 配色 | Primary（ライト） | Surface（ライト） | Primary（ダーク） | Surface（ダーク） |
| :--- | :--- | :--- | :--- | :--- |
| Blue | `#2B5BB5` | `#F8F9FC` | `#A8C7FA` | `#111318` |
| Green | `#3B6E52` | `#F5F8F6` | `#8FD1AE` | `#101512` |

5.0 に記載される Blue Breeze と Forest Calm の色を復元案に転用しています。3.0 当時の名称・採用数は未確認です。

### 2.3 タイポグラフィと形状

標準 UI は日本語サンセリフとシステムフォントを中心に構成します。

| 役割 | 参考サイズ |
| :--- | :--- |
| Display | 32px |
| Headline | 28px |
| Title | 22px |
| Body | 15–16px |
| Label | 14px |
| Caption | 12px |

余白は4pxを最小単位とし、基本は8pxの倍数を使用します。角丸は入力欄16px、カード20px、ボタンはピル型を参考とします。操作領域は48×48pxを目安とします。

---

## 第3部：画面構成とコンポーネント

* ヘッダー・ナビゲーション・メインコンテンツの位置づけを統一する。
* スマートフォンでは主要操作が画面外に隠れないようにする。
* カードは関連した情報をまとめる目的で使い、画面全体をカードに分割する必要はない。
* 同一画面内の排他的な切替にはセグメントまたはタブを使う。

| 部品 | 基本仕様 |
| :--- | :--- |
| Button | 主・副・文字の使い分け、押下状態の明示 |
| Choice Card | 選択状態を枠線とチェックで明示 |
| Disclosure | 必要に応じて追加情報を展開 |
| Dialog | 確認・決定を行う独立した面 |
| Skeleton | 読み込み内容の構造を予告 |
| Toast | 処理の結果を短く伝える |
| Progress | 処理中であることを明示 |

---

## 第4部：モーション設計

### 4.1 操作へのフィードバック

押下時の軽い縮小と復帰によって、利用者が操作の受理を認識できるようにします。出現アニメーションは小幅の移動とフェードを中心にします。

```css
:root {
  --pasidea-ease-standard: cubic-bezier(0.2, 0, 0, 1);
  --pasidea-ease-elastic: cubic-bezier(0.34, 1.3, 0.64, 1);
}
.pasidea-button {
  transition: transform 220ms var(--pasidea-ease-elastic);
}
.pasidea-button:active:not(:disabled) {
  transform: scale(0.97);
}
.pasidea-appear {
  animation: pasideaAppear 240ms var(--pasidea-ease-standard) both;
}
@keyframes pasideaAppear {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}
@media (prefers-reduced-motion: reduce) {
  .pasidea-button { transition: none; }
  .pasidea-button:active:not(:disabled) { transform: none; }
  .pasidea-appear { animation: none; }
}
```

### 4.2 光の表現

読み込みのシマーなど、画面が処理中であることを伝えるために淡い光を使用する考え方を設けます。装飾目的で操作を妨げないようにします。

---

## 第5部：アクセシビリティと文言

* キーボードフォーカスを明示する。
* 通常文字は4.5:1以上のコントラストを目標とする。
* エラー・選択状態を色のみで示さない。
* ボタンは「設定を保存」など動作結果が分かる文言を使う。
* 省モーション設定時は動きを抑える。

---

## 第6部：運用

[2.0](pasidea_designsystem_2_0.md) の共通トークンと部品を引き継ぎ、[4.0](pasidea_designsystem_4_0.md) では判断基準、規約ID、弾性表現・流光表現をさらに体系化する構成です。これは再構成上の世代区分です。
