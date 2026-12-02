# 原设 · ORIGINAL CHARACTER

一本关于原创角色、世界观与叙事的独立刊物。这个仓库是它的网页版阅读间：纸刊的版面、红色的批注、可以折叠的文章目录，以及放在浏览器本地的阅读进度。

- **零依赖**：所有样式写在 `index.html` 的 `<style>` 里，所有逻辑是原生 JavaScript；不加载任何外部库、字体或 CDN。
- **纯静态**：可以直接部署到 GitHub Pages，不需要构建、不需要服务器。
- **内容用 Markdown 维护**：每一期是一个文件夹，文章是 `.md`，图片是 `.webp`，索引是 `content/issues.json`。
- **阅读状态保存在本机**：阅读进度、续读位置、收藏、目录折叠状态、字号与单双栏偏好都写入 `localStorage`。
- **纸刊式排版**：宋体正文、首行缩进两字、红色章节牌、页眉页码、可选的双栏版式；打印时自动排成双栏。

第一期《创刊号》收录 9 篇文章、18 幅画作，共 44 页原刊。

## 预览

![《原设》首页](preview/home-desktop.png)

![文章阅读页](preview/article-desktop.png)

![本期相册](preview/gallery-desktop.png)

---

## 本地预览

因为文章和索引是通过 `fetch()` 读取的，**不要直接双击 `index.html`**（`file://` 会被浏览器的安全策略拦截）。在本目录启动一个静态服务器：

```bash
cd 原设
python -m http.server 8000
```

然后打开 <http://localhost:8000>。

如果使用 Node.js，也可以：

```bash
npx serve .
```

---

## 部署到 GitHub Pages

1. 新建一个 GitHub 仓库，把本目录（`原设`）里的全部文件放到仓库根目录。
2. 确认根目录有 `index.html` 和 `content/issues.json`，并保留 `.nojekyll`（它让 GitHub Pages 跳过 Jekyll 处理）。
3. 进入仓库 **Settings → Pages**。
4. **Source** 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
5. 等一两分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`。

站内所有路径都是相对路径，使用 `#/` 哈希路由，因此不需要额外的 404 重写规则，放在仓库子路径下也能正常工作。

> 如果 `.nojekyll` 没有被 git 记录，执行 `git add -f .nojekyll`。

---

## 目录结构

```text
原设/
├─ index.html                    # 全部样式 + 全部 JavaScript + 页面骨架
├─ README.md
├─ .nojekyll
├─ preview/                      # README 预览截图
├─ content/
│  ├─ issues.json                # 刊物总索引：站点信息 + 各期内容
│  ├─ about.md                   # “关于”页正文
│  └─ issue-01/
│     ├─ cover.webp              # 封面
│     ├─ articles/               # 文章 Markdown
│     │  ├─ 01-meimingyi.md
│     │  └─ ...
│     ├─ plates/                 # 画作大图（WebP）
│     └─ thumbs/                 # 画作缩略图（WebP）
└─ downloads/
   └─ yuanshe-01.pdf             # 第一期 PDF 原刊
```

---

## 加入下一期

### 1. 建立这一期的文件夹

复制 `content/issue-01` 的结构，改名为 `content/issue-02`：

```text
content/issue-02/
├─ cover.webp
├─ articles/
├─ plates/
└─ thumbs/
```

封面建议使用 3:4 左右的竖图（当前封面是 1800×2348）；画作大图最长边建议 1600–1700 px，缩略图最长边 640 px。统一用 WebP，能显著减小仓库体积。

### 2. 写 Markdown

每篇文章一个文件，建议用 ASCII 文件名（例如 `01-some-title.md`），标题写在文件第一行：

```markdown
# 文章标题

第一段正文。段落之间空一行。

## 第一章

章节正文……

## 第二章

章节正文……
```

- 第一个 `#` 是文章标题，阅读页会跳过它；真正显示在纸页上的标题来自 `issues.json`。
- `##` 会被识别为“章”，并自动生成可折叠的目录。
- `###` 会被识别为小节，缩进显示在目录里。
- 有 `##` 的文章，`chapters` 字段必须等于 `##` 的数量（否则阅读页不会给出目录）。

### 3. 在 `content/issues.json` 里追加一期

