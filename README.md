# 张新民框架财务分析报告静态页

这是一个独立的 GitHub Pages 静态前端包，用来展示基于张新民教授财务分析思路的研究报告正文。当前已内置《九只个股张新民框架财报分析报告》，没有改动原来的前端项目，也不依赖 Vite、React 或构建步骤。

## 文件

- `index.html`：单文件静态页面，包含样式、正文渲染逻辑和当前报告正文。
- `.nojekyll`：关闭 GitHub Pages 的 Jekyll 处理。
- `README.md`：上传和编辑说明。

## 如何继续修改正文

1. 打开 `index.html`。
2. 搜索 `PASTE_START`。
3. 修改 `PASTE_START` 和 `PASTE_END` 之间的报告正文。
4. 如需整篇替换，直接粘贴新的完整研究报告文字。
5. 保存后直接打开 `index.html` 预览。

正文支持常见 Markdown 写法：

```markdown
# 报告标题
## 一、研究对象与分析口径
### 1. 会计质量闸门
- 要点一
- 要点二
> 核心结论摘录
```

如果你的报告来自 Word，也可以直接粘贴普通段落；页面会自动按空行分段。

## GitHub Pages 配置

1. 新建一个 GitHub 仓库。
2. 将本目录里的 `index.html`、`.nojekyll`、`README.md` 上传到仓库根目录。
3. 打开仓库 `Settings`。
4. 进入 `Pages`。
5. `Source` 选择 `Deploy from a branch`。
6. `Branch` 选择 `main`，目录选择 `/root`。
7. 保存后等待 GitHub Pages 构建完成。

## 本地预览

直接双击 `index.html` 即可打开。这个页面不需要本地服务器。

如需模拟 GitHub Pages 的访问方式，也可以在本目录运行：

```powershell
python -m http.server 8765
```

然后打开：

```text
http://127.0.0.1:8765/
```

## 边界

页面只负责静态展示研究文字，不内置投资建议、自动评分或外部数据抓取。最终结论和风险提示以你粘贴的研究报告正文为准。

## 移动端展示

移动端默认折叠章节导航，只保留阅读进度和当前章节；点击“展开目录”后可查看完整目录。长表格会在表格区域内横向滚动，不会撑破页面。
