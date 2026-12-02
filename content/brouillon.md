
注释：
json+一个“”note“：”XXXXXX“
script.js 里的jsonToHTML加一段 if
    if (item.note) {
      caption += `<p class="note">${item.note}</p>`;
    }
style.css 给它一点样式
.note {
  margin-top: 0.75em;   /* 和上面的资料隔开一点 */
}

在 JSON 里写长文字要注意的 3 件事

1. 不能直接换行
整段注释必须写在同一行里。在 JSON 的引号里按回车，文件就坏了。

👉 VS Code 里按 Option + Z（Windows 是 Alt + Z）打开自动换行。这样长句子会在屏幕上折行显示，但文件里还是一行，看起来就舒服多了。

2. 双引号要小心
注释里如果要引用一句话，用 " 会把 JSON 搞坏。改用单引号 '，或者中文引号"“ ”"、法语引号« »，都没问题。

3. 想分段怎么办？
可以在文字里直接写 HTML 的 <br>：

json
"note": "第一段…… <br><br> 第二段……"





The **Harmonia Macrocosmica** is a star atlas written by Andreas Cellarius and published in 1660 by Johannes Janssonius. The first part of the atlas contains copper plate prints depicting the world systems of Claudius Ptolemy, Nicolaus Copernicus and Tycho Brahe. At the end are star maps of the classical and Christian constellations, the latter ones as introduced by Julius Schiller in his Coelum stellatum christianum of 1627.