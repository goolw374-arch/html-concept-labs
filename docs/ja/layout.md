# 現在の収録内容とリポジトリ構成

現在は **凸最適化（最適化手法）** というひとつのテーマで、**8 つのインタラクティブな実験**を収録しています：5 駅の凸性ミニシリーズ（凸集合 → 凸関数 → 3 次元エピグラフ → 下位集合 → 凸集合の性質）、2 つの 2D/3D ラボ（幾何ラボ、勾配降下ラボ）、そして依存ゼロの簡易版「勾配反復法」です。

**詳しい一覧・操作方法・おすすめの学習ルートはこのページには載せていません**。テーマフォルダーからご覧ください：

- [**convex-optimization/**](../../convex-optimization/) —— 凸最適化のテーマフォルダー（GitHub が中の README を自動で表示します）
- [凸最適化編の詳細・convex-optimization/README.md](../../convex-optimization/README.md)

## リポジトリ構成

```
html-concept-labs/
├── index.html                        トップページ（GitHub Pages の入口。カードから全実験へ）
├── README.md                         この説明（中国語がメイン版）
├── README.en.md / README.ja.md / README.de.md / README.fr.md  各言語版（概要）
├── LICENSE                           CC BY-NC 4.0 ライセンス
├── CONTRIBUTING.md                   参加ガイド（中国語メインバージョン）
├── CONTRIBUTING.en.md / .ja.md / .de.md / .fr.md   各言語版
├── docs/                             追加ドキュメント（言語別：これは何か・ビジョン・構成・願望リスト・FAQ・ライセンス）
├── .nojekyll                         Jekyll ビルドを省略し、静的ファイルをそのまま公開
├── assets/
│   ├── demo.gif                      README / トップページのデモアニメーション
│   ├── annas-archive-farewell.jpg    アンナのアーカイブ別れの告知スクリーンショット（ビジョン章の挿絵）
│   ├── zlibrary-tribute.jpg          Z-Library によるアンナのアーカイブ追悼バナー（ビジョン章の挿絵）
│   ├── anna-never-dies.jpg         README ビジョン章の挿絵：アンナのアーカイブ「Anna never dies, anyone can be Anna.」
│   └── social-preview.png            シェア用カバー画像（1280×640）
├── .github/
│   ├── ISSUE_TEMPLATE/               Issue テンプレート：アイデア／誤り報告／新実験の名乗り
│   └── PULL_REQUEST_TEMPLATE.md      PR セルフチェックリスト
└── convex-optimization/              テーマ：凸最適化（最適化手法）
    ├── README.md                     テーマの詳細説明と収録リスト
    ├── 凸性实验/
    │   ├── 01-凸集.html
    │   ├── 02-凸函数.html
    │   ├── 03-三维上图集.html
    │   ├── 04-下水平集.html
    │   └── 05-凸集性质.html
    ├── 凸集与凸函数实验室.html
    ├── 梯度下降实验室.html
    └── 梯度迭代法.html
```

**取り決め**：ルート直下のフォルダー 1 つ＝テーマ 1 つ（凸最適化編は `convex-optimization/`、次の候補は `physics/`、`computer-science/`……）。テーマ内はさらにシリーズ別のサブフォルダーに分けてもよく、テーマの詳細な収録リストはそのフォルダーの `README.md` に書きます（例：[`convex-optimization/README.md`](../../convex-optimization/README.md)）。**新しいテーマの追加に設定変更は不要**で、push すれば GitHub Pages が自動公開します。`index.html` とルート README にそれぞれ 1 行入口を足し、テーマフォルダーに `README.md` を用意するだけです。


---

[← README に戻る](../../README.ja.md)
