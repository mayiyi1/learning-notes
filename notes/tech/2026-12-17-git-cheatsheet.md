# Git / GitHub 常用命令速查

- **日期**：2026-12-17
- **来源**：日常高频操作整理
- **标签**：`#Git` `#速查` `#命令行`

## 背景 / 要解决的问题

Git 命令多、参数杂，记不住很正常。这篇按**场景**组织最常用的命令，用到时直接查，不追求覆盖全部参数。

## 核心结论

> Git 的日常90%只需要十来个命令；关键是分清「工作区 → 暂存区 → 本地仓库 → 远程仓库」四个状态，命令不过是状态之间的搬运。

## 详细说明

### 一、起步与克隆

```bash
git init                      # 当前目录初始化仓库
git clone <url>               # 克隆远程仓库到本地
git clone <url> <目录名>       # 克隆到指定目录
```

### 二、日常改动循环

| 命令 | 作用 |
| --- | --- |
| `git status` | 查看当前改动状态 |
| `git diff` | 查看未暂存的改动 |
| `git add <file>` | 暂存指定文件 |
| `git add .` | 暂存所有改动 |
| `git commit -m "说明"` | 提交暂存区内容 |
| `git commit -am "说明"` | 跳过 add 直接提交（仅跟踪过的文件） |

### 三、分支

```bash
git branch                    # 列出本地分支
git branch <name>             # 新建分支
git checkout -b <name>        # 新建并切换分支
git switch <name>             # 切换分支（新版推荐）
git merge <name>              # 把 name 分支合并到当前分支
git branch -d <name>          # 删除已合并的分支
```

### 四、远程协作

```bash
git remote -v                           # 查看远程仓库地址
git remote add origin <url>             # 添加远程仓库
git push -u origin main                 # 首次推送并建立跟踪
git push                                # 后续推送
git pull                                # 拉取并合并远程改动
git fetch                               # 只拉取不合并
```

### 五、撤销与回退（高频且危险，慎操作）

```bash
git restore <file>            # 丢弃工作区的改动
git restore --staged <file>   # 把文件从暂存区移出
git reset --soft HEAD~1       # 撤销上次 commit，保留改动在暂存区
git reset --hard HEAD~1       # 彻底回退上次 commit（危险！改动全丢）
git revert <commit>           # 新建一个 commit 来撤销指定提交（安全，推荐）
git log --oneline             # 一行一条的简洁提交历史
```

### 六、实用技巧

```bash
git stash                     # 临时存档当前改动
git stash pop                 # 恢复最近一次存档
git log --graph --oneline     # 图形化查看提交历史
git config user.name "名字"   # 设置提交用户名
git config user.email "邮箱"  # 设置提交邮箱
```

### 令牌认证注意事项

在 CI 或脚本里用 HTTPS + token 推送时，令牌不要写进 `.git/config` 或命令行历史。可通过内存中的 header 临时传入：

```bash
AUTH_B64=$(printf 'x-access-token:%s' "$TOKEN" | base64 | tr -d '\n')
git -c "http.extraheader=AUTHORIZATION: basic $AUTH_B64" push origin main
```

## 我的思考 / 行动项

- `reset --hard` 和 `revert` 的区别要记牢：前者改写历史、危险；后者新增提交、安全。协作时优先 `revert`。
- 令牌用完及时清理，别 figure 在环境里。

## 参考

- Pro Git 中文版：https://git-scm.com/book/zh/v2
