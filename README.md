# Engineering Coding

面向 AI 编码 Agent 的工程开发 Skill。第一阶段聚焦 C/C++ 代码编写，重点是先理解现有工程，再按项目、语言、平台和模块约束完成最小必要修改，并进行可验证的自检。

## 设计目标

- **任务输入简单**：用户用自然语言描述开发目标；Skill 从当前工作区识别工程上下文。
- **基础规范默认生效**：C/C++ 自研代码默认遵循嵌入式软件部基础规范；语言版本、项目、平台和模块约束按当前任务补充。
- **工程设计先行**：先从源码、文档、构建配置和测试中建立证据，再判断模块职责、依赖、生命周期和兼容性；按任务影响范围决定分析深度。
- **质量审查内置**：实现后必须切换 Reviewer 视角检查完整 diff、调用方和测试；修复有证据的问题，再验证修复结果。
- **项目优先**：尊重项目的 `AGENTS.md`、本地规范、构建配置和现有代码风格。
- **工具配置归项目**：`.clang-format`、`.clang-tidy` 和构建/测试命令由项目维护；Skill 负责发现和正确使用。
- **轻量离线**：核心说明与规则使用 Markdown / YAML；不依赖远程服务，不要求安装专用运行时。
- **渐进建设**：先完成 Coding；后续再扩展独立 Code Review、Debugging 和自动化质量验证能力。

## 输入约定

必需输入只有：

1. 用户希望完成的编码任务。
2. 可访问的代码工作区。

目标文件、语言版本、目标平台、模块职责、编码规范、工具配置、构建和测试方式优先从仓库中自动识别。用户可以补充兼容性要求、修改范围、禁止事项和验收标准。只有关键信息无法从工程中确认且会影响实现正确性时，才向用户追问。

## 仓库结构

```text
engineering-coding/
├── SKILL.md
├── README.md
├── references/
│   ├── project-discovery.md
│   ├── engineering-design.md
│   ├── implementation-quality.md
│   ├── coding-workflow.md
│   ├── c-guidelines.md
│   ├── cpp-guidelines.md
│   ├── embedded-software-dept-c-cpp-guidelines.md
│   ├── project-extension.md
│   └── tooling.md
├── templates/
│   └── coding-profile.yaml
└── tests/
    └── scenarios.md
```

## 项目扩展

项目无需为了使用 Skill 而强制增加配置。Skill 会优先读取已有工程说明和工具配置。

需要显式管理差异时，可在项目根目录增加可选的 `.coding/profile.yaml`：

- 项目通用规则放在 `.coding/standards/`。
- 平台专项规则放在 `.coding/platforms/`，通过 `platform_rules` 同时按目标平台和文件路径匹配。
- 模块专项规则放在 `.coding/modules/`，通过 `module_rules` 按文件路径匹配。

**模块名称和类型完全由项目自己定义。** Skill 不内置 IPC、Driver、Middleware 等模块清单，也不要求项目填写统一模块列表。没有模块规则时仍可分析代码职责，但不会虚构模块规范。详见 [项目扩展说明](references/project-extension.md) 和 [Profile 模板](templates/coding-profile.yaml)。

**Leapmotor 嵌入式软件部 C/C++ 规范是本 Skill 的默认基础规范**，对自研 C/C++ 代码自动生效，不需要用户声明或项目配置。修改 OSS / 第三方代码时保持上游既有风格，不做无关格式改造。详见 [规范正文](references/embedded-software-dept-c-cpp-guidelines.md)。

## 当前范围

### 第一阶段：Coding

- C 与 C++ 基础编码规则。
- 默认的 Leapmotor 嵌入式软件部 C/C++ 基础编码规范。
- 工程上下文识别与基于源码证据的架构理解。
- 实现质量原则与独立视角审查闭环。
- 按 L0/L1/L2 复杂度执行设计判断，覆盖模块职责、依赖边界、接口契约、资源生命周期、并发和兼容性。
- 需求分析和验收条件拆解；实现前设计正常、边界和失败路径测试。
- C/C++ 质量实现原则：契约、不变量、所有权、错误传播、并发、性能、安全和可测试性。
- 实现后的 Reviewer 视角质量审查、问题分级、修复和复查闭环。
- 功能开发、缺陷修复、局部重构及最终验证。

### 后续阶段

- 独立 Code Review：由单独的审查任务/Reviewer 执行完整代码审查；当前 Coding 内置的是同一 Agent 的 Reviewer 视角自检，不等同于第二模型或人工审查。
- Debugging：系统性根因分析与回归验证增强。
- Automated Verification：格式检查、静态分析、编译、测试和质量门禁。

后续能力不应反向增加第一阶段的必填输入，也不应让基础 Coding 流程依赖未安装的工具。

## 行为验收

Skill 的行为验收不以模型是否复述规范为准，而是通过未加载/加载 Skill 的对照实验，比较工程证据、设计质量、审查发现、修复闭环、改动质量和验证真实性。包含 L0/L1/L2 场景、量化评分和一票否决项，详见 [行为验收场景与评分标准](tests/scenarios.md)。

## 使用

将仓库作为一个 Agent Skill 目录使用，确保 `SKILL.md` 与 `references/`、`templates/` 一起安装。调用时直接描述编码任务即可。

## 规范来源

工程事实优先来自当前仓库；外部资料只补充通用设计和安全检查视角，不用于推断项目自身架构，也不要求每次编码时联网读取。本项目会提炼并适配成熟规范，不整段复制外部规范文本：

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)：接口、资源/内存管理、并发和库设计等工程原则。
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [LLVM Coding Standards](https://llvm.org/docs/CodingStandards.html)
- [SEI CERT Coding Standards](https://cmu-sei.github.io/secure-coding-standards/)：C/C++ 安全性、可靠性和错误处理等风险检查。
- [Trail of Bits Skills](https://github.com/trailofbits/skills)
- [Superpowers](https://github.com/obra/superpowers)

外部规范是参考来源，不自动成为所有项目的强制规则。具体采用范围由项目配置、语言版本、平台和实际工具链决定。
