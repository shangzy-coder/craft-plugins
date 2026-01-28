---
name: docs
description: 项目文档管理工具 - 初始化文档结构、生成 CHANGELOG、检查文档质量、同步和更新文档。使用 /docs init 初始化、/docs changelog 生成变更日志、/docs check 检查质量、/docs new 创建新文档、/docs sync 同步代码变更、/docs update 更新文档、/docs status 查看状态
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: [init|changelog|check|new|sync|update|status]
---

# Docs 文档管理工具

根据参数 `$ARGUMENTS` 执行相应操作。

## 命令路由

解析 `$ARGUMENTS` 并执行对应功能：

| 命令 | 功能 |
|------|------|
| `init` | 初始化 docs 目录结构 |
| `changelog [version]` | 生成/更新 CHANGELOG |
| `check [path]` | 检查文档质量 |
| `new <type> <name>` | 创建新文档 |
| `sync` | 同步文档与代码变更 |
| `update <path>` | 更新指定文档 |
| `status` | 文档状态报告 |

---

## 配置系统

### 配置文件位置

按优先级查找配置（高到低）：
1. `.docsrc.json` - 项目根目录
2. `docs/.docsrc.json` - docs 目录内
3. 默认配置（内置于本 skill）

### 默认配置

```json
{
  "docsDir": "docs",
  "language": "auto",
  "changelog": {
    "path": "CHANGELOG.md",
    "language": "en"
  },
  "structure": {
    "tutorials": "tutorials",
    "guides": "guides",
    "reference": "reference",
    "explanations": "explanations"
  },
  "style": {
    "secondPerson": {
      "zh": "你",
      "en": "you"
    },
    "avoidPatterns": {
      "zh": ["用户", "使用者", "应该被", "将会", "请参阅"],
      "en": ["the user", "users", "should be", "will be", "please refer to"]
    }
  },
  "check": {
    "ignorePatterns": ["**/node_modules/**", "**/dist/**", "**/build/**"],
    "customRules": []
  }
}
```

### 配置加载流程

每个命令执行前，按以下顺序加载配置：

1. 检查项目根目录是否存在 `.docsrc.json`
2. 如不存在，检查 `docs/.docsrc.json`
3. 如都不存在，使用上述默认配置
4. 如存在配置文件，读取并与默认配置深度合并（用户配置覆盖默认值）

后续命令中用 `$CONFIG.docsDir`、`$CONFIG.language` 等形式引用配置值。

---

## 1. `/docs init` - 初始化文档结构

创建符合 Diataxis 框架的文档目录结构。

### 执行步骤

1. 加载配置（参见「配置系统」章节）
2. 检查 `$CONFIG.docsDir` 目录是否已存在，如存在则询问是否覆盖
3. 创建以下目录结构（目录名取自 `$CONFIG.structure`）：

```
$CONFIG.docsDir/
├── $CONFIG.structure.tutorials/   # 教程（新手入门）
│   └── getting-started.md
├── $CONFIG.structure.guides/      # 操作指南（解决具体问题）
│   └── .gitkeep
├── $CONFIG.structure.reference/   # 参考文档（API、配置）
│   ├── api/
│   │   └── .gitkeep
│   └── configuration.md
└── $CONFIG.structure.explanations/ # 概念解释（深入理解）
    └── architecture.md
```

4. 在项目根目录创建配置文件（如不存在）：
   - `$CONFIG.changelog.path` - 使用 templates/changelog-template.md
   - `.vale.ini` - Vale 配置
   - `.markdownlint.json` - Markdownlint 配置

5. 使用 templates/ 目录下的模板创建初始文档

6. 创建 `.docsrc.json` 配置文件（如不存在），询问用户首选语言：
   - 中文 (zh)
   - English (en)
   - 自动检测 (auto)

   根据选择写入配置文件

### 配置文件内容

**.vale.ini:**
```ini
StylesPath = .vale/styles
MinAlertLevel = suggestion

[*.md]
BasedOnStyles = Vale
```

**.markdownlint.json:**
```json
{
  "default": true,
  "MD013": false,
  "MD033": false,
  "MD041": false
}
```

---

## 2. `/docs changelog [version]` - 生成/更新 CHANGELOG

基于 git commits 生成符合 Keep a Changelog 规范的变更日志。

### 执行步骤

1. 加载配置（参见「配置系统」章节）

2. 运行 `git log` 获取自上次 tag 以来的 commits：
   ```bash
   git log $(git describe --tags --abbrev=0 2>/dev/null || echo "")..HEAD --pretty=format:"%s|%h|%an" 2>/dev/null || git log --pretty=format:"%s|%h|%an"
   ```

