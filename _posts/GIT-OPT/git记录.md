# git操作：
当存在多个提交的时候想要合并成一个提交操作：
## 案例：
![alt text](image.png)

方案一：新建分支，合并成一个 commit（推荐）
假设：
- 目标分支：starstor/master_v3.0.1_pr_a
- 当前开发分支：starstor/master_v3.0.1_pr_a_vault_bug
- 新建分支：starstor/master_v3.0.1_pr_a_vault_bug_squash
### 第一步：拉取最新代码

```
git fetch origin
git status
```
### 第二步：基于目标分支创建新分支
```
git switch -c starstor/master_v3.0.1_pr_a_vault_bug_squash \
  origin/starstor/master_v3.0.1_pr_a
```

### 第三步：将原开发分支的所有修改合并过来
执行：
```
git merge --squash \
  origin/starstor/master_v3.0.1_pr_a_vault_bug
```

git merge --squash 会把原开发分支相对于目标分支的修改汇总到暂存区，但不会自动生成 commit。

```
git commit -m "[BugFix] bugID 2818200 保电线程优化及相关问题修复"
```
这样就把原来 6 次提交的代码修改合并成了 1 个 commit。

注意：如果原分支与目标分支存在复杂的合并历史，merge --squash 可能需要处理冲突，并且应检查最终差异是否符合预期。


###  第四步：检查提交结果

```
git log --oneline \
  origin/starstor/master_v3.0.1_pr_a..HEAD
```
### 第五步：推送新分支
```
git push -u origin \
  starstor/master_v3.0.1_pr_a_vault_bug_squash
```