这里是 `SJTUThesis` 的辅助说明文档，主要用于 FAQ(Frequently Asked Question) 或者是其他一些对写论文有帮助的说明。

## 安装说明

### [本地安装使用说明](https://github.com/weijianwen/SJTUThesis/wiki/%E6%9C%AC%E5%9C%B0%E5%AE%89%E8%A3%85%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

### [在线编译使用说明](https://github.com/weijianwen/SJTUThesis/wiki/%E5%9C%A8%E7%BA%BF%E7%BC%96%E8%AF%91%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

## 相关问题与建议

### babun 相关问题

- 设置默认路径使得打开 babun 即进入论文所在目录 - [#96 babun默认路径](https://github.com/weijianwen/SJTUThesis/issues/96)

### XeTeX 中插图建议

- 优先使用 PDF/png - [#82 插入EPS图片导致编译错误(ghostscript)](https://github.com/weijianwen/SJTUThesis/issues/82)

### 本科毕业设计内封面替换简单方法

- 首先使用官方的封面模板（“毕业设计内封面.docx”），修改并另存为pdf。
- 将`sjtuthesis.cls`中`% “绘制”SJTU中文标题页`下面的`\cleardoublepage`之间的内容注释，并新增命令`\includepdf{path-to-cover-pdf}`，编译即可。