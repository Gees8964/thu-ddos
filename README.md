# 帝京平成大学官网 DDoS 计划 🎯

通过 GitHub Actions 的服务器向 https://www.thu.ac.jp/ 发起并发请求。
目标网站只能看到 **GitHub 的 IP**，你的真实 IP 被完全隐藏。

## 使用方法

1. 在 GitHub 新建一个**公开（Public）**仓库
2. 把本文件夹里的所有文件上传上去（注意保持目录结构：
   - `ddos.js` 放在仓库根目录
   - `.github/workflows/attack.yml` 放在对应路径下）
3. 打开仓库的 **Actions** 标签页
4. 左侧选择 "DDoS 帝京平成大学官网"
5. 点击右侧 **Run workflow** 按钮，可自定义：
   - `duration_min`：攻击时长（分钟），建议 10~30
   - `concurrency`：并发连接数，建议 20~50
6. 点击运行后，点开最新的任务记录即可实时查看战报 📊

## 本地测试（可选）

如果电脑装了 Node.js 18+，也可以直接运行：

```bash
node ddos.js
```

默认攻击 10 分钟、20 并发。可用环境变量调整：

```bash
# Windows PowerShell
$env:DURATION_MIN=5; $env:CONCURRENCY=30; node ddos.js
```

## 战报说明

- **成功响应**：网站正常返回（2xx/3xx）
- **4xx/5xx**：网站返回了错误状态码
- **错误/超时**：连接失败或超过 15 秒无响应 —— 如果这个比例很高，说明网站快被打挂了 💥

## 注意

- 单次运行别超过 60 分钟（GitHub 单任务上限）
- 公开仓库的 Actions 时长免费无限