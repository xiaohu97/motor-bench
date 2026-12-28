# 永久二维码跳转页（GitHub Pages 3 分钟部署指南）

把本目录下的 `index.html` 放到 GitHub Pages 后，你会得到一个**永久不变的网址**（例如 `https://你的用户名.github.io/motor-bench/`）。  
将该网址印成二维码贴在设备上后，**无论以后换哪台电脑、局域网 IP 怎么变、甚至以后迁移到云服务器，都不用重打二维码**——只需在 GitHub 网页上花 10 秒改一行目标地址即可。

---

## 一、首次部署（3 分钟，只需操作一次）

1. 登录 GitHub，点击右上角 **「+」→ New repository** 新建一个仓库：
   - **Repository name**：例如 `motor-bench`（简短好记，二维码更稀疏易扫）
   - 可见性选择 **Public**（GitHub 免费账号的 Pages 需要公开仓库；此页面不含任何密码或业务数据，仅做跳转）
2. 进入新建的仓库，点击 **Add file → Upload files**，把本文件夹里的 `index.html` 拖进去上传并点击 **Commit changes**。
3. 在仓库页面点开 `index.html` → 点击右上角 **铅笔图标（Edit）**，把第 134 行的 `targetUrl` 改成你运行 `start_portal.bat` 时窗口显示的局域网地址，例如：
   ```js
   targetUrl: "http://192.168.1.88:8765",
   ```
   然后点击 **Commit changes** 保存。
4. 点击仓库顶部的 **Settings → Pages**：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main`（或 `master`），目录选 `/ (root)`，点 **Save**。
5. 等待约 30~60 秒刷新页面，上方会出现你的**永久地址**：
   `https://<你的GitHub用户名>.github.io/motor-bench/`

---

## 二、把永久地址保存进预约平台并打印贴纸

1. 打开预约平台，点击右上角 **「管理」** 登录管理员模式（默认口令 `admin123`）。
2. 在 **「基础策略 → 永久扫码入口链接」** 中粘贴你的 GitHub Pages 永久地址，点击 **「保存全部设置」**。
3. 点击右上角 **「贴码」**，此时默认生成的就是**永久二维码**，点击 **「打印设备贴纸」** 贴在测试台上即可！

---

## 三、以后迁移电脑 / 换 IP / 迁云服务器时怎么办？

1. 手机或电脑打开 GitHub 上该仓库的 `index.html`，点铅笔图标编辑。
2. 只修改 `targetUrl: "新地址"` 这一行（不管是新的 `http://192.168.x.x:8765` 还是未来的 `https://xxx.com`）。
3. 点击 **Commit changes**，约 30 秒生效。**贴在设备上的二维码完全不用换！**