3. 解析 Conventional Commits 格式，按类型分类：
   - `feat` → Added
   - `fix` → Fixed
   - `perf` → Changed
   - `refactor` → Changed
   - 包含 `security` 或 `SECURITY` → Security

4. 根据 `$CONFIG.changelog.language` 选择输出语言：
   - `en`：使用英文分类标题（Added / Fixed / Changed / Security）
   - `zh`：使用中文分类标题（新增 / 修复 / 变更 / 安全）

5. 生成 changelog 条目，格式：
   ```markdown
   ## [version] - YYYY-MM-DD

   ### Added
   - Feature description (#issue)

   ### Fixed
   - Bug fix description (#issue)
   ```

6. 如果提供了 version 参数，使用该版本号；否则标记为 `[Unreleased]`

7. 更新或创建 `$CONFIG.changelog.path`，将新内容插入到适当位置

### 写作原则
- 面向用户的语言，不要包含 commit type 前缀
- 简洁明了，每条一句话
- 重要变更放在前面
- 关联 Issue/PR 编号

---

## 3. `/docs check [path]` - 检查文档质量

检查文档是否符合规范。

### 配置加载

1. 加载配置（参见「配置系统」章节）
2. 确定目标语言：
   - 读取 `$CONFIG.language`
   - 如果是 `auto`，对每个文件自动检测：统计中文字符与总字符（中英文字母）的比例，中文占比 > 30% 则判定为中文文档，否则判定为英文文档

### 检查项目

#### 1. 结构完整性

- 检查 `$CONFIG.docsDir` 目录是否存在
- 检查四个子目录是否存在（取自 `$CONFIG.structure`）
- 检查 `$CONFIG.changelog.path` 是否存在

#### 2. Markdown 格式（使用 Grep 检查）

| 检查项 | 判定方式 |
|--------|----------|
| 标题跳级 | `^#[^#]` 后直接出现 `^###`（跳过了 `##`） |
| 代码块无语言 | 反引号 ` ``` ` 后直接换行 |
| 空链接 | `\[.*?\]\(\s*\)` |
| 空图片 | `!\[.*?\]\(\s*\)` |
| 断开的相对链接 | `\]\(\./[^)]+\)` 指向的文件不存在 |

#### 3. 内容规范（语言感知）

根据检测到的语言选择对应检查规则：

**中文文档检查规则：**

| 检查项 | 错误模式 | 建议 |
|--------|----------|------|
| 第二人称 | "用户"、"使用者" | 改为 "你" |
| 主动语态 | "应该被"、"需要被"、"将被" | 改为主动句式 |
| 现在时 | "将会"、"将要" | 改为现在时 |
| 冗余词汇 | "请参阅"、"请您" | 简化为 "参见" |

**英文文档检查规则：**

| 检查项 | 错误模式 | 建议 |
|--------|----------|------|
| 第二人称 | "the user"、"users" | 改为 "you" |
| 主动语态 | "should be"、"must be"、"can be ...ed" | 改为主动句式 |
| 现在时 | "will be"、"will create" | 改为现在时 |

#### 4. 生成报告

```markdown
## 文档检查报告

**检测语言**: 中文 (自动检测)
**配置文件**: .docsrc.json (已加载) / 默认配置

### 结构检查
- [x] docs/ 目录存在
- [x] tutorials/ 存在 (2 个文件)
- [x] guides/ 存在 (5 个文件)
- [ ] reference/ 缺少内容
- [x] explanations/ 存在 (1 个文件)

### 格式检查
共检查 8 个文件，发现 3 个问题：

| 严重性 | 文件 | 行号 | 问题 |
|--------|------|------|------|
| Error | docs/guides/deploy.md | 15 | 标题跳级 (H1 -> H3) |
| Warning | docs/reference/api.md | 42 | 代码块未指定语言 |
| Warning | docs/tutorials/start.md | 28 | 链接目标不存在 |

### 内容规范检查
共发现 2 个风格问题：

| 文件 | 行号 | 问题 | 建议 |
|------|------|------|------|
| docs/guides/auth.md | 12 | 使用了 "用户" | 改为 "你" |
| docs/guides/deploy.md | 8 | 使用了 "将会" | 改为现在时 |

