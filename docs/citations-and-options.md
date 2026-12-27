# パッケージオプションと文中での引用コマンドガイド

[`sist02.bbx`](../sist02.bbx) および [`sist02.cbx`](../sist02.cbx) が提供するパッケージオプションと、本文中で使用できる引用コマンド（`biblatex` 標準コマンドおよび `sist02` 固有拡張）の詳細リファレンスです。

[← README に戻る](../README.md)

---

## 1. パッケージオプション

### 1.1 `superscript=true | false`（既定値: `true`）

本文中の `\cite`・`\parencite`・`\cites`・`\parencites`・`\autocite` が生成する参照番号を上付き文字にするか、本文と同じベースラインに配置するかを文書全体で切り替えます。

**上付き角括弧にする場合（既定値）**:

```latex
\usepackage[backend=biber,style=sist02]{biblatex}
% 明示する場合: \usepackage[backend=biber,style=sist02,superscript=true]{biblatex}
```

- 文中の `\cite{nishi2003}` は `^[1]` のように角括弧ごと上付きで出力されます（直前の不要な空白を除き、参照記号直前での改行を禁止します）。

**上付きにせず通常位置で出力する場合**:

```latex
\usepackage[backend=biber,style=sist02,superscript=false]{biblatex}
```

- 文中の `\cite{nishi2003}` は `[1]` のように本文と同じベースライン上に出力されます。

### 1.2 `slide=true | false`（既定値: `false`）

文書向けの SIST 02 完全記述（番号付き）と、スライド向けの簡易表示（番号なし箇条書き・短縮引用）を切り替えます。

```latex
\usepackage[backend=biber,style=sist02,slide=true]{biblatex}
```

`slide=true` 指定時は以下が自動で適用されます（`slide=true` の**後ろ**に `maxbibnames=3` 等を指定すれば上書き可能です）。

- **既定の著者数上限**: `maxbibnames=2, minbibnames=1, maxcitenames=2, mincitenames=1`（3 名以上は先頭 1 名＋`ほか` / `et al.`）
- **末尾の文献一覧**: 番号 `[1]` を付けない箇条書き環境（`sist-slide` = `itemize`）
- **簡潔な書誌項目**: 巻号・ページ・ISBN・出版地・入手先・参照日時・媒体表示を省略（Web ページや論文等を含め `shorttitle` ではなく `title` を使用）
- **ハイパーリンク**: `hyperref` 読込時、`url` または `doi` があれば `title`（短縮引用ではラベル全体）にクリック可能なリンクを付与（`doi` は `https://doi.org/...`）
- **学術／ビジネス／セミナー兼用**: モード内のサブ分岐は設けず、標準引用コマンドの使い分けで対応します（`\cite` / `\parencite` で本文中の短縮引用、`\autocite[出典：][]{key}` で番号なしのスライド下部出典、`\footcite` で番号付き脚注など）。

### 1.3 `urldatelabel=accessed | cited`（既定値: `accessed`）

`urldate` 出力時のラベルの既定値を切り替えます。

- `urldatelabel=accessed`（既定）: 和文文献では `参照`、欧文文献では `accessed` を出力
- `urldatelabel=cited`: 和文文献では `入手`、欧文文献では `cited` を出力

> [!NOTE]
> エントリ側でカスタムフィールド `accesslabel` が指定されている場合は、パッケージオプションよりもエントリ側の `accesslabel` が優先されます。

### 1.4 `maxbibnames=<N>` / `minbibnames=<N>`（既定値: `999` / スライド時は `2`, `1`）

SIST 02 完全記述の原則に従い、既定では `maxnames=999, minnames=999` としてすべての著者を省略せずに列記します。著者数が多い文献を省略表示したい場合は以下のように上書きできます。

```latex
\usepackage[backend=biber,style=sist02,maxbibnames=2,minbibnames=2]{biblatex}
```

- 省略記号は和文文献で `ほか`、欧文文献で `et al.` が自動選択されます。

### 1.5 自動的に有効化される `biblatex` 標準オプション

`sist02.bbx` および `sist02.cbx` により、ロード時に以下のオプションが既定で設定されます。

