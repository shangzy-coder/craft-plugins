# 文档写作规范

基于 Google Developer Documentation Style Guide 的精简版指南。

## 核心原则

1. **使用第二人称** - 中文用 "你"，英文用 "you"（不用 "用户" 或 "the user"）
2. **主动语态** - "点击按钮" 而不是 "按钮应该被点击"
3. **现在时** - "系统创建..." 而不是 "系统将会创建..."
4. **简洁清晰** - 去掉冗余词汇
5. **友好对话** - 像和朋友说话一样

## 示例对比

### 好的写法

```markdown
## 部署你的应用

部署应用的步骤：

1. 打开部署设置。
2. 点击 **立即部署**。
3. 等待部署完成。

你的应用现在可以通过 `https://your-app.example.com` 访问。
```

### 不好的写法

```markdown
## 应用程序的部署

用户可以通过以下步骤来部署应用程序：

1. 部署设置应该被用户打开。
2. "立即部署"按钮应该被点击。
3. 用户应该等待部署过程完成。

应用程序将会在该 URL 上可用。
```

## 常用术语规范

| 推荐 | 避免 | 说明 |
|------|------|------|
| "点击 **保存**" | "点击一下保存" | 简洁直接 |
| "输入你的邮箱" | "请您输入邮箱地址" | 避免过度礼貌 |
| "参见 API 文档" | "请参阅 API 文档" | 使用简单动词 |
| "例如" | "e.g." | 使用中文表达 |
| "即" | "i.e." | 使用中文表达 |

## Markdown 格式规范

### 标题

- 使用 ATX 风格 (`#`) 而不是 Setext 风格
- 标题不要跳级（`#` → `##` → `###`）
- 标题前后各空一行

### 代码块

- 始终指定语言：` ```javascript ` 而不是 ` ``` `
- 行内代码用于：文件名、命令、变量名、键值

### 列表

- 有序列表用于步骤
- 无序列表用于项目集合
- 列表项首字母大写，结尾不加句号（除非是完整句子）

### 链接

- 使用描述性链接文本：`[API documentation](link)` 而不是 `[click here](link)`
- 相对链接用于内部文档
- 检查所有链接是否有效

## Commit Message 规范

遵循 Conventional Commits：

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Type 类型

| Type | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 文档变更 |
| `style` | 代码格式 |
| `refactor` | 重构 |
| `perf` | 性能优化 |
| `test` | 测试相关 |
| `build` | 构建系统 |
| `ci` | CI/CD 配置 |
| `chore` | 其他杂项 |

## CHANGELOG 规范

遵循 Keep a Changelog：

| 分类 | 说明 | 来源 |
|------|------|------|
| Added | 新功能 | feat |
| Changed | 功能变更 | feat, refactor |
| Fixed | Bug 修复 | fix |
| Security | 安全修复 | security 相关 |
| Deprecated | 即将废弃 | - |
| Removed | 已删除功能 | - |

### CHANGELOG 写作原则

1. **面向用户** - 用用户能理解的语言
2. **简洁明了** - 每条变更一句话说清楚
3. **突出重点** - 重要变更放在前面
4. **链接 Issue** - 关联相关 issue 编号

## 检查清单

### 文档检查（中文）

- [ ] 使用第二人称 ("你")
- [ ] 主动语态
- [ ] 现在时
- [ ] 简洁清晰
- [ ] 包含代码示例
- [ ] Markdown 格式正确
- [ ] 链接有效

### Documentation Checklist (English)

- [ ] Use second person ("you")
- [ ] Active voice
- [ ] Present tense
- [ ] Clear and concise
- [ ] Include code examples
- [ ] Correct Markdown formatting
- [ ] Valid links

### Commit 检查

- [ ] 使用正确的 type
- [ ] 描述清晰简洁
- [ ] 使用现在时、祈使句
- [ ] 关联相关 issue

## 语言选择指南

### 何时使用中文
- 面向中文用户的产品文档
- 内部开发文档
- 中文开源项目

### 何时使用英文
- 面向国际用户的产品文档
- 开源项目（推荐）
- API 参考文档（技术术语更精确）

### 混合语言规范
- 技术术语保持英文（如 API、HTTP、JSON）
- 代码示例中的注释与文档语言一致
- 文件名使用英文（如 `getting-started.md`，不用 `入门指南.md`）
