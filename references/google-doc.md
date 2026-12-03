# 把学习总结写进 Google Doc

用两种文档，都放在 Google Drive 的 `HTL` 文件夹里：

- **每次学习一份总结**，标题 `HTL｜<主题>｜<YYYY-MM-DD>`。
- **一份总表**，标题 `HTL 学习总表`，存复习计划和方法记录。整个 skill 只有这一份，每次都更新它，不要新建第二份。

当前环境里有 google-workspace skill 的话，第一次写之前读一下它的 Docs 参考。下面是这件事需要的最小做法。工具名在不同环境里前缀不同，按名字结尾找：Drive 的 `search_files`、`create_file`、`read_file_content`，Docs 的 `update_doc`。

## 1. 找到文件夹和总表

1. Drive `search_files`，查询 `title = 'HTL' and mimeType = 'application/vnd.google-apps.folder' and trashed = false`。没有就用 `create_file` 建：`title: "HTL"`，`contentMimeType: "application/vnd.google-apps.folder"`。
2. Drive `search_files`，查询 `title contains 'HTL 学习总表' and trashed = false`。没有就按第 3 节的模板建一份。

搜索字段要写 `title`，写 `name` 会报错。

## 2. 写这次的总结

Drive `create_file`：

- `title`：`HTL｜主题｜日期`
- `parentId`：HTL 文件夹的 id
- `contentMimeType`：`text/html`
- `textContent`：下面的 HTML

Drive 会把 `<h1> <h2> <p> <ul> <ol> <li> <b>` 转成 Google Docs 自己的标题和列表。列表用 `<ul>` `<ol>`，不要自己打"•""1."。文档里不放 emoji。

模板（按实际填，每部分都写短）：

```html
<h1>主题</h1>
<p>2026-12-03 · 当场小测 2/3 · 下次复习 2026-12-04</p>
<h2>考点判断</h2>
<p>（只在备考时写：把开头那张"考到概率 / 重要吗 / 怎么学"的表照搬过来，用 table 标签，第一行用 th，不然转换后会多出一行空表头）</p>
<h2>一句话总结</h2>
<p>……</p>
<h2>核心概念</h2>
<ul>
  <li><b>概念 A</b>：一句话说清。例子：这次最好懂的那个例子。</li>
</ul>
<h2>我答错过的地方</h2>
<ul>
  <li>我以为：……。实际上：……。原因：……。（如果是靠图或动画看懂的：帮我看懂的是……，有链接就附上）</li>
</ul>
<h2>问答记录</h2>
<ol>
  <li>问：……　我答：……　结果：对 / 不对 / 对一半</li>
</ol>
<h2>复习题</h2>
<ol>
  <li>……</li>
</ol>
<h2>复习题答案</h2>
<ol>
  <li>……</li>
</ol>
<h2>复习计划</h2>
<p>第 1 次 12-04，第 2 次 12-07，第 3 次 12-14，第 4 次 01-04。每次复习后以总表为准。</p>
```

"我答错过的地方"最重要，复习题主要从这里出。"问答记录"写精简版，不用逐字照抄。

## 3. 总表

总表里每条记录都是一行纯文本。更新时只用 Docs `update_doc` 的 `replaceAllText`：不用算位置，也不用带 revision guard。

每行用全角符号：编号放在 `【】` 里，字段之间用 `｜` 隔开。半角的 `[ ] | * _` 会被 `read_file_content` 当成 Markdown 加上反斜杠，拼替换文本时容易对不上。

### 新建模板

`create_file`，`title: "HTL 学习总表"`，`parentId` 是 HTL 文件夹，`contentMimeType: "text/html"`：

```html
<h1>HTL 学习总表</h1>
<p>这份文档由 HTL skill 自动维护，一行一条。请不要改动【】里的编号和“以上为”开头的标记行。</p>
<h2>复习清单</h2>
<p>（以上为复习清单）</p>
<h2>方法记录</h2>
<p>（以上为方法记录）</p>
<h2>考试预测</h2>
<p>（以上为考试预测）</p>
```

旧的总表如果没有"考试预测"这一节（读出来找不到"（以上为考试预测）"），先补上：用 Docs `read_doc` 拿到文档末尾位置和 `revisionId`，在最后一段末尾插入"\n考试预测\n（以上为考试预测）"，再把"考试预测"那一段设成 `HEADING_2`，两个请求放在同一批，带上 `writeControl.requiredRevisionId`。

### 加一条复习

每次学完加一行：用 `replaceAllText` 把标记行换成"新行 + 换行 + 标记行"。

```json
{"replaceAllText": {
  "containsText": {"text": "（以上为复习清单）", "matchCase": true},
  "replaceText": "【R-20261203-1742】TCP 三次握手｜下次 2026-12-04｜间隔 1 天｜已复习 0 次｜文档 https://docs.google.com/document/d/…\n（以上为复习清单）"
}}
```

编号是 `R-日期-时分`（写入那一刻的时间，比如 17:42 就是 `1742`），M 和 E 也一样。不要用"当天第几条"：好几个会话同时学的时候，各自数出来的序号会撞。写之前再读一次总表，同一个编号已经有了就在后面加 `b`；写完读回来检查，没有重复。

改一行时 `containsText` 一定要填整行原文，不能只填编号，不然可能改到别的行。

### 更新一条复习

复习完，用 `replaceAllText` 把这一行整行换掉：`containsText.text` 填刚读到的整行原文，`matchCase: true`。

间隔规则：答对一半以上，间隔按 1 → 3 → 7 → 21 → 60 天往后走，"下次"改成今天加新间隔；一半以下，退回 1 天。60 天的那次也答对了，就在行尾加"｜已掌握"，之后不再提醒。

有考试日期时，在行里加一段"｜考试 2026-12-10"。算出来的"下次"如果晚于考试，就改成考试前一天；考试过后删掉这一段，按正常间隔走。

删一行（比如用户说某个主题不用复习了）：`containsText.text` 填整行原文再加 `\n`，`replaceText` 填空字符串，这样不会留下空行。

### 加一条方法记录

替换 `（以上为方法记录）`，格式：

`【M-20261203-1742】2026-12-03｜TCP 三次握手｜试了：默认｜当场 2/3｜复习 待填｜意见：例子再短一点`

"试了"写这次改动的那一个变量，没改就写"默认"。复习后把"复习 待填"换成"复习 2/3（12-04）"，之后每次复习接在后面："复习 2/3（12-04），3/3（12-07）"。

### 加或更新一条考试预测

备考时学完，替换 `（以上为考试预测）` 加一行，格式见 `exam.md`。同一门课同一场考试只保留一行：已经有这门课的行，就用 `replaceAllText` 整行换成补充后的内容。考完填"实际考到"和"命中"，也是整行替换。

### 读

用 Drive `read_file_content`，带上 `includeComments: true`（不带的话，emoji 会乱码，结尾也会被截掉）。拿到的是 Markdown，从里面找今天或更早到期的复习行。拼 `containsText` 时，如果读到的文字里有 Markdown 转义加的反斜杠，先去掉。文档链接里也会出现：`1\_QVco…` 要还原成 `1_QVco…`，不然整行对不上。

## 4. 检查

写完再用 `read_file_content` 读一遍：总结文档的各部分都在；总表里的新行在对应标记行的上面，没有重复，标记行还在。然后在对话里把总结文档的链接给用户。
