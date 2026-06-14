# Notes Index

默认优先阅读 `notes/cleaned/`；只有在需要回查原始表达或确认清洗前内容时，再对照 `notes/source/`。

进入 `notes/` 之前，先看：

- [REVIEW_STRATEGY.md](../REVIEW_STRATEGY.md)：负责方向判断、学习原则和项目主线解释。
- [TASK_BOARD.md](../TASK_BOARD.md)：负责总任务清单、当前进度清单、每轮 SOP 和后续冲刺计划。

## 阅读方式

- `按编号顺序`：`01 -> 02 -> 03 -> ... -> 31`
- `按主题主线`：语言 -> Linux -> 网络 -> 数据库 -> 项目 -> 面试

如果当前目标是重新找工作，建议先按编号顺序推进：

1. 先读 [REVIEW_STRATEGY.md](../REVIEW_STRATEGY.md)，建立整体框架。
2. 再从 [01-C语言笔记.md](cleaned/01-C语言笔记.md) 开始按编号顺序推进，避免知识断层。
3. 每完成一个主题，再回到项目与面试文档做表达整合。

如果当前目标是 `先拿 Linux C++ offer，同时给嵌入式应用留后路`，建议额外按下面的优先链路补：

1. `09 -> 10 -> 22 -> 11`：先把网络和并发模型补扎实。
2. `24 -> 12 -> 20 -> 28`：再把 HTTP、MySQL 和分布式基础补到能支撑项目表达。
3. `25 -> 26 -> 23`：把项目相关框架、重写项目和旧项目素材串起来。
4. `31 -> 30 -> TASK_BOARD`：最后统一简历、面试表达和冲刺计划。

当前执行边界统一为：

- [REVIEW_STRATEGY.md](../REVIEW_STRATEGY.md)：负责方向判断、学习原则和项目主线解释。
- [TASK_BOARD.md](../TASK_BOARD.md)：负责总任务清单、当前进度清单、每轮 SOP 和后续冲刺计划。
- 复习顺序仍然按 `01 -> 02 -> 03 -> ...` 推进，不跳着全面改项目文件。

## 单篇复习动作

每篇笔记默认做 5 件事：

1. 写出主线框架。
2. 补底层原理，重点看系统调用、内存、并发、网络链路。
3. 记录工作中常见问题、线上故障点和排查路径。
4. 整理 5 到 10 个高频面试题，并练习口述回答。
5. 关联到项目表达：这一篇知识在真实项目里体现在哪些模块。

在这个项目里，复习不是单纯回看旧笔记，而是 `导师增强式复习`。因此每篇笔记都允许继续补充：

- `TLPI`、`UNP`、`APUE`、`CSAPP` 等经典资料中的关键结论
- 必要的源码切面或系统实现细节
- 真实工作环境中可能遇到的问题和排查方式
- 面试官一层层追问到底层时的回答路径

复习目标不是“看完”，而是：

- 能讲清原理
- 能落到工程实践
- 能顶住一层到两层追问

写回文档时，默认遵循：

- 简洁优雅
- 非必要不新增实体
- 优先减少重复

## 语言

- [01-C语言笔记.md](cleaned/01-C语言笔记.md)
- [02-数据结构.md](cleaned/02-数据结构.md)
- [13-CPP基础.md](cleaned/13-CPP基础.md)
- [14-类与对象.md](cleaned/14-类与对象.md)
- [15-友元与继承.md](cleaned/15-友元与继承.md)
- [16-多态.md](cleaned/16-多态.md)
- [17-移动语义与资源管理.md](cleaned/17-移动语义与资源管理.md)
- [18-模板.md](cleaned/18-模板.md)
- [19-STL.md](cleaned/19-STL.md)
- [21-CPP进阶.md](cleaned/21-CPP进阶.md)
- [29-Lua脚本语言.md](cleaned/29-Lua脚本语言.md)

## Linux

- [03-Linux基础.md](cleaned/03-Linux基础.md)
- [04-编译链接与Makefile.md](cleaned/04-编译链接与Makefile.md)
- [05-Linux系统编程.md](cleaned/05-Linux系统编程.md)
- [06-进程.md](cleaned/06-进程.md)
- [07-IPC.md](cleaned/07-IPC.md)
- [08-线程.md](cleaned/08-线程.md)
- [11-进程池与线程池.md](cleaned/11-进程池与线程池.md)

## 网络

- [09-网络基础.md](cleaned/09-网络基础.md)
- [10-网络编程.md](cleaned/10-网络编程.md)
- [22-CPP网络编程.md](cleaned/22-CPP网络编程.md)
- [24-HTTP与Nginx.md](cleaned/24-HTTP与Nginx.md)

## 数据库

- [12-MySQL基础.md](cleaned/12-MySQL基础.md)
- [20-MySQL进阶.md](cleaned/20-MySQL进阶.md)

## 项目

- [23-搜索引擎项目.md](cleaned/23-搜索引擎项目.md)
- [25-Workflow框架与库.md](cleaned/25-Workflow框架与库.md)
- [26-Workflow重写NetDisk.md](cleaned/26-Workflow重写NetDisk.md)
- [27-Docker容器.md](cleaned/27-Docker容器.md)
- [28-分布式系统.md](cleaned/28-分布式系统.md)

## 面试

- [30-面试经验.md](cleaned/30-面试经验.md)
- [31-面试简历.md](cleaned/31-面试简历.md)
