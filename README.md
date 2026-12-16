# Render 部署 relay-entry（单服务，0 预算）

## 前置
- 一个 GitHub 账号（Render 用 "Deploy from a git repository" 需要授权 GitHub）
- 一个 Render 账号（免费层 Free Web Service，无需绑卡）

## 步骤
1. 把本目录 `render-deploy/` 推到一个**你自己的** GitHub 仓库（新建 repo，例如 `my-relay-entry`）：
   ```bash
   cd render-deploy
   git init && git add . && git commit -m "relay entry"
   git remote add origin https://github.com/<你的用户名>/my-relay-entry.git
   git push -u origin main
   ```
2. Render 控制台 → New → Web Service → 选刚才的 repo：
   - Runtime: **Node**
   - Build Command: `npm install`
   - Start Command: `node index.js`
   - Plan: **Free**
3. Environment 里加一个变量（值从 `home-line.py relay-cfg` 生成的 `data/relay-lines.json` 复制全文，是**一整行 JSON 字符串**）：
   - Key: `LINES_JSON`
   - Value: `{"lines":{"lyhomeline01":{"uuid":"...","path":"/ws-lyhomeline01","ur_host":"...","ur_port":7155,"ur_token":"..."}}}`
4. 可选（推荐）：`SELFPROBE_MS=60000`（空闲时自探活，喂保活看门狗）。平台分配 `PORT`，不用手动设。
5. Create Web Service。等部署完成，记下 URL，如 `https://my-relay-entry.onrender.com`。

## 验证（部署后立刻做）
```bash
curl -s -o /dev/null -w "%{http_code}\n" https://my-relay-entry.onrender.com/    # 期望 200
```
再用手机客户端导入下面生成的订阅链接实测打开网页。

## 免费档注意
- Render 免费 Web Service 空闲 15 分钟会睡，首次访问有约 30-60 秒冷启动。`deploy/entry_patrol.py` 每 10 分钟探活可缓解（但要配合唤醒钩子）。
- 每条家宽线至少两个不同平台：第二个平台用同样步骤部署到另一家（Koyeb / Fly 免费档），把两个平台的域名都写进客户端订阅的 url-test 组。
