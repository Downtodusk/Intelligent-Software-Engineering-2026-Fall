# 《智能软件工程》2026 秋季学期期末材料提交指南

每组指定一名同学，**Fork [课程仓库](https://github.com/SoftWiser-group/Intelligent-Software-Engineering-2026-Fall)，在自己的 Fork 中整理材料，再向课程仓库的 `main` 分支发起一个 Pull Request（PR）**。在课程仓库的 [Pull requests 列表](https://github.com/SoftWiser-group/Intelligent-Software-Engineering-2026-Fall/pulls) 中看到本组 PR 后，即完成提交，无需等待合并。

> **本仓库公开可见。** 请勿上传学号、联系方式、API Key、`.env` 文件或未经授权公开的数据。请同时检查 PPT 和 Agent 对话记录。材料如不便公开，请在上传前联系助教。

## 一、材料放在哪里

在 `submissions/` 下新建本组目录，命名为 **`汇报题目-组长姓名`**。题目以期末汇报 PPT 封面为准。若题目含有 `/ \ : * ? " < > |` 等文件名不支持的字符，请将这些字符替换为短横线 `-`。

例如，汇报题目为「Coding Agent 工作流评测」，组长为「张三」，则按以下结构提交。请只修改本组目录，保留仓库根目录的 `README.md` 和其他组的文件。

```text
submissions/
└── Coding Agent 工作流评测-张三/
    ├── README.md          项目简介和运行说明
    ├── CONTRIBUTIONS.md   组内分工，每位成员的工作和成果
    ├── slides/
    │   └── slides.pptx    期末汇报 PPT，可另附 PDF
    ├── code/              运行项目或复现实验所需的源码、配置和脚本
    └── artifacts/         开发过程记录、测试结果和实验结果
```

### 如何区分 `code/` 和 `artifacts/`

- **`code/` 用于复现。** 交给助教哪些文件，才能把项目跑起来或重做实验？
- **`artifacts/` 用于核对。** 不重新运行项目，助教可以从哪些材料了解开发过程、核对汇报结论？

| 场景 | 放入 `code/` | 放入 `artifacts/` |
| --- | --- | --- |
| 开发应用 | 应用源码、依赖清单、启动脚本 | 需求或设计文档、演示截图、问题修复记录 |
| 使用 Agent | 程序读取的提示词模板、工作流配置 | 开发时的关键对话、Agent 生成的计划、代码评审记录 |
| 测试应用 | 测试用例、测试脚本 | 测试日志、失败截图、修复前后的测试结果 |
| 评测 Benchmark | 本组方法和基线的实现、实验配置、运行脚本、指标计算代码 | 评价指标说明、各方法的完整实验结果、对比图表和失败案例 |

例如，运行 `evaluate.py` 时读取 `config.yaml`，生成 `results.csv`。脚本和配置放在 `code/`，汇报时使用的那份 `results.csv` 放在 `artifacts/`，方便助教直接核对 PPT 中的数据。

同一文件只交一份。如果程序还需要读取这份结果文件，请保留它在 `code/` 中的原有路径，在小组 README 中链接到该文件即可。

### 哪些文件不要提交

**请保留依赖清单和锁文件，不要上传已安装的依赖或整个开发环境。** 例如，Python 项目保留 `requirements.txt`、`pyproject.toml`、`uv.lock` 等已有文件，Node.js 项目保留 `package.json` 和对应的锁文件。在小组 README 中写明安装命令即可。

| 不要直接上传 | 常见示例 | 处理方式 |
| --- | --- | --- |
| 已安装的依赖和虚拟环境 | `node_modules/`、`.venv/`、`venv/`、`site-packages/` | 按依赖清单重新安装 |
| 缓存和可重新生成的构建产物 | `__pycache__/`、`.cache/`、`build/`、`dist/`、`target/` | 复制源码时跳过，必要时注明构建命令 |
| 原项目的 Git 历史和整包备份 | 原项目的 `.git/`、包含依赖的项目压缩包 | 保留源码目录结构，无需打包整个项目 |
| 大体积材料 | 完整数据集、模型权重、超大日志、演示视频 | 在小组 README 中提供助教可访问的链接和使用说明 |

请保留支撑汇报结论的结果表和关键记录。若完整结果较大，可在 `artifacts/` 中放汇总表和完整结果的下载链接。PPT 中的高清图片请适当压缩，较大的视频请改用链接。

### 已有独立仓库怎么办

已有独立 GitHub 仓库的小组可以在 `code/README.md` 中提供最终版本的链接（格式为 `https://github.com/OWNER/REPO/tree/完整提交哈希`），无需重复复制源码。请确保助教能访问该版本及其开发历史。

开发记录和实验结果已在独立仓库中的，可在 `artifacts/README.md` 中直接链接到对应文件。

## 二、小组文件模板

### 1. 项目说明 `README.md`

将以下内容复制到本组目录下的 `README.md`，替换示例内容。

```markdown
# 汇报题目

**选题方向** Track 1 / Track 2 / Track 3（保留一项）

## 项目简介

简述研究问题、采用的方法和主要结论。

## 如何运行或复现实验

1. 说明代码位置、运行环境、依赖版本和数据准备方式。
2. 写出可直接执行的安装、运行或评测命令，并注明执行目录。
3. 说明预期输出、结果文件位置，以及如何核对汇报中的主要结论。

## 材料索引

- [汇报 PPT](slides/slides.pptx)
- [组内分工](CONTRIBUTIONS.md)
- [项目代码与运行配置](code/)
- [开发记录与实验结果](artifacts/)（补充关键文件或外部资源链接）
```

### 2. 组内分工 `CONTRIBUTIONS.md`

在本组目录下单独创建 `CONTRIBUTIONS.md`。每位成员一行，包括组长。请写明具体工作，并列出对应文件、实验结果或 PR 链接。

```markdown
# 组内分工

| 成员 | 主要工作 | 对应成果 |
| --- | --- | --- |
| 张三（组长） | 设计并实现 Agent 工作流 | code/workflow.py |
| 李四 | 运行基线实验，分析失败案例 | artifacts/results.csv、汇报 PPT 第 8–10 页 |
```

## 三、如何提交

### 1. Fork 并创建分支

打开[课程仓库](https://github.com/SoftWiser-group/Intelligent-Software-Engineering-2026-Fall)，点击右上角 **Fork → Create fork**，保留默认仓库名。以下命令中的 `YOUR_USERNAME` 换成提交人的 GitHub 用户名，将 `Coding Agent 工作流评测-张三` 换成本组目录名。

```bash
git clone https://github.com/YOUR_USERNAME/Intelligent-Software-Engineering-2026-Fall.git course-2026fall
cd course-2026fall
git switch -c submit
```

用文件管理器在 `course-2026fall/` 中新建 `submissions/Coding Agent 工作流评测-张三/`，按第一节的目录结构放好材料。

### 2. 检查并推送到自己的 Fork

先用文件管理器查看本组目录的总大小，按文件大小排序，检查是否误放了依赖目录、压缩包或大文件。再在 `course-2026fall` 目录中执行以下命令，确认列出的文件齐全且都属于本组。

```bash
git add -- "submissions/Coding Agent 工作流评测-张三/"
git -c core.quotePath=false diff --cached --name-status
```

如果发现误加的文件，将它们移出本组提交目录，重新执行上面两条命令。确认无误后再提交并推送。

```bash
git commit -m "提交 Coding Agent 工作流评测-张三 期末材料"
git push -u origin submit
```

### 3. 向课程仓库发起 PR

在 GitHub 打开自己的 Fork，点击 **Compare & pull request**。如果没有看到提示，可在课程仓库点击 **Pull requests → New pull request → compare across forks**。

| 选项 | 应选内容 |
| --- | --- |
| 目标仓库和分支（base） | `SoftWiser-group/Intelligent-Software-Engineering-2026-Fall` 的 `main` |
| 来源仓库和分支（head） | `YOUR_USERNAME/Intelligent-Software-Engineering-2026-Fall` 的 `submit` |
| PR 标题 | `汇报题目-组长姓名`，例如 `Coding Agent 工作流评测-张三` |

检查变更列表中只有 `submissions/Coding Agent 工作流评测-张三/` 下的文件，点击 **Create pull request**，保存生成的 PR 链接。**只推送到自己的 Fork，助教还收不到本组的 PR。**

### 4. 补交或修改

如果 PR 仍处于打开状态，在原来的 `submit` 分支修改材料，重新执行第 2 步即可更新原 PR，无需另开。若 PR 已合并或关闭，请联系助教并附上原 PR 链接。

操作参考：[GitHub Fork 指南](https://docs.github.com/zh/pull-requests/how-tos/work-with-forks/fork-a-repo) · [从 Fork 创建 PR](https://docs.github.com/zh/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)
