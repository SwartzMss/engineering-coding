# Project Extension

项目扩展是可选机制。没有 `.coding/` 目录时，Skill 仍应通过现有项目文件和源码完成工程识别，不得要求用户先补配置才能编码。

## 1. 目录约定

需要显式管理项目特殊规范时，可以采用以下目录；只创建实际需要的部分：

    project/
    ├── AGENTS.md
    ├── .coding/
    │   ├── profile.yaml
    │   ├── standards/
    │   │   └── project.md
    │   ├── platforms/
    │   │   └── <platform-name>.md
    │   └── modules/
    │       └── <module-name>.md
    ├── .clang-format
    └── .clang-tidy

- `.coding/profile.yaml`：可选地声明组织规范预设、语言标准、目标平台、平台规则、模块规则、项目补充规范和验证命令。
- `.coding/standards/`：项目级通用补充规则。
- `.coding/platforms/`：项目自行定义的平台专项规则。
- `.coding/modules/`：项目自行定义的模块专项规则。
- 工具配置继续放在项目原生位置，例如根目录或模块目录中的 `.clang-format`、`.clang-tidy`。

以上目录名是推荐约定，不是强制要求。项目已有组织方式时，优先沿用已有方式。

## 2. Profile 与组织规范预设

参考 `templates/coding-profile.yaml`。所有字段均为可选；只填写需要显式声明、且不能可靠地从工程自动识别的信息。

通过 Profile 的 `standard_presets` 显式启用组织规范：

```yaml
standard_presets:
  - leapmotor-embedded-software
```

当前内置预设为 `leapmotor-embedded-software`，对应 `references/embedded-software-dept-c-cpp-guidelines.md`。

以下情况也视为启用：项目适用范围内的 `AGENTS.md` 已包含或明确引用该组织规范，或用户在本次任务中明确要求遵循该规范/直接提供了规范正文。**用户明确要求时，不需要项目预先配置 Profile。**

未启用时，不把该预设强加给其他项目。预设启用后，C/C++ 通用规则与组织规范共同生效；项目级和平台/模块规则可以补充更具体的约束，但不能静默违反适用的强制规则。组织规范中的第三方代码例外仍然有效。

## 3. 平台规则

平台规则由项目定义，不在 Skill 中预置固定平台清单。项目可以在 Profile 中声明规则：

```yaml
platform_rules:
  - name: platform-a
    platforms:
      - platform-a
    paths:
      - src/platform-a/**
    standards:
      - .coding/platforms/platform-a.md
```

一条平台规则必须同时满足以下两个条件才加载：

1. **平台匹配**：当前目标文件所属的构建目标，其平台已通过编译器 target、工具链文件、sysroot、SDK、构建配置或用户明确要求得到确认，并命中该规则的 `platforms`。
2. **路径匹配**：目标文件路径命中该规则的至少一个 `paths` 模式。

`profile.platforms` 只是项目目标平台的描述性信息，不能单独证明当前目标文件属于其中某个平台。不能仅凭仓库名称、目录名称或某个宏就推断目标平台。

多个平台规则同时满足条件时可以组合加载。若当前文件的平台无法确认，不得仅凭 Profile 中列出的平台加载平台专属规则；说明不确定性，若它会影响实现正确性再向用户澄清。

## 4. 模块规则

模块名称和划分完全由项目自己定义。Skill 不内置 IPC、Driver、Middleware 等模块枚举，也不要求项目填写统一的模块清单。

项目可以通过 `module_rules` 将任意模块规则绑定到文件路径：

```yaml
module_rules:
  - name: module-a
    paths:
      - src/module-a/**
      - include/module-a/**
    standards:
      - .coding/modules/module-a.md
```

- `name` 是项目自定义标识，不是 Skill 预定义类型。
- `paths` 相对于仓库根目录；只有目标文件命中至少一个路径模式时才加载。
- 多个模块规则同时命中时可以组合加载。
- 没有模块规则时，Skill 仍可根据构建目标、接口、调用关系、项目文档和源码理解模块职责，但不能凭空创建或套用一份模块规范。
- 不要仅凭目录名称推断模块职责；路径匹配只负责选择项目明确配置的规则，模块语义仍需结合工程证据理解。

## 5. 规则组合与冲突处理

适用规则由以下维度组合而成：

1. 用户本次任务的目标、验收条件和修改边界。
2. 仓库和目录范围内的项目指令（包括 `AGENTS.md`）。
3. 已启用的组织规范预设。
4. Profile 声明的语言标准和项目级补充规范。
5. 同时满足平台与路径条件的平台规则。
6. 命中目标文件路径的模块规则。
7. C/C++ 语言通用规则。
8. 外部风格指南中的建议。

用户任务定义要实现什么，不会仅凭任务描述就自动豁免已启用规范中的 [必须] 项。项目规则可以补充更具体的约束；若与组织级强制规则或其他同范围强制规则发生实质冲突，不得静默选择一方，应指出冲突和影响，并在必要时向用户确认。实际编译参数、语言标准和工具链能力属于客观兼容性约束，不能被风格规范覆盖。

只有适用的明确例外（例如组织规范规定的第三方代码例外）才能改变对应规则的适用方式。修改第三方代码时优先保持上游风格和行业约定。

## 6. 项目差异与中心规则

中心 Skill 提供通用基线；项目只维护差异，不必复制整套通用规范。

推荐做法：

- 项目特有规则写入 `.coding/standards/`。
- 平台特有规则写入 `.coding/platforms/`，并通过 `platform_rules` 绑定平台和路径。
- 模块特有规则写入 `.coding/modules/`，并通过 `module_rules` 绑定路径。
- 具体工具参数继续使用工具原生配置。
- 不要把所有规则都塞进 Profile YAML；复杂规则应放在可读的 Markdown 文件中。

## 7. 兼容与演进

当前 Profile 是轻量的人类可读约定，不是必须由程序执行的复杂规则语言。新增字段应保持可选，并同步更新模板和本文件。不要在第一版引入继承表达式、条件脚本、远程规则仓库或规则 DSL。
