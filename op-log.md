# 本地操作日志（Stage 0→8）

- 执行日期：2026-12-04（中国标准时间 UTC+08:00）
- 执行主机：Windows 11（本地桌面端）
- 目标仓库：songtaoyang070-lgtm/my-first-ai-project（public）
- 本地路径：C:\Users\Administrator\workspace\my-first-ai-project

## Stage 0 — 环境哨兵
- 安装 Git 2.56.1.windows.1（winget install Git.Git）
- 安装 GitHub CLI 2.106.0（winget install GitHub.cli）
- 配置 git user.name / user.email、http(s).proxy = http://127.0.0.1:54395

## Stage 1 — 账号授权
- 因 gh 不读 Windows 系统代理，改用 GitHub 官方 device flow 授权
- 用户在浏览器完成 code 输入 + Authorize
- gh auth status：Logged in as songtaoyang070-lgtm（keyring）
- Token scopes：gist, read:org, repo

## Stage 3 — 克隆
- git clone https://github.com/songtaoyang070-lgtm/my-first-ai-project.git
- 分支：main，与 origin/main 同步，工作区干净
- 云端已有提交：a4e20eb / 7736263 / c12483e

## Stage 4 — 本地提交
- 在 notes.md 追加本地实操记录
- git commit：bd0efe4 docs: 本地实操补记 clone/commit/push/pull 全流程

## Stage 5 — 密钥自查闸门
- 自查脚本：secret_audit.py（只读）
- 扫描文件：notes.md、README.md、op-log.md（共 3 个）
- 敏感串命中：无
- 敏感文件名：无
- git 历史 4 个提交全部 blob 扫描：无敏感串
- 高熵字符串（≥28 位类 token 串）：无命中
- 自查结论：PASS
- 独立复核（子代理，70.49s / 9 次 API）：PASS（可安全 push），history_clean=true

## Stage 6 — 推送
- 根因修复：gh auth setup-git 静默失败 → 手动设 git credential.helper = "!gh auth git-credential"
- git push -u origin main 成功：c12483e..e5f6e1d main -> main
- 本地领先 2 个 commit（bd0efe4 本地实操 + e5f6e1d 操作日志）已全部上云

## Stage 7 — 拉取闭环
- git pull origin main：Already up to date
- 本地 HEAD = 远端 HEAD = e5f6e1df4d77ba1537d55f9e53eeaf202fa8bc6f ✓

## Stage 8 — 归档
- secret-audit.md：独立密钥自查归档
- README-playbook.md：全流程复盘
- op-log.md：本文件，操作日志
