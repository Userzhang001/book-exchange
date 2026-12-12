# 书香流转 · 校园二手书交易平台

课程作品：网站规划与设计的配套页面源码。共 7 个页面，三层结构。

## 页面结构

- `index.html` 首页（一级）
  - `list.html` 书籍列表页（二级）
    - `detail.html` 书籍详情页（三级）
  - `publish.html` 发布书籍页（二级）
    - `success.html` 发布成功页（三级）
  - `category.html` 分类浏览页（二级）
  - `about.html` 关于 / 交易须知页（二级）

## 本地预览

用浏览器直接打开 `index.html` 即可，页面之间通过相对链接跳转。

## 发布到 GitHub Pages

```bash
git init
git add .
git commit -m "init: 书香流转 校园二手书交易平台"
git branch -M main
git remote add origin https://github.com/Userzhang001/book-exchange.git
git push -u origin main
```

推送后在仓库 Settings → Pages 中选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，稍等一两分钟即可访问：

https://Userzhang001.github.io/book-exchange/

## 素材说明

- `assets/images`：网站 Logo、首页横幅背景图、封面占位
- `assets/icons`：搜索、分类、联系、发布 4 枚功能图标
- `assets/data`：`books.json` 书籍数据（书名、价格、成色、学院等字段）
- `assets/text`：网站简介、推荐文案等文字素材
- `assets/css`：全站样式，含响应式媒体查询
