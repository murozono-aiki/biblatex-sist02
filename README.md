# biblatex-sist02

**SIST 02-2007（参照文献の書き方）** の完全記述に準拠した bibLaTeX スタイルパッケージです。和文・欧文が混在する文献リストや、電子資料・ソフトウェア等の記述に対応しています。

- **関連 Web アプリ**: [BibLoom](https://bibloom.riyoddoo.com/)（本スタイル対応の多言語文献管理アプリ。`.bib` ファイルの編集・エクスポートに対応）

---

## 使い方

### 1. ファイルの配置

[Releases](https://github.com/murozono-aiki/biblatex-sist02/releases) から **`sist02.bbx`**, **`sist02.cbx`**, **`sist02.dbx`** の 3 ファイルを取得し、LaTeX 文書と同じフォルダ（または `TEXMFHOME/tex/latex/biblatex-sist02/` 配下）に配置します。

> **要件**: バックエンドは **Biber**（`backend=biber`）が必須です（`bibtex` 非対応）。TeX エンジンは LuaLaTeX / XeLaTeX / upLaTeX / pLaTeX / pdfLaTeX で動作します（日本語文書には LuaLaTeX を推奨）。

### 2. LaTeX 文書の記述例

```latex
\documentclass[paper=a4]{jlreq}
\usepackage{url}
\usepackage{hyperref}
\usepackage[backend=biber,style=sist02]{biblatex}
\addbibresource{references.bib}

\begin{document}
本文中で引用する例\cite{nishi2003}、複数文献の例\cite{shomei2003,miller2006,vanbreemen1998}。
上付きにせず引用したい場合は \inlinecite{fan2006} を使います。

\printbibliography[title=参考文献]
\end{document}
```

### 3. コンパイル

```bash
lualatex main.tex
biber main
lualatex main.tex
lualatex main.tex
```

---

## 主なオプションと引用コマンド

| オプション | 既定値 | 用途 |
|---|---|---|
| `superscript=true \| false` | `true` | 文書モードで `\cite` 等を上付き `[1]` にするか、通常位置 `[1]` にするか切替 |
| `slide=true \| false` | `false` | スライド向け簡易表示モード（番号なし箇条書き・短縮引用・タイトルへの URL/DOI リンク化） |
| `urldatelabel=accessed \| cited` | `accessed` | 入手日付ラベルの既定値（`参照` / `accessed` または `入手` / `cited`） |
| `maxbibnames=<N>` / `minbibnames=<N>` | `999`（スライド時は `2` / `1`） | 著者を `ほか` / `et al.` で省略する人数のしきい値 |

- `\cite{key}` / `\parencite{key}`: 文書モードでは `superscript` 設定に従って `[1]` を出力。`slide=true` では短縮引用（和文を含む場合は `（西, 石原, 2003）`、欧文のみは `(Fan et al., 2006)`）を出力
- `\autocite{key}`: 文書モードでは従来通り `[1]`。`slide=true` では**本文中に番号を出さずにスライド下部（脚注領域）へ簡易 1 行書誌を出力**（`\autocite[出典：][]{key}` でビジネス向けの番号なし出典行に最適）
- `\textcite{key}`: 文書モードでは `著者名 [1]`、`slide=true` では `西, 石原（2003）` / `Fan et al. (2006)` を出力
- `\footcite{key}` / `\smartcite{key}`: `slide=true` では**番号付きで**スライド下部（脚注）に簡易 1 行書誌を出力（1 枚のスライドに複数の異なる出典がある場合など）
- `\supercite{key}` / `\inlinecite{key}`: 設定に関わらず常に上付き `[1]` / 通常位置 `[1]` を出力
- **重要文献のみ末尾に出力**: 引用コマンド直後に `[f]` を付けると `featured` カテゴリへ自動登録されます（例: `\cite{key}[f]`、`\autocite{key}[f]`、`\footcite{key}[f]`）。末尾で `\printbibliography[category=featured,heading=none]` を呼ぶと登録分のみ出力されます。

### スライドモード（`slide=true`）の記述例

```latex
\usepackage[backend=biber,style=sist02,slide=true]{biblatex}
\addbibresource{references.bib}

% 本文中: 短縮引用（[f] を付けると末尾の重要文献リストにも登録）
和文論文\cite{nishi2003}[f]、欧文論文\parencite[p. 42]{fan2006}。
% スライド下部（番号なし・ビジネス／セミナー向け）
図表の解説。
\autocite[出典：][]{sakamoto2005}[f]
% スライド下部（番号付き・複数出典を対応付ける場合）
学術脚注\footcite{nishi2003}。

% 末尾スライド: [f] または \addtocategory{featured}{...} で指定した文献のみ箇条書き表示
\printbibliography[category=featured,heading=none]
```

---

## 詳細ドキュメント・サンプル

- [パッケージオプション・文中引用コマンド一覧](./docs/citations-and-options.md)
- [カスタムフィールド・著者名／言語判定・対応エントリタイプ](./docs/fields-and-entries.md)
- サンプル文書: [`main.tex`](./main.tex) / [`references.bib`](./references.bib)

---

## ライセンス

[MIT License](./LICENSE)
