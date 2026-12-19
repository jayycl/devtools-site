# 中文开发者工具站

一个纯静态的中文开发者工具站，所有工具都在浏览器本地运行，不登录、不上传数据。线上地址：https://821918.xyz/

## 工具列表

- [JSON 格式化](tools/json/)：格式化、压缩、校验 JSON
- [时间戳转换](tools/timestamp/)：Unix 时间戳与日期互转
- [Base64 编解码](tools/base64/)：文本 Base64 编码与解码
- [URL 编解码](tools/url/)：URL 编码与解码
- [二维码生成](tools/qrcode/)：文本转二维码图片
- [正则表达式测试](tools/regex/)：在线测试正则匹配
- [随机密码生成](tools/password/)：可配置长度与字符集
- [颜色转换](tools/color/)：HEX / RGB / HSL 互转
- [SHA256 哈希](tools/sha256/)：文本 SHA-256 计算
- [UUID 生成器](tools/uuid/)：批量生成 UUID v4

## 小游戏

- [2048](games/2048/)：滑动合并数字，最高分本地保存
- [扫雷](games/minesweeper/)：三档难度，计时与最佳成绩

## 特点

- 纯 HTML/CSS/JavaScript，无构建步骤，无后端
- 每个页面独立的标题、描述、canonical 与结构化数据（JSON-LD）
- 移动端适配，工具输入不离开浏览器

## 本地运行

任意静态服务器即可，例如：

```bash
python3 -m http.server 8000
```

然后打开 http://localhost:8000/

## 部署

把仓库内容放到任意静态托管（Nginx、GitHub Pages、Cloudflare Pages 等）的根目录即可。

## License

MIT
