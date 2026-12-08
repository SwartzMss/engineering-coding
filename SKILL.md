---
name: engineering-coding
description: "Use when implementing, modifying, fixing, or refactoring code in an existing software repository. Initially focuses on C and C++ engineering: discover project, language-version, platform, module, coding-style, and toolchain constraints before editing; follow project-specific rules; make the smallest correct change; and run available validation. Do not use for standalone conceptual questions, documentation-only tasks, or review-only requests that do not involve code changes."
---

# Engineering Coding

面向现有工程的代码开发 Skill。第一版聚焦 C/C++，目标不是套用一份统一风格，而是先识别当前仓库的真实约束，再完成符合项目约定的代码修改。

## 输入约定

**必需输入只有：**
1. 用户希望完成的编码任务。
2. 可访问的代码工作区。

**可选输入：** 目标文件或模块、目标平台、语言标准、兼容性要求、允许修改范围、禁止事项、验收标准、指定构建或测试命令。

不要要求用户重复提供能够从仓库识别的信息。优先自动发现；只有关键信息缺失且会影响实现正确性时，才提出一个最关键的澄清问题。

## 执行流程

1. **确认工作区与修改边界**
   - 确认仓库根目录和目标代码位置。
   - 检查工作区是否有用户未提交的改动；不得覆盖、清理或重置这些改动。
   - 明确本次任务涉及的文件和模块，避免无关修改。

2. **识别工程上下文**
   - 按需读取 references/project-discovery.md。
   - 优先检查 AGENTS.md、项目说明、构建配置、编译参数、工具配置和相邻源码。
   - 如果存在 .coding/profile.yaml，按 references/project-extension.md 加载项目和模块扩展规则。
   - 检查 AGENTS.md 是否包含组织级 C/C++ 规范；如项目启用了 Leapmotor 嵌入式软件规范预设，加载 references/embedded-software-dept-c-cpp-guidelines.md。
   - 不根据仓库名称或目录名称臆测语言版本、平台或模块职责。

3. **加载适用规范**
   - C 源码加载 references/c-guidelines.md。
   - C++ 源码加载 references/cpp-guidelines.md。
   - 如果项目明确启用了组织级规范预设，或 AGENTS.md 包含对应规范，额外加载 references/embedded-software-dept-c-cpp-guidelines.md。
   - 如果项目提供了与当前任务相关的平台或模块规则，按目标路径和适用范围加载；工具规则按需加载。
   - 组织级规范、项目规则与语言通用规则应组合应用；第三方代码例外和特定领域行业规范按组织规范中的例外原则处理。实际编译参数和工具链能力是兼容性约束。
   - 若用户要求与项目约束或工具链事实冲突，不要静默选择一方；说明冲突并在必要时询问。

4. **理解后再修改**
   - 阅读目标函数、调用链、相关类型、相邻实现和测试。
   - 先理解现有设计及资源/对象生命周期，再决定修改方案。
   - 对功能开发明确输入、输出、错误路径和边界条件。
   - 对缺陷修复定位根因，不只掩盖表面症状。
   - 对重构保持既有外部行为，除非用户明确要求改变。

5. **实施最小必要修改**
   - 沿用项目已有命名、目录、接口和错误处理方式。
   - 不擅自升级 C/C++ 标准，不引入未经确认的依赖或平台 API。
   - 不进行无关格式化、大规模重命名或顺手重构。
   - 不擅自修改 .clang-format、.clang-tidy、构建系统或 CI 策略。
   - 对 API、ABI、结构体布局、线程行为和资源所有权变化保持明确。

6. **验证修改**
   - 按 references/tooling.md 识别可用工具和验证方式。
   - 优先运行与修改范围直接相关的构建、测试和静态检查。
   - 不安装工具、不下载依赖、不联网，除非用户明确授权。
   - 无法运行验证时，明确说明原因和未验证范围；不得声称检查通过。

7. **交付**
   - 总结修改了什么、为什么修改。
   - 列出实际执行的构建/测试/检查及结果。
   - 说明未验证事项、兼容性影响和剩余风险。
   - 不自动提交或推送 Git，除非用户明确要求。

## 规范加载索引

| 任务涉及 | 加载 |
|---|---|
| 工程识别、语言版本、平台、模块 | references/project-discovery.md |
| 功能开发、修复、重构流程 | references/coding-workflow.md |
| C 代码 | references/c-guidelines.md |
| C++ 代码 | references/cpp-guidelines.md |
| Leapmotor 嵌入式软件部规范（启用时） | references/embedded-software-dept-c-cpp-guidelines.md |
| 项目 Profile 和模块扩展 | references/project-extension.md |
| clang-format、clang-tidy、构建和测试 | references/tooling.md |

## 能力边界

当前版本是 **Coding Skill**：包含编码过程中的必要自检和验证，但不把独立、全面的 Code Review 或完整 Debugging 流程冒充为已实现能力。后续可在不改变基本输入契约的前提下扩展这些工作流。
