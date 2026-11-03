# buh-latex

LuaLaTeX 筆記、作業與短報告模板。預設為 A4、12pt、四邊 25.4 mm；西文及數學採 Libertinus，中文採附帶的繁體標楷體 TC，粗體使用合成加厚。JetBrains Mono 的小寫字高會與正文匹配，讓行內程式碼的視覺大小保持協調。

## 建置

需要包含相關套件的 TeX Live 或 MiKTeX、`latexmk`、Biber、minted 所需的 `latexminted`，以及已安裝的 JetBrains Mono 字體。

在 repository 根目錄執行：

```sh
latexmk -lualatex -shell-escape -outdir=temp main.tex
```

PDF 輸出至 `temp/main.pdf`。`latexmk` 會在需要時執行 Biber；手動更新文獻可使用 `biber temp/main`。

## 文件與頁首

在 `main.tex` 填寫內容，語言標籤可選 `\usepackage[lang=en]{buh}` 或 `\usepackage[lang=zh-TW]{buh}`。`zh-TW` 表示繁體中文。

```latex
\title{課程筆記}
\subtitle{Homework 03}
\author{姓名 \quad 學號}
\institution{課程名稱}
\date{Fall 2026}

\setheader{Course Name}{Fall 2026}
```

`\setheader{左側}{右側}` 的空白參數會恢復該側預設：左側為文件標題，右側為目前節名；`\setheader{}{}` 恢復兩側預設。

將 `\TitleBlock` 放在 `\begin{document}` 後第一個位置。其頁面只顯示頁碼，作者、機構、日期以 `|` 分隔，空白欄位自動略過。圖表放在標題後，避免向前浮動到標題上方。

## 常用環境

- 定理、定義、引理、範例、註記：`thm`、`definition`、`lemma`、`ex`、`remark`。
- 一般筆記框：`note`。
- 程式碼：`\begin{code}{python}` … `\end{code}`。
- 公式引用使用 `\eqref{eq:label}`；圖、表與定理可用 `\zcref{...}`。
- 參考文獻放在 `references.bib`，預設使用作者－年份格式；文中使用 `\textcite{key}`（敘述式）或 `\parencite{key}`（括號式），超過兩位作者時引用縮寫為 *et al.*。

```latex
\begin{thm}{定理名稱}{sample}
    定理內容。
\end{thm}
參見\zcref{thm:sample}。
```

如課程另有邊界要求，可在載入套件後用 `\geometry{margin=3cm}` 覆寫。中文字體、合成粗體、色彩與共用樣式集中在 `buh.sty`。

## 檔案整理

`main.tex`、`buh.sty`、`references.bib`、`fonts/` 和格式化設定為主要來源；`temp/`、編譯產物、快取及個人編輯器設定由 Git 忽略。Agent 規範及工作文件集中在 `.agent/`，其中只追蹤規範。
