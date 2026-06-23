# 无锡本地组局小程序 Demo - 微信 H5 部署版

这是一个静态 H5 页面包，可部署到任意支持 HTTPS 的静态托管服务。

## 微信里打开方式

微信聊天里不能直接打开本地 HTML 文件，需要先部署成公网 HTTPS 链接。

推荐部署方式：

### 方式 1：Vercel
1. 新建一个项目
2. 上传本文件夹内容
3. 部署后获得 `https://xxx.vercel.app`
4. 把链接发到微信聊天即可打开

### 方式 2：Netlify
1. 打开 Netlify Drop
2. 把整个文件夹拖进去
3. 获得 HTTPS 链接
4. 发到微信聊天即可打开

### 方式 3：腾讯云 COS / 阿里云 OSS
1. 新建静态网站桶
2. 上传 `index.html` 和 `share-card.png`
3. 开启静态网站访问与 HTTPS
4. 发 HTTPS 链接到微信

## 文件说明

- `index.html`：Demo 主页面
- `share-card.png`：微信/浏览器分享预览图
- `vercel.json`：Vercel 静态部署配置
