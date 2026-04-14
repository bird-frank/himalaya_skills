# Himalaya Skill

一个专为 AI Agent 设计的 Himalaya CLI 邮件客户端技能，提供完整的邮件查询、撰写、管理功能支持。

## 功能特性

- 📧 **邮件查询**: 支持完整的 Himalaya Query DSL，包括过滤、排序、分页
- ✍️ **邮件撰写**: 新建、回复、转发邮件，支持模板和附件
- 🏷️ **邮件管理**: 标志管理、文件夹操作、多账户支持
- 📚 **完整文档**: 内置 Query DSL 详细参考文档

## 安装方式

### 方式一：OpenClaw 安装（推荐）

在 OpenClaw 中添加此技能：

```bash
# 通过 Git 仓库添加
openclaw skill add https://github.com/your-org/himalaya-skill

# 或者直接添加本地路径
openclaw skill add /path/to/himalaya-skill
```

### 方式二：通用 Agent Skill 安装

#### 1. 克隆仓库

```bash
git clone https://github.com/your-org/himalaya-skill.git
```

#### 2. 复制到技能目录

根据你使用的 Agent 平台，将 `skills/himalaya-skill` 目录复制到对应的技能目录：

**Claude Code:**
```bash
cp -r skills/himalaya-skill ~/.claude/skills/
```

**OpenCode:**
```bash
cp -r skills/himalaya-skill ~/.opencode/skills/
# 或项目本地
mkdir -p .opencode/skills
cp -r skills/himalaya-skill .opencode/skills/
```

**Copilot CLI:**
```bash
cp -r skills/himalaya-skill ~/.cache/opencode/skills/
```

**自定义路径:**
```bash
# 复制到任意位置，然后在配置中指定路径
cp -r skills/himalaya-skill /your/custom/skills/path/
```

#### 3. 验证安装

安装完成后，Agent 应该能够识别并自动使用此 skill。你可以通过以下方式验证：

```
# 询问 Agent 关于 Himalaya 的用法
"怎么用 himalaya 查看未读邮件？"
"himalaya 如何搜索邮件？"
```

## 前置要求

在使用此 skill 之前，你需要：

1. **安装 Himalaya CLI**
   ```bash
   # macOS
   brew install himalaya
   
   # Linux (使用 cargo)
   cargo install himalaya
   
   # 其他安装方式见官方文档
   ```

2. **配置 Himalaya**
   ```bash
   # 运行配置向导
   himalaya account configure <account-name>
   ```
   或手动编辑 `~/.config/himalaya/config.toml`

## 目录结构

```
himalaya-skill/
├── SKILL.md                    # 技能主文档（Agent 读取）
├── README.md                   # 本文件
├── references/
│   └── query_dsl.md           # Query DSL 详细参考
└── skill.yaml                 # 技能元数据（可选）
```

## 使用示例

安装后，Agent 会自动在以下场景触发此 skill：

```
用户: "列出我的未读邮件"
→ Agent 使用 himalaya envelope list "not flag seen"

用户: "搜索主题包含'周报'的邮件"
→ Agent 使用 himalaya envelope list subject 周报

用户: "给 team@example.com 发邮件"
→ Agent 使用 himalaya message write --to team@example.com

用户: "把邮件 42 标记为已读"
→ Agent 使用 himalaya flag add 42 seen
```

## Query DSL 速查

| 条件 | 示例 |
|------|------|
| 日期 | `date 2025-04-12` |
| 日期范围 | `after 2025-04-01 and before 2025-04-11` |
| 发件人 | `from alice@example.com` |
| 主题 | `subject "会议通知"` |
| 正文 | `body 项目进度` |
| 标志 | `flag seen` / `not flag deleted` |
| 排序 | `order by date desc` |

完整 Query DSL 文档见 `references/query_dsl.md`

## 常用命令

```bash
# 列出邮件
himalaya envelope list
himalaya envelope list -f INBOX --page 1 --page-size 20

# 搜索邮件
himalaya envelope list "from boss@example.com and subject 周报"
himalaya envelope list "after 2025-04-01 order by date desc"

# 撰写邮件
himalaya message write --to "recipient@example.com" --subject "Hello"

# 回复/转发
himalaya message reply 42
himalaya message reply 42 --all
himalaya message forward 42 --to "someone@example.com"

# 管理标志
himalaya flag add 42 seen flagged
himalaya flag remove 42 seen

# 管理文件夹
himalaya folder list
himalaya folder add MyFolder
```

## 故障排除

### Agent 没有触发 skill

- 确认 skill 已正确安装到 Agent 的技能目录
- 检查 skill 目录结构完整（SKILL.md 必须存在）
- 尝试重启 Agent

### Himalaya 命令失败

- 确认 Himalaya CLI 已安装: `himalaya --version`
- 确认已配置账户: `himalaya account list`
- 检查配置文件权限: `~/.config/himalaya/config.toml`

### 查询语法错误

- 包含空格的查询需要用引号包裹
- 注意运算符优先级: `not` > `and` > `or`
- 复杂查询建议使用括号明确优先级

## 参考链接

- [Himalaya 官方仓库](https://github.com/pimalaya/himalaya)
- [Himalaya 文档](https://pimalaya.org/himalaya/)
- [IMAP SEARCH 规范](https://datatracker.ietf.org/doc/html/rfc3501#section-6.4.4)

## 许可证

MIT License
