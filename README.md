# buh-latex

LuaLaTeX 筆記、作業與短報告模板。預設使用 A4、12pt；西文與數學採 Libertinus，中文預設採思源宋／黑體（可切換為思源黑體或內附繁體標楷體），程式碼使用 JetBrains Mono。

## 安裝與編譯

需要 TeX Live 或 MiKTeX、`latexmk`、Biber、minted 所需的 `latexminted`，以及已安裝的 JetBrains Mono。minted 需要開啟 shell escape：

```sh
latexmk -lualatex -shell-escape -outdir=temp main.tex
```

PDF 會輸出到 `temp/main.pdf`；`latexmk` 會在需要時自動執行 Biber。

## 文件設定

在 `main.tex` 編輯文件。語言選項可用 `lang=en` 或 `lang=zh-TW`；繁體中文選項會切換模板提供的圖表、目錄與定理類名稱。中文字體預設使用思源宋／黑體（`cjkfont=noto`），也可改用思源黑體（`cjkfont=noto-sans`）或內附標楷體（`cjkfont=biaukai`）。

```latex
\title{課程筆記}
\subtitle{Homework 03}
\author{姓名 \quad 學號}
\institution{學校或機構名稱}
\date{Fall 2026}

\setheader{Course Name}{Fall 2026}
```

`\setheader{左側}{右側}` 可自訂頁首；空白欄位使用預設值（文件標題、目前章節）。將 `\TitleBlock` 放在 `\begin{document}` 後，作者、機構和日期會以 `|` 分隔，空白欄位會略過。

例如 `\setheader{}{\today}` 只更改右側；用 `~` 可讓某側顯示空白，例如 `\setheader{~}{~}`。

可在 `main.tex` 加上 `\titlelogo{figures/logo.pdf}`，將 logo 放在標題上橫線左上方。圖片會等比例縮放至最大 30 × 12 mm，與橫線相隔 3 mm，不影響標題和正文的位置；不設定或使用 `\titlelogo{}` 即隱藏。

## 排版與引用

- 定理、定義、引理、範例、註記與一般筆記框：`thm`、`definition`、`lemma`、`ex`、`remark`、`note`。
- 程式碼區塊：`\begin{code}{python}` … `\end{code}`；支援語法上色、長行換行和跨頁。
- 公式使用 `\eqref{eq:label}`；圖、表與定理類標籤可用 `\zcref{...}`。
- 參考文獻放在 `references.bib`，預設採作者－年份格式。用 `\textcite{key}` 插入敘述式引用，或用 `\parencite{key}` 插入括號式引用；超過兩位作者時文中縮寫為 *et al.*，文末列出完整作者。

定義框的最後一個參數是標籤名稱；引用時加上 `def:`：

```latex
\begin{definition}{Prediction}{prediction}
    A model maps an input to an output.
\end{definition}
See \zcref{def:prediction}.
```

其他可引用框的標籤前綴依序為 `thm:`、`lemma:`、`ex:`、`remark:`；`note` 不帶編號。多個標籤以逗號分隔，例如 `\zcref{fig:a,fig:b}`，會自動處理單複數與連續編號範圍。子圖引用顯示為 `Figure 1(a)`。

如需調整邊界，可在 `main.tex` 使用 `\geometry{margin=3cm}`。字體、色彩和共用版面設定集中在 `buh.sty`。
