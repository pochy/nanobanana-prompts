# Nano Banana Pro プロンプト集

Google Gemini の画像生成機能「Nano Banana Pro」用のプロンプト集です。

## 概要

Nano Banana Pro は、高精度な画像生成と正確な制御が可能な画像生成モデルです。このリポジトリでは、様々な用途やスタイルに対応したプロンプトを収集・整理しています。

## Nano Banana Pro について

Nano Banana Pro は以下の特徴を持っています：

- **高度なテキストレンダリング**: より鮮明で正確なテキストを含む画像を作成
- **正確な編集コントロール**: 照明、カメラアングル、アスペクト比などを細かく調整可能
- **2K 解像度**: プロ仕様の鮮明な高解像度画像を提供
- **より広範な世界の知識**: インフォグラフィックや図などのユースケースで、より正確で詳細な生成が可能
- **写真の組み合わせ**: 複数の写真をシームレスにブレンド

## 使い方

1. Gemini アプリで「🍌 画像を作成」を選択
2. モデルメニューから「**思考モード**」を選択（Nano Banana Pro）
3. このリポジトリのプロンプトを参考に入力

## プロンプトの書き方のコツ

1. **シンプルな手順で始める**: 「対象 / 行動 / シーンの画像を作成 / 生成して」という形式から組み立てる
2. **具体的に詳細を描写**: できるだけ詳しい情報を含める
3. **構図、スタイル、画質を考慮**: アスペクト比、スタイル、画質を指定する
4. **想像力を発揮**: ユニークなシーンやオブジェクトの作成に挑戦

## ディレクトリ構造

```
.
├── README.md           # このファイル
├── AGENTS.md           # Cursor Agent用の指示（シンプル版）
├── CONTRIBUTING.md     # 貢献ガイド
├── CHANGELOG.md        # 変更履歴
├── LICENSE             # ライセンス（MIT）
├── REVIEW.md           # プロジェクトレビュー
├── .cursor/            # Cursor設定
│   └── rules/          # プロジェクトルール（MDC形式）
│       ├── project.mdc         # プロジェクト全体ルール
│       └── prompt-format.mdc   # プロンプトファイルフォーマット
├── prompts/            # プロンプト集
│   ├── INDEX.md        # プロンプトインデックス
│   ├── TEMPLATE.md     # プロンプトテンプレート
│   ├── characters/     # キャラクター関連
│   ├── scenes/         # シーン・風景
│   ├── objects/        # オブジェクト・アイテム
│   ├── styles/         # スタイル別
│   └── text-rendering/ # テキストレンダリング
└── examples/           # 使用例・サンプル
```

## プロンプト一覧

プロンプトの一覧は [prompts/INDEX.md](prompts/INDEX.md) を参照してください。

## Cursor 設定

このプロジェクトは、Cursor の最新のルール仕様に対応しています：

- **`.cursor/rules/`**: プロジェクトルール（MDC 形式）
  - `project.mdc`: プロジェクト全体に常に適用されるルール
  - `prompt-format.mdc`: プロンプトファイル編集時に自動適用されるフォーマット規則
- **`AGENTS.md`**: シンプルな Agent 指示（プロジェクトルート）

詳細は [Cursor Rules ドキュメント](https://docs.cursor.com/ja/context/rules) を参照してください。

## 参考リンク

- [Nano Banana Pro 公式ページ](https://gemini.google/jp/overview/image-generation/?hl=ja)
- [Google ブログ: Nano Banana Pro](https://blog.google/intl/ja-jp/company-news/technology/nano-banana-pro/)

## ライセンス

このプロンプト集は [MIT License](LICENSE) の下で公開されています。プロンプトの改善提案や追加は、プルリクエストをお願いします。

## 貢献

プロンプトの追加や改善を歓迎します。以下の点にご注意ください：

- プロンプトは具体的で再現可能なものを心がけてください
- カテゴリごとに適切なディレクトリに配置してください
- 必要に応じて使用例や説明を追加してください
