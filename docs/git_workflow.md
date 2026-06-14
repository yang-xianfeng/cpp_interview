# Git Workflow

这个文档定义 `cpp_interview/` 项目的标准 Git 提交流程。

## 默认位置

- 工作空间：`~/cx_ws`
- 项目根目录：`~/cx_ws/cpp_interview`
- Git 目录：`~/cx_ws/cpp_interview/.git`
- 远端仓库：`origin -> git@github.com:yang-xianfeng/cpp_interview.git`

## 基本规则

- `cx_ws/` 只是工作空间，不是当前项目的 Git 根目录。
- `cpp_interview/` 是默认工作目录，也是 Git 命令默认执行位置。
- 每完成一个明确批次，就提交一次 Git。
- 一个明确批次可以只包含 `1` 个文件，只要这一轮改动已经形成完整主题，就不要继续累积到下一轮。
- 默认精确提交当前改动文件，避免把无关变更混进同一次提交。
- 提交信息必须描述本次真实改动。
- 远端认证可用时，提交后立即推送。

## 当前项目的提交 SOP

1. 明确当前批次边界，例如：`只改 00`、`只改入口文档`、`只改某一组笔记`。
2. 先看 `git diff`，确认没有把无关文件混进来。
3. 用精确文件列表执行 `git add`，不要默认全量提交。
4. 立即执行一次 `git commit`，不要把多个阶段累积到同一次提交。
5. 远端可用时再 `git push`。

## 标准命令

```bash
cd ~/cx_ws/cpp_interview
git status
git add <changed-files>
git commit -m "<根据本次改动填写说明>"
git push
```

## 提交信息建议

提交信息按“动作 + 对象”写，优先用下面这些常用模板：

```bash
git commit -m "Refine project docs and navigation"
git commit -m "Refresh cleaned notes and index"
git commit -m "Rename notes files and update references"
git commit -m "Update tools and cleaning workflow"
git commit -m "Polish interview notes and project writeups"
```

不要这样写：

```bash
git commit -m "update"
git commit -m "fix"
git commit -m "submit files"
```

## 适用范围

适用于当前项目的所有常规更新，包括 `notes/`、`docs/`、`tools/` 和项目根目录文档。
