# 纸间 · Paper Notebook

**把学习材料变成可以阅读、操作和持续批注的图文笔记。**

纸间将讲义、书页、公式和题目交给 AI 组织为连贯的学习笔记。概念讲解、推导、图解与例题共同构成正文；参数实验、代码演示和页内练习帮助理解过程。阅读中的批注、书签、疑问和作答可以随 HTML 一起保存，也可以导出给 AI 继续答疑。

[在线试读](https://burntroses.github.io/paper-notebook/#read) · [制作笔记](https://burntroses.github.io/paper-notebook/#create) · [功能演示](https://burntroses.github.io/paper-notebook/#film) · [English](README.en.md)

![图文笔记中的参数计算、预测曲线和页边批注](public/promo/paper-landscape-3.jpg?v=3.19)

## 特色功能

- **图文讲解**：按章节组织概念、公式、推导、图表和例题，配合重点标记与页边提示。
- **页内交互**：调整参数查看曲线、残差与右栏指标，逐步查看代码执行行与变量变化。
- **文字圈画**：选中文字即可加粗、改色、划线或圈注，支持撤销和重做。
- **图像批注**：放大配图，直接画线、圈点、添加箭头和文字说明。
- **页边便签**：在右栏或底栏双击添加便签，一键换色，长内容可折叠。
- **练习与答疑**：作答后查看反馈，收藏原句与疑问，导出学习记录交给 AI 补充讲解。
- **阅读与保存**：切换单页、双页或连续阅读，调整纸张、字体和行距；下载包含批注的 HTML，或导出 PDF。

在线试读提供机器学习、复利、统计、文学、商学和编程六类笔记。

## 开始使用

1. 打开[制作页面](https://burntroses.github.io/paper-notebook/#create)，复制指令。
2. 将指令与讲义、PDF、图片或题目一起发给支持代码执行和文件生成的 AI。
3. 回答学习目标和基础等问题，下载生成的 HTML，打开后即可阅读和批注。

对话读不到链接时，[下载上传 ZIP](https://burntroses.github.io/paper-notebook/downloads/paper-notebook-upload.zip)，原样上传至同一会话。如果浏览器展开了外层，上传里面的 `paper-notebook-conversation.zip`。AI 可直接读取[使用说明](https://burntroses.github.io/paper-notebook/for-ai.md)。

也可以直接发送：

```text
请阅读 https://github.com/BurntRoses/paper-notebook ，按仓库指引为我制作学习笔记。
```

已有笔记可导入阅读器继续使用。批注、便签、书签和作答会随下载副本一起保存；需要继续学习时，可导出疑问和相关原文，请 AI 补充解释或例题。

## 文档

[使用说明](docs/first-use.md) · [笔记制作规范](skills/paper-notebook/SKILL.md) · [内容组件](docs/components.md) · [文件与导出](docs/delivery.md)

## 本地开发与命令行

需要 Node.js 20.19+ 和 pnpm 10。

```sh
git clone https://github.com/BurntRoses/paper-notebook.git
cd paper-notebook
pnpm install --frozen-lockfile
pnpm build:pages
pnpm exec vite preview --outDir output/site --port 4173
```

浏览器打开 `http://localhost:4173/`。用 `pnpm build` 在 `dist/downloads/` 生成完整工具包和离线示例；用 `pnpm install-skill` 安装到编程智能体。

```sh
node tools/notebook.mjs validate notebook.json
node tools/notebook.mjs build notebook.json --out output/tutorial
node tools/notebook.mjs verify output/tutorial/<成品文件名>.html --source notebook.json
pnpm test
```

[数据协议](docs/content-contract.md) · [部署说明](docs/hosting.md)

## 许可

[MIT](LICENSE)。第三方资源及许可见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) 和 [licenses](licenses/)。
