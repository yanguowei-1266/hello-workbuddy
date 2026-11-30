# 学习笔记：Git 与 GitHub 的四个核心概念

> 这份笔记提交在 `feature/learning-notes` 分支上，通过 Pull Request 合入 `main`。
> 记录的是第一次把「代码推到 GitHub」完整跑通时，最该记住的几件事。

## 一、仓库（Repository）

仓库 = 一个项目的全部家当：代码、说明文档、图片、以及全部历史记录。

本次创建的仓库是 `yanguowei-1266/hello-workbuddy`。

- **Public**：任何人拿到链接都能看。
- **Private**：只有自己和被邀请的协作者能看。

仓库刚建好的时候是**完全空的**——连文件都没有，连 `main` 分支都不存在。
必须先有一次提交，GitHub 才把它当成一个有分支、有历史的正常仓库。

## 二、分支（Branch）

分支 = 从主线复制出来的一条平行版本。

- `main`：主分支，放已经确认过的稳定内容。
- `feature/learning-notes`：这次专门用来放学习笔记的支线。

**关键点**：PR 的前提是「改动在别的分支上」。
如果直接在 `main` 上改，GitHub 就没有东西可以「合并」，PR 这套机制也就用不上了。

分支的代价几乎为零，多开几条不会让仓库变乱。

## 三、提交（Commit）

提交 = 一次有说明的改动记录，相当于给代码拍了一张快照。

好的提交说明会写清「改了什么」和「为什么改」。
半年后回头翻，只看说明就能知道当时做了什么，不必逐行读 diff。

## 四、Pull Request（PR）

PR = 把一条分支「申请」合并进另一条分支。

一个像样的 PR 有三块：

1. **标题**：一句话说清改了什么。
2. **说明**：为什么改、怎么改、动了哪些文件。
3. **评审人**：谁有资格拍板（个人仓库可以留空）。

审阅通过后点 Merge 才会真正合并。合并完，源分支通常可以删掉。

## 五、本次操作顺序（可照着复现）

1. 在 `main` 上写入 `README.md` → 仓库有了第一次提交，`main` 分支诞生。
2. 以 `main` 的 commit 为起点，创建分支 `feature/learning-notes`。
3. 在该分支上新增 `notes/learning-notes.md`。
4. 以 `main` 为 base、`feature/learning-notes` 为 head 发起 PR。
5. 在 GitHub 网页上看 diff，确认无误后合并。

## 六、踩过的坑

- **空仓库没有分支**：刚创建时 GitHub 返回 `409 Git Repository is empty`，因为 `main` 还不存在。先提交一次就好。
- **连接器只读**：内置的 GitHub 连接器用的是只读身份，能列仓库、能读文件，但一写就 `403 Resource not accessible by integration`。写操作必须靠个人访问令牌（PAT）授权。
- **DNS 被污染**：本机把 `github.com` 解析到了错误地址，网页要么打不开、要么显示无关内容。
  绕法是让浏览器用 `--host-resolver-rules` 强制走真实 IP，而 API 域名单独指到可用地址。
