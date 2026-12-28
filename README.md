# JaaS 会议链接本地生成器

纯本地运行的 Jitsi/JaaS 会议链接生成工具。打开 HTML 即可生成带 JWT 门票的主持人链接、参会者短链接和二维码，私钥只保存在本地。

# 1. 修改代码配置

用文本编辑器打开 `index.html`（Mac 的文本编辑需先按 `Shift + Command + T` 切换为纯文本），拉到页面的 `<script>` 区域，找到：

```javascript
const MY_APP_ID = "在这里粘贴你的AppID";
const MY_KID = "在这里粘贴你的KeyID";
const MY_PRIVATE_KEY = `在这里粘贴你的私钥内容`;
```

替换为你在 JaaS的后台「API keys」里的信息，打开网站后台：https://jaas.8x8.vc
```
· MY_APP_ID：填写成以 vpaas-magic-cookie- 开头的 AppID（举例：vpaas-magic-cookie-2dd95ef9d6cb4574afe2f23288888888）

· MY_KID：填写成带斜杠/的完整 Key ID（举例：vpaas-magic-cookie-2dd95ef9d6cb4574afe2f23288888888/88b0cb）

· MY_PRIVATE_KEY：下载的私钥文件全文，必须保留 -----BEGIN PRIVATE KEY----- 和 -----END PRIVATE KEY-----（生成的私钥文件保存在本地，然后后缀改成txt格式打开，把所有内容复制黏贴到这个私钥内容里面，注意要保留 -----BEGIN PRIVATE KEY----- 和 -----END PRIVATE KEY-----的内容完整复制过来）
```
保存后双击 index.html 用浏览器打开。

# 2. 日常使用

1. 打开页面，会自动生成一个随机房间名（也可手动修改）
2. 填写你的名字、门票有效时长（默认 24 小时）
3. 按需勾选选项后点击 一键生成双链接
4. 复制生成的链接：1️⃣主持人专属链接：你自己用，必须先进入房间；2️⃣参会者邀请链接：发群里或生成二维码给听众
5. 正确顺序：主持人先点长链接进会 → 再发参会者短链接/二维码

# 3. 常用修改

### 1. 改默认名字
找到：
```html
<input type="text" id="userName" value="主持人">
```
改 value 即可。

### 2. 改默认有效时长
找到：
```html
<input type="number" id="durationInput" value="24" min="0.1" step="0.1">
```
改 value="24"，单位是小时，支持小数。

### 3. 改参会者默认静音
默认已勾选“参会者默认静音闭视频”。如果不想要，取消勾选，或把：
```html
<input type="checkbox" id="optMute" checked>
```
中的 checked 删掉。

### 4. 离线使用
下载这两个文件和index.html放在同一目录（1️⃣jsrsasign-all-min.js2️⃣qrcode.min.js），然后勾选页面里的 强制使用本地库 (断网可用)。

# 4. 注意事项

· 私钥不要公开：不要把填好真实私钥的 HTML 上传到公开仓库或网站

· 主持人先进会：参会者短链接没有 JWT，需主持人先进房开门

· 不稳定选项：页面中带红字提示的选项在部分客户端可能不生效

· 有效期：JWT 过期后，主持人需重新生成链接；参会者短链接本身不过期