### 统计摘要
- 总文件数: 8
- 错误: 1 | 警告: 4 | 建议: 2
- 通过率: 87.5%
```

---

## 4. `/docs new <type> <name>` - 创建新文档

创建新的文档文件。

### 参数
- `type`: tutorial | guide | reference | explanation
- `name`: 文件名（不含 .md 后缀）

### 执行步骤

1. 加载配置（参见「配置系统」章节）
2. 验证 type 是否有效
3. 确定目标路径（使用 `$CONFIG.docsDir` 和 `$CONFIG.structure`）：
   - tutorial → `$CONFIG.docsDir/$CONFIG.structure.tutorials/<name>.md`
   - guide → `$CONFIG.docsDir/$CONFIG.structure.guides/<name>.md`
   - reference → `$CONFIG.docsDir/$CONFIG.structure.reference/<name>.md`
   - explanation → `$CONFIG.docsDir/$CONFIG.structure.explanations/<name>.md`

4. 检查文件是否已存在
5. 使用对应模板创建文件：
   - templates/tutorial-template.md
   - templates/guide-template.md
   - templates/reference-template.md
   - templates/explanation-template.md

6. 打开文件供编辑

---

## 5. `/docs sync` - 同步文档与代码

分析代码变更，智能识别需要更新的文档。

### 执行步骤

#### 步骤 1: 获取代码变更

```bash
# 获取最近的代码变更（排除文档和配置文件）
git diff --name-only HEAD~10..HEAD 2>/dev/null \
  | grep -vE '^(docs/|\.github/|.*\.md$|.*\.json$)' \
  || git diff --name-only | grep -vE '^(docs/|\.github/|.*\.md$)'
```

#### 步骤 2: 分析变更类型

对每个变更的源文件进行分类：

| 变更类型 | 识别方式 | 影响范围 |
|----------|----------|----------|
| 新增文件 | `git diff --diff-filter=A` | 可能需要新文档 |
| 删除文件 | `git diff --diff-filter=D` | 需要更新/删除相关文档 |
| 函数签名变更 | 解析 diff 中的函数定义变化 | 需要更新 API 文档 |
| 配置项变更 | 检测配置文件的 key 变化 | 需要更新配置文档 |
| 类型定义变更 | 检测 interface/type 变化 | 需要更新参考文档 |

#### 步骤 3: 在文档中搜索引用

```bash
DOCS_DIR="${CONFIG_DOCS_DIR:-docs}"

for element in $CHANGED_ELEMENTS; do
  # 搜索文件名引用
  grep -rl "$element" "$DOCS_DIR" --include="*.md"
  # 搜索代码块中的引用
  grep -rl "\`$element\`" "$DOCS_DIR" --include="*.md"
  # 搜索导入路径引用
  grep -rl "from.*$element\|import.*$element" "$DOCS_DIR" --include="*.md"
done
```

#### 步骤 4: 判断是否需要更新

**判定为"无需更新"的条件**（必须同时满足）：

1. **无新增公共 API** - 没有新的 export 函数/类/接口
2. **无签名变更** - 函数参数、返回类型、接口属性均未变化
3. **无破坏性变更** - 没有删除或重命名公共 API
4. **文档已是最新** - 文档最后更新时间晚于相关代码的最后更新时间

```bash
# 比较文档和代码的更新时间
doc_time=$(git log -1 --format="%ct" -- "$DOC_FILE")
code_time=$(git log -1 --format="%ct" -- "$CODE_FILE")
if [ "$doc_time" -gt "$code_time" ]; then
  echo "文档已是最新"
fi
```

#### 步骤 5: 生成同步报告

```markdown
## 文档同步报告

**分析范围**: 最近 10 次提交

### 代码变更摘要

| 文件 | 变更类型 | 影响元素 |
|------|----------|----------|
| src/api/auth.ts | 修改 | `refreshToken()`, `TokenOptions` |
| src/api/user.ts | 新增 | `deleteUser()` |
| src/utils/format.ts | 修改 | `formatDate()` 参数变更 |

### 需要更新的文档

#### 1. docs/reference/api.md
**优先级**: 高
**原因**: `refreshToken()` 函数新增了 `options` 参数
**建议操作**: 运行 `/docs update docs/reference/api.md`

#### 2. docs/guides/date-formatting.md
**优先级**: 中
**原因**: `formatDate()` 函数签名变更
**建议操作**: 运行 `/docs update docs/guides/date-formatting.md`

### 无需更新的文档

| 文档 | 原因 |
|------|------|
| docs/tutorials/getting-started.md | 无相关代码引用 |
| docs/explanations/architecture.md | 文档更新时间晚于代码变更 |
```

---

## 6. `/docs update <path>` - 更新指定文档

根据相关代码的当前状态更新文档。

### 参数
- `path`: 要更新的文档路径（如 `docs/reference/api.md`）
- `--dry-run`（可选）: 仅生成报告，不做任何修改
- `--yes`（可选）: 自动应用所有建议的更新

### 执行步骤

#### 步骤 1: 分析文档

1. 读取目标文档内容
2. 提取文档中引用的代码元素：
   - 代码块中的文件路径
   - 函数名、类名、接口名（`` ` `` 包裹的标识符）
   - 导入语句中的模块路径
   - 配置项和环境变量