| 設定項目 | 既定値 | 目的 |
|---|---|---|
| `giveninits` | `false` | 欧文著者名の名をイニシャル化せず完全表記 |
| `useprefix` | `true` | `van`, `de` 等の前置詞を姓の前に維持 |
| `maxnames` / `minnames` | `999` | 原則すべての著者名を列記 |
| `sorting` | `none` | 本文中での引用順に文献番号を割り当て |
| `sortcites` | `true` | `\cite{b,a}` のような複数引用を文献番号順に自動整列 |
| `date` / `urldate` / `eventdate` / `updatedate` | `iso` | 日付を ISO 8601 拡張形式（`YYYY-MM-DD`）で出力 |
| `seconds` | `true` | 時刻を含むタイムスタンプを秒まで表現可能 |
| `isbn` / `doi` / `eprint` | `true` | ISBN・DOI・eprint 識別子を出力 |
| `autocite` | `inline` | 基底スタイル `numeric-comp` に従い `\autocite` を `\parencite` へ委譲 |
| `\bibrangedash` | `\textendash` | 連続参照番号の圧縮区切り（例: `[7–10]`） |
| `\multicitedelim` | `\addcomma\space` | 非連続参照番号の区切り（例: `[1, 4]`） |

---

## 2. 文中での引用の使い方

### 2.1 上付き・通常位置の混在や個別切替

パッケージオプション `superscript` で文書全体の既定を決めた上で、特定の箇所だけ逆の形式を使いたい場合は `\supercite` と `\inlinecite` を使い分けます。

```latex
% superscript=true（既定）のとき
通常は上付きで参照します\cite{nishi2003}。
文中で括弧を通常の高さにしたい場合は \inlinecite{nishi2003,fan2006} を使います。

% superscript=false のとき
通常はベースライン上で参照します \cite{nishi2003}。
脚注番号風に上付きにしたい箇所では\supercite{shomei2003}を使います。
```

### 2.2 複数文献の圧縮・前置詞／後置詞（prenote / postnote）

`sist02.cbx` は `numeric-comp` を継承しているため、複数キーの指定時に自動で昇順ソートと連続番号の圧縮が行われます。

```latex
% 連続する番号 7, 8, 9, 10 を参照 -> [7–10]
図書\cite{shomei2003,miller2006,vanbreemen1998,lit_edition2025}

% 非連続の番号 1, 4 を参照 -> [1, 4]
関連研究 \inlinecite{nishi2003,fan2006}

% 参照箇所（ページ番号等）を明記する場合
第3章を参照\cite[p. 42]{shomei2003}
詳細を比較\cite[詳しくは][第2節]{nishi2003}
```

### 2.3 スライドモード（`slide=true`）での引用と重要文献の絞り込み

`slide=true` では、和文・欧文判定（`isjapanese`）に応じて囲み括弧を全角 `（…）` と半角 `(…)` で自動切替します。複数引用に和文文献が 1 件でも含まれる場合は全角 `（…）` を使用します。

```latex
% 本文中: 短縮引用
和文2名\cite{nishi2003}         % -> （西, 石原, 2003）
和文3名以上\cite{kennedy2005}  % -> （森ほか, 2005）
欧文3名以上\cite[p. 42]{fan2006} % -> (Fan et al., 2006, p. 42)
和欧混在\cite{fan2006,nishi2003} % -> （西, 石原, 2003; Fan et al., 2006）
規格\cite{jis2002}             % -> （JIS L 1902:2002）
Web（編者のみ）\cite{sakamoto2005} % -> （坂本, 2005）
Web（組織のみ）\cite{w3c_test}     % -> (W3C, 2024)
文中組み込み\textcite{nishi2003}   % -> 西, 石原（2003）
文中組み込み\textcite{fan2006}     % -> Fan et al. (2006)

% スライド下部（番号なし）: 本文中に番号を出さず下部へ簡易1行書誌を出力（脚注カウンタも進めない）
\autocite[出典：][]{w3c_test}
\autocite[出典：][]{sakamoto2005,smine2005}

% スライド下部（番号付き）: 複数出典を本文と対応付ける場合
学術脚注\footcite{nishi2003}
ビジネス脚注\footcite[出典：][]{sakamoto2005}
```

#### 末尾に「重要な文献のみ」を表示する方法（`featured` カテゴリと `[f]` オプション）

`sist02` は `featured` カテゴリを既定で用意しています。`\addtocategory{featured}{key}` で直接指定するほか、引用コマンドの引数直後に空白を挟まず **`[f]`** を付けることで、引用と同時に `featured` へ登録できます（`slide=false` / `slide=true` 共通）。

