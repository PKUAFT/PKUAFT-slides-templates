# 北京大学金融科技协会 · 演示模板

16:9 演示模板，同一版式提供三种格式。

## PowerPoint（`AFT.pptx`）

![封面](preview/pptx-cover.png)
![内容页](preview/pptx-content.png)

## Beamer（`beamer/main.tex`）

一页一个 `frame`：标题写在 `\begin{frame}[t]{…}`，正文用 `itemize`，页脚用 `\source{…}`；加页复制一段即可。

```latex
\begin{frame}[t]{3.1 标题}
  \begin{itemize}
    \item 一级要点
    \item 二级要点
      \begin{itemize}
        \item 次级要点
      \end{itemize}
  \end{itemize}
  \source{资料来源：XXXX}
\end{frame}
```

![封面](preview/beamer-cover.png)
![内容页](preview/beamer-content.png)

## HTML（`web/index.html`）

一页一个 `<section class="slide">`：改标题和正文，加页复制一节，页码自动。

```html
<section class="slide" data-title="3.1 标题">
  <img class="brand" src="../assets/logo.png" alt="">
  <h2 class="title">3.1 标题</h2>
  <div class="rule rule--head"></div>
  <div class="body">
    <ul>
      <li>一级要点</li>
      <li>二级要点
        <ul><li>次级要点</li></ul>
      </li>
    </ul>
  </div>
  <div class="rule rule--foot"></div>
  <p class="source">资料来源：XXXX</p>
  <div class="page">
    <svg viewBox="0 0 59.92 29.69" aria-hidden="true">
      <polygon points="0,0 44.97,0 59.92,14.84 44.97,29.69 0,29.69"
               fill="#C00000" stroke="#600000" stroke-width="1"/>
    </svg>
    <img class="page__mark" src="../assets/badge-mark.png" alt="">
    <span class="page__num"></span>
  </div>
</section>
```

![封面](preview/html-cover.png)
![内容页](preview/html-content.png)