`issues` 是一个数组。把新的一期追加到数组末尾即可；站点会按 `number` 从大到小显示（数字大的为最新一期），不需要手动排序。

下面是一份可以直接改的模板（注意：JSON 不允许注释，复制时把 `...` 换成真实内容）：

```json
{
  "id": "02",
  "number": 2,
  "label": "第二期",
  "title": "副标题或本期题名",
  "date": "2027-06-01",
  "dateLabel": "2027 年 6 月",
  "cover": "content/issue-02/cover.webp",
  "coverAlt": "第二期封面",
  "coverW": 1800,
  "coverH": 2348,
  "tagline": "一句话介绍这一期。",
  "description": "两三句话的卷首说明，会出现在首页和本期页。",
  "editor": "欧阳狮子",
  "coverArtist": "画师名",
  "contact": "1458643298@qq.com",
  "group": "1135053678",
  "pages": 48,
  "pdf": "downloads/yuanshe-02.pdf",
  "credits": [
    { "label": "主编", "value": "欧阳狮子" },
    { "label": "封面绘制", "value": "画师名" },
    { "label": "联系方式", "value": "1458643298@qq.com" },
    { "label": "交流群", "value": "1135053678" },
    { "label": "发刊时间", "value": "2027 年 6 月" }
  ],
  "articles": [
    {
      "id": "example-article",
      "no": "01",
      "title": "文章标题",
      "author": "作者",
      "authorContact": "QQ 123456789",
      "category": "小说",
      "page": 4,
      "chapters": 2,
      "chars": 3500,
      "minutes": 9,
      "file": "content/issue-02/articles/01-example-article.md",
      "summary": "一句话摘要，显示在目录卡片上。"
    }
  ],
  "gallery": {
    "intro": "这一期画册的简短说明。",
    "items": [
      {
        "no": "01",
        "title": "作品名",
        "artist": "画师名",
        "page": 5,
        "src": "content/issue-02/plates/01.webp",
        "thumb": "content/issue-02/thumbs/01.webp",
        "w": 1280,
        "h": 960
      }
    ]
  }
}
```

如果新一期没有 PDF，可以删除 `pdf` 字段，本期页会自动隐藏下载入口。没有画册也可以把 `gallery.items` 留空数组。

### 4. 更新站点信息（可选）

`issues.json` 顶部的 `site` 控制首页大标题下的文案、页脚联系方式和“关于”页的联系入口：

```json
"site": {
  "title": "原设",
  "latin": "ORIGINAL CHARACTER",
  "tagline": "在纸页之间，遇见尚未被命名的人。",
  "description": "……",
  "editor": "欧阳狮子",
  "email": "1458643298@qq.com",
  "group": "1135053678",
  "started": "2026"
}
```

### 5. 本地检查

```bash
python -m http.server 8000
```

依次打开首页、本期页、每一篇文章、相册，确认：

- 文章目录数量与 `##` 一致；
- 点击目录能跳到对应章节；
- 相册大图和缩略图都能加载；
- 手机宽度下页面没有横向滚动；
- 阅读几屏后，回到首页会出现“继续阅读”。

---

## 字段说明

### `site`

| 字段 | 说明 |
| --- | --- |
| `title` / `latin` | 站点名与英文名（保留字段；页眉与封面上的“原设”品牌固定） |
| `tagline` | 首页主标语 |
| `description` | 首页默认描述 |
| `editor` / `email` / `group` | 编辑署名与联系方式；`email` / `group` 会用于页脚与“关于”页 |
| `started` | 创刊年份，仅作记录 |

### 每一期 `issue`

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `id` | 是 | URL 用，建议纯数字或短英文，如 `02` |
| `number` | 是 | 期号数字，决定“最新一期” |
| `label` | 是 | 如“第一期” |
| `title` | 是 | 如“创刊号” |
| `date` / `dateLabel` | 是 | ISO 日期与显示用日期 |
| `cover` / `coverAlt` / `coverW` / `coverH` | 是 | 封面图及尺寸 |
| `tagline` / `description` | 建议 | 首页和本期页文案 |
| `editor` / `coverArtist` | 是 | 封面左下角与版本记录 |
| `contact` / `group` | 建议 | 版本记录 |
| `pages` | 建议 | 纸刊页数 |
| `pdf` | 可选 | PDF 原刊路径 |
| `credits` | 建议 | `label`/`value` 数组，显示在版本记录 |
| `articles` | 是 | 文章数组 |
| `gallery` | 建议 | `intro` + `items` |

