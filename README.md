# 订单转换运营看板

## 项目结构

- `index.html`：本机管理页面，可连接网易企业邮箱并扫描通知邮件。
- `server.py`：只在本机运行的扫描服务。邮箱授权码通过表单临时提交，不写入项目文件。
- `data/dashboard.json`：本机扫描数据集，已加入 Git 忽略规则，不应上传。
- `docs/`：GitHub Pages 静态托管页面与公开数据集。

## 本机运行

在项目目录运行：

```powershell
python server.py
```

然后打开 `http://127.0.0.1:8765/`。扫描后数据保存在 `data/dashboard.json`。

## GitHub Pages

GitHub 仓库的 Pages 发布目录应设置为 `docs/`。访问者只加载静态看板和 `docs/data/dashboard.json`，不会连接邮箱。

当前公开数据文件为空。后续应由本机管理端把经过清理的汇总数据发布到 `docs/data/dashboard.json`。不要复制 `data/dashboard.json` 到公开目录；本机记录包含用于去重的邮件标识和原始主题。

公开页面无访问登录。发布到 `docs/data/dashboard.json` 的内容可被访问该页面的人读取。
