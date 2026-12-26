# BioLabeler

[English](README.md) · [Windows版 公式サイト](https://biolabeler.com/) · [コミュニティ](https://www.reddit.com/r/BioLabeler/)

昆虫採集の記録から印刷用の標本ラベルを作れるように、BioLabelerを開発しています。長い採集地名を小さなラベルに収めたいときも、何年か後に記録を読み返せるよう、元の表記を残すことを大切にしています。

**ブラウザで試せる2つの例**は、どちらもサンプルデータで動きます。現在地の共有は不要です。

- [採集地ラベルを作る](https://mush-dot-com.github.io/specimen-field-label-kit/) — 富士山のサンプルを読み込み、書式ごとの地名の収まり方を比べてみてください。デモの境界は架空です。
- [GPSの測位を比べる](https://mush-dot-com.github.io/field-gps-quality/demo/) — **Moving** を選ぶと、3回とも精度が8 mと表示されても、測位点が離れすぎて採用できない例を確認できます。

## 17のオープンソースプロジェクト

各ライブラリとデータセットはWindows版から独立して使えます。用途に合うリポジトリを開くと、導入方法と使用例を確認できます。既知の制約は各リポジトリの **Issues** をご覧ください。

### 野外記録とラベル

| リポジトリ | 用途 |
|---|---|
| [field-gps-quality](https://github.com/mush-dot-com/field-gps-quality) | GPS測位の時刻、報告精度、位置のばらつきから記録候補を選びます。 |
| [specimen-field-label-kit](https://github.com/mush-dot-com/specimen-field-label-kit) | 確認した採集地を、公開する地名の細かさを選んで短いラベルに整えます。 |
| [specimen-image-scale](https://github.com/mush-dot-com/specimen-image-scale) | 標本と同じ平面に写った基準尺を使い、ピクセルとミリメートルを換算します。 |
| [specimen-label-layout](https://github.com/mush-dot-com/specimen-label-layout) | ラベルを用紙に配置し、印刷前に重なりやはみ出しを検査します。 |

### 地名と過去の採集記録

| リポジトリ | 用途 |
|---|---|
| [specimen-locality-expander](https://github.com/mush-dot-com/specimen-locality-expander) | 「CA」などの略記について、原文を残したまま地名の候補を比較します。 |
| [specimen-locality-kit](https://github.com/mush-dot-com/specimen-locality-kit) | 採集当時の地名を調べ、現在の地名候補とその根拠を確認します。 |
| [specimen-locale-rules-data](https://github.com/mush-dot-com/specimen-locale-rules-data) | 国や地域によって地名の略記をどう読み分けるか、規則を調べます。 |
| [specimen-natural-places-data](https://github.com/mush-dot-com/specimen-natural-places-data) | 座標を含まないGeoNames由来のデータから山や川などの地名を調べます。 |
| [specimen-world-history-data](https://github.com/mush-dot-com/specimen-world-history-data) | 年代、別名、出典をたどって旧地名を調べます。 |

### 転記とデータ点検

| リポジトリ | 用途 |
|---|---|
| [specimen-ocr](https://github.com/mush-dot-com/specimen-ocr) | 別々のOCRで読み取った文字列を照合し、不一致を示します。画像認識は別途必要です。 |
| [specimen-coordinate-parser](https://github.com/mush-dot-com/specimen-coordinate-parser) | ラベルの原文から緯度・経度の候補を抽出します。 |
| [specimen-scientific-name-parser](https://github.com/mush-dot-com/specimen-scientific-name-parser) | 学名や命名者の候補を抽出し、人による確認を支援します。 |
| [specimen-dwc-validator](https://github.com/mush-dot-com/specimen-dwc-validator) | Darwin Coreの一部の列で、欠損、日付、座標を点検します。 |

### 収蔵管理

| リポジトリ | 用途 |
|---|---|
| [specimen-drawer-mapper](https://github.com/mush-dot-com/specimen-drawer-mapper) | 標本箱のマス目と台帳を照合し、未配置や同じマスへの重複配置を検出します。 |
| [specimen-loan-reconciler](https://github.com/mush-dot-com/specimen-loan-reconciler) | 返却予定と読み取った標本IDを照合し、未返却や予定外の標本を確認します。 |
| [specimen-duplicate-detector](https://github.com/mush-dot-com/specimen-duplicate-detector) | 台帳の番号や外部IDから、統合前に重複候補を探します。 |
| [specimen-identification-diff](https://github.com/mush-dot-com/specimen-identification-diff) | 新旧の同定記録を比較し、学名、命名者、同定者、同定日の変更を示します。 |

### 読み方に迷うラベルがあったら

「CA」だけのときと「US: CA」のときで、どんな地名を候補にしますか？ 架空の表記例と期待する読み方をコミュニティで教えてください。正確な採集地点や個人情報は伏せてください。