### 文章 `article`

| 字段 | 说明 |
| --- | --- |
| `id` | URL 用，建议 ASCII |
| `no` | 目录里显示的篇号，如 `01` |
| `title` / `author` | 标题与署名 |
| `authorContact` | 显示在文末作者卡，可留空 |
| `category` | 人物志 / 小说 / 设定 / 历史…… |
| `page` | 纸刊起始页，显示为 `P.04` |
| `chapters` | `##` 数量；没有分章写 `0` |
| `chars` | 非空白字符数，用于估算 |
| `minutes` | 阅读分钟数，建议 `Math.ceil(chars / 380)` |
| `file` | Markdown 路径，相对站点根目录 |
| `summary` | 一句话摘要，显示在篇目列表 |

### 画作 `gallery.items`

| 字段 | 说明 |
| --- | --- |
| `no` | 画册编号，如 `01` |
| `title` / `artist` | 作品名与作者 |
| `page` | 纸刊页码 |
| `src` / `thumb` | 大图与缩略图路径 |
| `w` / `h` | 大图像素尺寸，用于避免加载时跳动 |

---

## Markdown 支持范围

阅读页使用内置的小型 Markdown 解析器，不依赖第三方库。支持：

- `#` 到 `######` 标题（`#` 为文章标题，不重复渲染；`##` 会进入目录）
- 空行分隔的段落
- `**加粗**`、`*斜体*`、`~~删除线~~`
- `>` 引用（也可用来排歌词、诗）
- `-` / `1.` 列表
- `![说明](图片路径 "可选标题")` 图片
- `[文字](链接)` 链接
- `---` 分隔线
- ``` 代码块
- 行内 `` `代码` ``

不支持表格、脚注和原始 HTML。文章里的相对图片路径会相对 Markdown 文件解析。

> 注意：正文中的单行换行会被当作同一段（与中文排版一致）。如果确实需要硬换行，在行尾留两个空格。

---

## 阅读状态与 localStorage

所有运行数据都在内存中的 `state` 对象里，用户操作后写入：

```js
localStorage['yuanshe.state.v1']
```

持久化的内容：

- `progress`：每篇文章的阅读百分比与滚动位置
- `lastRead`：最近一次阅读，用于首页“继续阅读”
- `bookmarks`：收藏的篇目
- `tocCollapsed`：文章目录是否收起
- `reader.layout`：`page`（书页单栏）或 `columns`（纸刊双栏）
- `reader.scale`：字号缩放（85%–125%）

清空本机的阅读记录：

```js
localStorage.removeItem('yuanshe.state.v1');
location.reload();
```

这些数据不会上传到任何服务器；换浏览器或换设备后是空的。

---

## 设计与实现备注

- 纸页比例参考 188 × 273 mm 的纸刊，正文使用系统宋体，标题使用仿宋/楷体回退。
- 文章页的“纸刊双栏”是可选版式；长文默认使用单栏书页，阅读顺序更自然。
- 画册图片默认懒加载，首页与本期页各四幅预览除外，首屏不会一次加载整本画册。
- 照片/画作灯箱支持键盘 `←` `→` `Esc`，移动端支持左右滑动。
- 打印样式会把文章排成双栏，隐藏导航、目录和页脚，适合直接打印或导出 PDF。
- 页面没有构建步骤。修改 `index.html`、Markdown 或 `issues.json` 后刷新即可；部署时只要把静态文件推上去。

---

## 版权

《原设》第一期文章与画作的版权归各位原作者所有，未经许可请勿转载。

站点代码可自由用于《原设》系列的后续期数与同人编辑工作；如果大幅修改，建议在 README 中保留原编辑室署名。

---

## 第一期参与名单

- 主编：欧阳狮子
- 封面绘制：静静
- 文章：唐小山、Ender里特莫、欧阳狮子、苯球、小丹丹、Lora Sasrita、色即是空
- 画作：顶级过肺王、Gogh、小丹丹、阿洛、Ender里特莫、苦楚、雾切兰、TPMR59、迪叻曼钦娜 Drếmyessa Tinhnõi
