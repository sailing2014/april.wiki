# GitLab Tutorial

GitLab 是一个开源代码及其项目管理系统。  

## 基本概念 (20分钟)

* GitLab 包括以下基本功能:
  * 代码管理: Files, Commits, Merge Requests, Forks
  * 问题跟踪: Issues, Labels
  * 项目管理: Project, Activity, Milestones, Team(Graphs, Members)
  * 知识管理: Wiki
  * [Continuous Integration](https://about.gitlab.com/gitlab-ci/) (CI): 自动Build, 自动测试，自动部署等
<br/><br/>

* 基于 **Milestone** 的迭代  
  我们(Clever Rock)的一次开发迭代从设置 Milestone 开始，到关闭 Milestone 结束。  
  任务和问题皆通过 **Issue** 管理。
<br/><br/>

* 知识管理  
  对项目外公开之文档，通过各项目的 **Wiki** 进行管理。  
  我们统一使用 **Markdown** 格式进行文档编辑。([GitLab Markdown Format][Markdown])
<br/><br/>

* 代码管理  
  我们统一使用 **git** 进行代码管理。  
  每次代码提交，都必须简明描述修改之目的。  
  尤其在作为修复某一个 Issue 的 Commit 的时候，需要在描述中明记所修复的 Issue 编号： `Fix #123`。

## 练习 (70分钟)

1. 第一步 (05分钟)，创建一个自己的 **private project** 。
1. 第二步 (10分钟)，代码库中创建一个 README.md 文件，并使用 **[Markdown][]** 格式编写项目的简要说明。
1. 第三步 (10分钟)，通过 `git clone` 或其他客户端，建立本地代码库。
1. 第四步 (05分钟)，在 Issues 中提交第一个 Issue(#1)，标题为“完善 README”，并把他分配给自己。
1. 第五步 (30分钟)，在 Wiki 中创建一个 Page，使用 **[Markdown][]** 格式编写内容，练习所有的 [Markdown][] 格式。
1. 第六步 (10分钟)，在本地代码库修改完善 README.md 后，提交，并在提交记录中记录上：`Fix #1` 。
1. Review
   * 项目的创建
   * 代码库的创建
   * 代码的提交
   * Issue 的创建
   * 代码提交与 Issue 的联动: `Fix #1` 可以自动关闭 Issue #1，同时在 #1 中会自动记录解决此问题的 Commit ID。
   * 点击 Commit ID，Review 代码修改
   * Wiki 管理对外文档
   * [Markdown][]格式编写在线文档

## 示例

* Markdown 示例: [sampleMarkdown.md](sampleMarkdown.md)

[Markdown]: https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md
