- [需求描述](spec)

### 部署

暂时手动来做吧：

```
npm run build
scp -r public/ haoqicat.com
# haoqicat server
cd sites/book
rm -rf *
mv public/* .
rm -rf public
```

### 选材

基本单元是**书**，所以不是每一节的内容都瞄准解决方案了，那个是好多视频和好奇猫的事。

- 所有的书都单独托管到一个仓库中。
- 本项目中负责同步这些书进来。
- 整理成统一格式
- 方便搜索

### 更新策略

- 采用 wikipedia 思路，可以删除内容，不留垃圾在人间

### 书稿格式

- 书稿目录下不能有除了书稿外的任何 .md 文件，包括 index.md 和 README.md
- 每本书稿都有一个 README.md 文件，里面写书名和本书中心句
- 基本格式保证跟 haoqicat 课程一致，也就是标题分割制度
- 一节有一个大标题 h1
- 文章开头是本节中心句
- 下面用二级标题隔离开（不要向 haoqicat 一样用三级标题）
- 最后一个二级标题是参考资料
- 每一节都要是知识点，不能是教程，教程性内容放到 haoqicat

### 书籍

- https://github.com/haoqicat/go-responsive
- https://github.com/happypeter/gitbeijing
- https://github.com/haoqicat/tealeaf-http
- https://github.com/happypeter/js-monkey