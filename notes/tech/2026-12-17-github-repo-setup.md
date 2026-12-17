# 从零建 GitHub 仓库：一次权限排查实战

- **日期**：2026-12-17
- **来源**：自己动手踩坑的完整记录
- **标签**：`#GitHub` `#权限` `#排错` `#PDCA`

## 背景 / 要解决的问题

账户是全新的（0 个仓库），目标：建一个公开仓库放学习笔记。过程中连续撞上三类 403，最后才发现不是同一个原因。这篇记录完整的排查链路和背后的判断逻辑。

## 核心结论

> 遇到「403 / Permission denied」不要急着重试，先分清是**凭证类型、权限范围、还是网络通道**的问题——三者症状一样，解法完全不同。

## 详细说明

### 遇到的问题链路

| 阶段 | 现象 | 真正原因 |
| --- | --- | --- |
| 用连接器的集成凭证建仓库 | `403 Resource not accessible by integration` | 应用凭证没有「创建仓库」的账户级权限，重授权也没用 |
| 用 Fine-grained PAT 建仓库 | `403 Resource not accessible by personal access token` | 默认只有 Metadata 读权限，没勾 Administration |
| 仓库建好后用 git push | `403 Permission denied` | PAT 没勾 Contents: Read and write |
| git push 报 SSL 握手失败 | `schannel: failed to receive handshake` | 当前环境 `github.com` 主站时断时续，git 走的是主站 |
| 改用 Contents API | HTTP 201 成功 | API 走 `api.github.com`，稳定可达 |

### 关键排查动作

1. **先验证凭证有效性**：`GET /user` 返回 200 → 凭证有效，问题在权限范围而非失效。
2. **看权限头**：`x-accepted-github-permissions` 显示 `metadata=read` → 说明令牌只有元数据读权限。
3. **分别测试网络**：`curl https://api.github.com` 通、`curl https://github.com` 不通 → 定位到 git push 的通道问题。
4. **最小权限探测**：用一个 `_probe.txt` 做 PUT 测试，成功后再推正式内容，避免白跑。

### 最终解法

- 仓库改为**网页手动创建**（绕开不能建库的凭证）
- 新建 Fine-grained PAT：Resource owner 选自己 → Only select repositories 勾选目标仓库 → Add permissions → **Contents: Read and write**
- 推送走 **Contents API**（`PUT /repos/{owner}/{repo}/contents/{path}`），逐文件提交，绕开不稳定的 git 通道

### 命令片段

```bash
# PUT 单文件（content 为 base64）
curl -X PUT \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/{owner}/{repo}/contents/{path} \
  -d '{"message":"add file","content":"<base64>","branch":"main"}'
```

## 我的思考 / 行动项

- **PDCA 闭环**：Plan（建库+初始化）→ Do（脚手架完成、建库受阻）→ Check（区分凭证/权限/网络三类问题）→ Act（换通道+补权限）→ 复盘成文。
- **第一性原理**：目标只是「把文件放进仓库」，git push 只是手段之一。当手段受阻，回到目标本身找替代路径（Contents API）。
- 以后建库先确认凭证权限矩阵，别默认「连上了=什么都能做」。
- 用完的 PAT 及时 Revoke，本地令牌文件及时删除。

## 参考

- GitHub REST API — Create or update file contents
- GitHub Docs — Managing your personal access tokens
