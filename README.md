# hello-workbuddy

一个用 WorkBuddy 从零建起来的 GitHub 仓库，用来跑通「写代码 → 提 PR」这条主线。

## 仓库信息

| 项目 | 内容 |
| --- | --- |
| 仓库 | `yanguowei-1266/hello-workbuddy` |
| 可见性 | Public（任何人可看） |
| 主分支 | `main` |

## 这次做了什么

- [x] 新建仓库
- [x] 在 `main` 上写 README
- [ ] 从 `main` 切出分支 `feature/learning-notes`
- [ ] 在分支上补充学习笔记
- [ ] 向 `main` 发起 Pull Request

## PR 是什么

Pull Request（简称 PR）= 「我改了点东西，请你过目，同意就合并」。

流程只有四步：

1. **开分支**：从 `main` 切一条自己的支线，改动都在支线上，`main` 保持干净。
2. **写文件、提交**：每次改动存成一次提交（commit），附带说明，将来能查账。
3. **发 PR**：告诉 GitHub「把 `feature/learning-notes` 合并进 `main`」，并写清改了什么。
4. **合并**：确认无误后点 Merge，`main` 上就有了这次改动。

为什么要这么绕？因为团队里人人都在同一条 `main` 上写代码，谁先合谁后合全靠抢。
开了分支再走 PR，改动就有了独立的存放位置和评审关卡，`main` 永远是可以直接用的状态。