```latex
\cite{nishi2003}[f]              % 引用しつつ featured へ登録
\cite[p. 42]{fan2006}[f]         % postnote と併用可
\cite{shomei2003,annot2026}[f]   % 複数キーの一括登録可
\footcite[出典：][]{sakamoto2005}[f]
\addtocategory{featured}{jis2002} % 直接登録も可

% 末尾の参考文献スライド（重要文献のみ）
\printbibliography[category=featured,heading=none]

% 必要であれば補足（Appendix）スライドに残りを出力
\printbibliography[notcategory=featured,heading=none]
```

> [!NOTE]
> - 空白を挟んだ `[...]`（例: `\cite{key} [補足]`）はオプションとして解釈されません。
> - `}` 直後に `[f]` 以外の角括弧（例: `\cite{key}[注]`）が続いた場合はそのまま再出力されます。
> - `\cites` / `\parencites` などの複数組コマンドには `[f]` ラッパーは適用されないため、その場合は `\addtocategory{featured}{...}` を併用してください。

---

## 3. 引用コマンド一覧（`biblatex` 標準＋`sist02` 拡張）

`biblatex` 標準コマンドは、原則として先頭大文字版（`\Cite`, `\Textcite`, `\Autocite` 等）で文頭大文字化、末尾に `s` を付けた複数形（`\cites`, `\parencites`, `\textcites`, `\autocites` 等）でキーごとに個別の prenote / postnote を渡せます。

| コマンド | 複数形・先頭大文字版 | `sist02`（文書モード: `slide=false`） | `sist02`（スライドモード: `slide=true`） | `[f]` 対応 |
|---|---|---|---|---|
| `\cite[pre][post]{key}[f]` | `\cites`, `\Cite`, `\Cites` | `superscript` 設定に従って `[1]` | 短縮引用（和文含むと `（…）`、欧文のみ `(…)`） | ○ |
| `\parencite[pre][post]{key}[f]` | `\parencites`, `\Parencite` | `\cite` と同じ | `\cite` と同じ | ○ |
| `\autocite[pre][post]{key}[f]` | `\autocites`, `\Autocite` | `\parencite` に委譲（`[1]`） | **番号なし**でスライド下部（脚注領域）に簡易 1 行書誌を出力（カウンタ不変、`[出典：][]` 可） | ○ |
| `\textcite[pre][post]{key}[f]` | `\textcites`, `\Textcite` | `著者名 [1]` | `著者（年）` / `著者 (年)`（規格は `番号:年`） | ○ |
| `\footcite[pre][post]{key}[f]` | `\footcites`, `\Footcite` | 脚注内に `[1]` | 脚注内に簡易 1 行書誌（`[出典：][]` 可） | ○ |
| `\footcitetext[pre][post]{key}[f]` | `\footcitetexts` | 脚注テキストに `[1]` | 脚注テキストに簡易 1 行書誌 | ○ |
| `\smartcite[pre][post]{key}[f]` | `\smartcites`, `\Smartcite` | 脚注内 `[1]` / 本文は脚注 `[1]` | 脚注内は短縮引用 / 本文は簡易 1 行書誌の脚注 | ○ |
| `\supercite[pre][post]{key}[f]` | `\supercites` | 常に角括弧付き上付き `[1]` | 常に角括弧付き上付き `[1]`（数値エスケープ） | ○ |
| `\inlinecite[pre][post]{key}[f]` | `\inlinecites` | 常に通常位置 `[1]` | 常に通常位置 `[1]`（数値エスケープ） | ○ |
| `\citetitle{key}[f]` | — | 題名を出力 | 題名を出力（`url`/`doi` があればリンク化） | ○ |
| `\fullcite{key}[f]` / `\footfullcite{key}[f]` | — | SIST 02 完全書誌を展開 | 簡易 1 行書誌を展開 | ○ |
| `\citeauthor{key}` / `\citeyear{key}` / `\citedate{key}` / `\citeurl{key}` | `\Citeauthor` | 各フィールドのみ出力 | 各フィールドのみ出力 | — |
| `\notecite[pre][post]{key}` / `\nocite{key}` | `\Notecite`, `\pnotecite`, `\fnotecite` | 標準と同じ | 標準と同じ（`\nocite` + `\addtocategory` で推奨資料追加可） | — |

---

## 関連ドキュメント

- [カスタムフィールド・言語／著者名判定・対応エントリタイプ一覧](./fields-and-entries.md)
- [BibLoom（SIST 02 対応 Web 文献管理アプリ）](https://bibloom.riyoddoo.com/)
