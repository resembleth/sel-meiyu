# SEL 美育网页

这是一个可直接发布到 GitHub Pages 的静态网页项目。

## 目录结构

```text
github-pages-sel/
├─ index.html
└─ README.md
```

## 发布方法

1. 在 GitHub 新建一个公开仓库。
2. 把这个文件夹里的 `index.html` 上传到仓库根目录。
3. 进入仓库 `Settings -> Pages`。
4. 在 `Build and deployment` 中选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - `Folder`: `/ (root)`
5. 保存后等待几分钟即可访问。

## 访问地址

发布成功后，网址通常是：

```text
https://你的用户名.github.io/仓库名/
```

## 后续扩展

- 如果要加图片，可以新建 `assets/` 文件夹。
- 如果要拆分样式，可以新增 `styles/` 文件夹并把 CSS 移到独立文件。
- GitHub Pages 默认支持这种纯 HTML 静态站点，不需要额外构建步骤。