#### 步骤 2: 读取源代码

对于每个引用的代码文件：
1. 检查文件是否存在
2. 提取函数签名、参数类型、返回值
3. 提取 JSDoc/docstring 注释
4. 提取类型定义和接口

#### 步骤 3: 差异比较

比较文档描述与实际代码，生成详细差异报告：

```markdown
## 文档更新分析: docs/reference/api.md

### 发现的差异

#### 差异 1: `createUser` 函数签名变更 (第 45 行)

| 项目 | 文档描述 | 实际代码 |
|------|----------|----------|
| 签名 | `createUser(name: string)` | `createUser(name: string, options?: CreateUserOptions)` |
| 返回值 | `User` | `Promise<User>` |

建议更新:
```diff
- ### `createUser(name: string)`
- 创建新用户并返回用户对象。
+ ### `createUser(name: string, options?: CreateUserOptions)`
+ 创建新用户并返回 Promise。
```

#### 差异 2: 新增 `deleteUser` 函数（文档中缺失）

代码中存在 `deleteUser(id: string): Promise<void>`，但文档中未记录。
```

#### 步骤 4: 交互确认

提供三种更新模式：

**模式 A: 交互式逐条确认（默认）**

对每条差异逐一询问：
- `y` = 应用此更新
- `n` = 跳过
- `v` = 查看详情
- `s` = 应用全部剩余更新
- `q` = 退出

**模式 B: 预览模式（`--dry-run`）**

仅输出差异报告，不执行任何修改。

**模式 C: 自动应用（`--yes`）**

自动应用所有建议的更新，不逐条确认。

#### 步骤 5: 应用更新

使用 Edit 工具应用确认的更新。从文件末尾向开头的顺序应用，避免行号偏移。

#### 步骤 6: 生成完成报告

```markdown
## 更新完成报告

**文档**: docs/reference/api.md

### 已应用的更新
1. 更新 `createUser` 函数签名 (第 45-52 行)
2. 新增 `deleteUser` 函数文档 (第 78 行后)

### 跳过的更新
- 无

### 后续建议
- 运行 `/docs check docs/reference/api.md` 验证格式
```

---

## 7. `/docs status` - 文档状态报告

显示整体文档健康状况。

### 执行步骤

1. 加载配置（参见「配置系统」章节）

2. 扫描 `$CONFIG.docsDir` 目录结构

3. 检查文档覆盖率：
   - 统计各目录下的文档数量
   - 对比源代码模块，找出缺少文档的部分
   - 计算 API 文档覆盖率

4. 检查文档新鲜度：
   ```bash
   git log -1 --format="%ar" -- "$CONFIG_DOCS_DIR"/
   ```
   - 获取每个文档的最后更新时间
   - 对比相关代码的更新时间
   - 标记可能过时的文档

5. 扫描待办事项：
   - 搜索 `TODO`、`FIXME`、`XXX` 标记
   - 搜索 `[待补充]`、`[待更新]` 等占位符

6. 生成状态报告：
   ```markdown
   ## 文档状态报告

   ### 📊 覆盖率
   | 类型 | 数量 | 状态 |
   |------|------|------|
   | 教程 | 2 篇 | ✅ |
   | 指南 | 5 篇 | ✅ |
   | 参考 | 3 篇 | ⚠️ 缺少 API 文档 |
   | 解释 | 1 篇 | ✅ |

   ### 📅 新鲜度
   | 文档 | 最后更新 | 状态 |
   |------|----------|------|
   | docs/guides/deploy.md | 2 天前 | ✅ |
   | docs/reference/api.md | 30 天前 | ⚠️ 代码有变更 |
   | docs/tutorials/start.md | 60 天前 | ⚠️ 可能需要审查 |

   ### 📝 待办事项
   - [ ] docs/tutorials/getting-started.md:45 - TODO: 添加截图
   - [ ] docs/reference/config.md:12 - TODO: 补充环境变量说明
   - [ ] docs/guides/auth.md:28 - [待补充]: OAuth 流程

   ### 💡 建议
   1. 为 `src/api/` 模块添加 API 参考文档
   2. 审查超过 30 天未更新的文档
   3. 完成 3 个待办事项
   ```

---

## 参考文件

执行任务时，请参考以下文件获取详细信息：
- `${CLAUDE_PLUGIN_ROOT}/skills/docs/templates/` - 各类文档模板
- `${CLAUDE_PLUGIN_ROOT}/skills/docs/templates/docsrc-template.json` - 配置文件模板
- `${CLAUDE_PLUGIN_ROOT}/skills/docs/reference/style-guide.md` - 文档写作规范
