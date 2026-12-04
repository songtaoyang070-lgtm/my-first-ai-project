# GitHub Playbook 本地实操复盘

> clone / commit / push / pull 全流程在 Windows 本地跑通，与云端互为验证。

## 环境
- 主机：Windows 11
- Git：2.56.1.windows.1
- GitHub CLI：2.106.0
- 仓库：songtaoyang070-lgtm/my-first-ai-project（public）
- 本地路径：C:\Users\Administrator\workspace\my-first-ai-project

## 四步实操
| 步骤 | 命令 | 结果 |
|---|---|---|
| Clone | `git clone https://github.com/.../my-first-ai-project.git` | 成功，分支 main |
| Commit | `git add notes.md && git commit -m "..."` | bd0efe4 本地提交 |
| Push | `git push -u origin main` | c12483e..e5f6e1d 上云 |
| Pull | `git pull origin main` | Already up to date，HEAD 一致 |

## 踩坑与修复
1. **gh 不读 Windows 系统代理**：系统 IE 代理设为 127.0.0.1:54395（KKY 客户端），但 gh 直连超时。改用 GitHub device flow + Python 显式走代理完成授权。
2. **首次授权码过期**：9:37 生成、10:49 才处理，超过 15 分钟有效期；重新生成 `90F0-BBF9` 后授权成功。
3. **push 空等认证**：`gh auth setup-git` 静默失败，git 无 credential helper，push 挂起 130 秒。手动设 `git config --global credential.helper "!gh auth git-credential"` 后 push 秒成。
4. **终端工具差异**：本机 terminal 工具实际用 PowerShell（非 bash），复杂正则/带空格路径会被 Invoke-Expression 拦；改用 Python 脚本驱动规避。

## 安全
- Stage 5 密钥自查：主会话 + 独立子代理双复核，均 PASS。详见 secret-audit.md。

## 验收
- 本地 HEAD = 远端 HEAD = `e5f6e1d`
- 工作区干净，push/pull 双向同步验证完成
