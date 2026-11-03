# buh-latex

LuaLaTeX 筆記、作業與短報告模板。預設使用 A4、12pt；西文與數學採 Libertinus，中文採內附繁體標楷體，程式碼使用 JetBrains Mono。

## 安裝與編譯

需要 TeX Live 或 MiKTeX、`latexmk`、Biber、minted 所需的 `latexminted`，以及已安裝的 JetBrains Mono。minted 需要開啟 shell escape：

```sh
latexmk -lualatex -shell-escape -outdir=temp main.tex
```

PDF 會輸出到 `temp/main.pdf`；`latexmk` 會在需要時自動執行 Biber。

## 文件設定

在 `main.tex` 編輯文件。語言選項可用 `lang=en` 或 `lang=zh-TW`；繁體中文選項會切換模板提供的圖表、目錄與定理類名稱。

```latex
\title{課程筆記}
\subtitle{Homework 03}
\author{姓名 \quad 學號}
\institution{學校或機構名稱}
\date{Fall 2026}

\setheader{Course Name}{Fall 2026}
```

`\setheader{左側}{右側}` 可自訂頁首；空白欄位使用預設值（文件標題、目前章節）。將 `\TitleBlock` 放在 `\begin{document}` 後，作者、機構和日期會以 `|` 分隔，空白欄位會略過。

## 排版與引用

- 定理、定義、引理、範例、註記與一般筆記框：`thm`、`definition`、`lemma`、`ex`、`remark`、`note`。
- 程式碼區塊：`\begin{code}{python}` … `\end{code}`；支援語法上色、長行換行和跨頁。
- 公式使用 `\eqref{eq:label}`；圖、表與定理類標籤可用 `\zcref{...}`。
- 參考文獻放在 `references.bib`，預設採作者－年份格式。用 `\textcite{key}` 插入敘述式引用，或用 `\parencite{key}` 插入括號式引用；超過兩位作者時文中縮寫為 *et al.*，文末列出完整作者。

如需調整邊界，可在 `main.tex` 使用 `\geometry{margin=3cm}`。字體、色彩和共用版面設定集中在 `buh.sty`。
