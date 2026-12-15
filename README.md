# 光影小站

一个放照片的静态网页，只用了 HTML 和 CSS，没有 JavaScript。

## 怎么看

直接双击 `index.html`，或者用浏览器打开它就行，不需要服务器。

也可以放到自己的本地服务器里看：

```
python -m http.server 8000
```

然后访问 http://localhost:8000/

## 页面

- index.html 首页
- photo.html 相册
- detail.html 一张照片的详情
- about.html 关于
- contact.html 留言

## 说明

- 照片是从网上找的免费素材，只用于课程作业；
- 留言表单只是演示，提交后浏览器会带着参数刷新本页，不会真的发送；
- 图片都在 `images/` 文件夹，视频和封面在 `media/` 文件夹。
