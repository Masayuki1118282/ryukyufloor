# 有限会社琉球フロアー — HP実装サマリー

## SEO設計

| 項目 | 内容 |
|------|------|
| `<title>` | 左官工事・土間コンクリート仕上げ｜有限会社琉球フロアー｜愛知県一宮市 |
| `<meta description>` | 愛知県一宮市の左官工事専門会社。土間コンクリート仕上げ・道路高架橋仕上げ・硬質床材カラークリート仕上げなど、創業30年以上の確かな実績。まずはお気軽にお電話ください。0586-77-5712 |
| H1 | 地域の床を、職人の技で。土間コンクリートの専門会社 |
| ローカルSEO | title・H2に「愛知県一宮市」を含む |
| 構造化データ | LocalBusiness / FAQPage |

### 見出し構造
- H2: こんなお困りごとはありませんか？（課題提起）
- H2: 事業内容・施工メニュー（サービス）
- H2: 私たちが選ばれる4つの理由（差別化）
- H2: 地域とともに歩んで30年以上（About）
- H2: よくあるご質問（FAQ）
- H2: まずはお気軽にご相談ください（CTA）
- H2: 会社概要（Company）

---

## CV（コンバージョン）設計

| 項目 | 内容 |
|------|------|
| 主要CV目標 | 電話問い合わせ |
| Primary CTA | 「今すぐ無料でお電話相談する」 |
| CTA配置 | ①ヒーロー ②サービス直後 ③理由セクション ④About ⑤CTAセクション |
| SP固定バー | position:fixed; bottom:0 — 電話ボタン＋相談ボタン |

---

## デザイン仕様

| 項目 | 値 |
|------|-----|
| スタイル名 | 職人信頼モダン |
| Primary Color | #1E293B（濃紺グレー） |
| Accent/CTA | #F97316（オレンジ） |
| Background | #F8FAFC |
| 見出しフォント | Noto Serif JP |
| 本文フォント | Noto Sans JP |
| ヒーロータイプ | Full-bleed（コンクリート・施工現場画像） |
| アニメーション | IntersectionObserver scroll reveal |
| Border Radius | 8px |

---

## 実装チェックリスト

- [x] Google Fonts（Noto Serif JP / Noto Sans JP）インポート
- [x] CSSカスタムプロパティでカラー管理
- [x] モバイルファースト設計
- [x] CTAボタン5箇所以上配置
- [x] SP時 btn-block → width:100%
- [x] SP固定バー（position:fixed; bottom:0; z-index:300）
- [x] 画像 alt 属性にキーワード含む
- [x] IntersectionObserverスクロールアニメーション
- [x] FAQアコーディオン形式
- [x] LocalBusiness・FAQPage 構造化データ
- [x] OGP メタタグ
- [x] プライバシーポリシー（トグル表示）

---

## ファイル構成

```
output/
├── index.html   ← 完全なHP（全CSS・JS込みの単一ファイル）
└── README.md    ← 本ファイル
```

## 画像について

現在はUnsplashの仮置き画像を使用しています。
実写素材が用意できた場合は、以下の箇所を差し替えてください：

| 用途 | 差し替え場所 |
|------|------------|
| ヒーロー背景 | `.hero-bg` の `background-image` URL |
| About写真 | `#about` 内 `<img>` の `src` |
| サービス各画像 | `service-img` の `src`（6枚） |
