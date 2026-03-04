---
name: analyze_latest_commit
description: 'Analyze the latest commit of a GitHub repository and review its code quality, potential bugs, and security vulnerabilities.'
metadata:
  {
    "openclaw": { "emoji": "🔍", "requires": { "anyBins": ["git", "gh"] } },
  }
---

# Skill: Analyze Latest Commit (代码质量与安全审查)

## 1. 基础信息 (Meta)
- **Skill Name**: `analyze_latest_commit`
- **Description**: 获取指定代码仓库的最新一次 Commit 增量代码 (Diff)，并利用 LLM 分析其代码质量、潜在 Bug 和安全漏洞。
- **Version**: 1.0.0

## 2. 触发意图 (Triggers)
当用户的自然语言输入匹配以下模式或意图时，激活此 Skill：
- "帮我 review 一下最新代码"
- "检查安全漏洞"
- "分析最近一次提交的质量"
- "进行代码审计"
- "审查代码"
- "检查代码质量"

## 3. 参数定义 (Parameters)
| 参数名 | 数据类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `repo_url` | string | 是 | - | Git 仓库的完整 URL（支持 GitHub/Gitee/GitLab 等） |
| `branch` | string | 否 | main | 要分析的目标分支名称 |
| `username` | string | 否 | - | Git 账户用户名（用于访问私有仓库） |
| `password` | string | 否 | - | Git 密码或 Personal Access Token (PAT) |

## 4. 执行步骤 (Workflow)

### Step 1: 克隆/更新仓库

```bash
# 创建临时目录
REVIEW_DIR=$(mktemp -d)
cd $REVIEW_DIR

# 如果提供了认证信息，构建带认证的 URL
if [ -n "$username" ] && [ -n "$password" ]; then
  # 提取协议和域名
  PROTOCOL=$(echo "$repo_url" | sed -n 's/^\(.*:\/\/\).*/\1/p')
  DOMAIN=$(echo "$repo_url" | sed "s|$PROTOCOL||" | cut -d'/' -f1)
  PATH_PART=$(echo "$repo_url" | sed "s|$PROTOCOL$DOMAIN||")
  AUTH_URL="${PROTOCOL}${username}:${password}@${DOMAIN}${PATH_PART}"
  git clone --depth 2 --branch "$branch" "$AUTH_URL" .
else
  git clone --depth 2 --branch "$branch" "$repo_url" .
fi
```

### Step 2: 获取最新 Commit 的 Diff

```bash
# 获取最新 commit 信息
LATEST_COMMIT=$(git log -1 --format="%H %s")
echo "Latest Commit: $LATEST_COMMIT"

# 获取 diff（与上一个 commit 对比）
git diff HEAD~1 HEAD > /tmp/latest_diff.txt

# 获取变更文件列表
git diff --name-only HEAD~1 HEAD
```

### Step 3: 分析代码

将 diff 内容提供给 LLM 进行分析，重点关注：

**代码质量检查：**
- 代码风格一致性
- 命名规范
- 注释完整性
- 函数/方法复杂度
- 代码重复

**潜在 Bug 检查：**
- 空指针引用
- 边界条件
- 异常处理
- 资源泄漏
- 并发问题

**安全漏洞检查：**
- SQL 注入
- XSS 跨站脚本
- CSRF 跨站请求伪造
- 敏感信息泄露
- 不安全的依赖
- 硬编码凭证

### Step 4: 生成报告

输出结构化的审查报告：

```markdown
# 代码审查报告

## 📋 基本信息
- **仓库**: [repo_url]
- **分支**: [branch]
- **Commit**: [commit_hash] - [commit_message]
- **审查时间**: [timestamp]

## 🔴 严重问题 (Critical)
[必须立即修复的问题]

## 🟠 重要问题 (High)
[需要尽快处理的问题]

## 🟡 一般问题 (Medium)
[建议改进的地方]

## 🟢 轻微建议 (Low)
[可选的优化建议]

## ✅ 优点
[代码中值得肯定的部分]

## 📊 总结
[整体评价和建议]
```

## 5. 使用示例

### 示例 1: 分析公开仓库

```
用户: 帮我 review 一下 torvalds/linux 的最新提交
```

执行:
```bash
cd $(mktemp -d)
git clone --depth 2 https://github.com/torvalds/linux.git .
git diff HEAD~1 HEAD
```

### 示例 2: 分析私有仓库

```
用户: 用账户 kangxiaoguang 审查 http://git.example.com/team/project 的最新代码
```

执行:
```bash
cd $(mktemp -d)
git clone --depth 2 http://kangxiaoguang:TOKEN@git.example.com/team/project.git .
git diff HEAD~1 HEAD
```

## 6. 注意事项

1. **安全性**: 
   - 不要在日志中泄露密码/Token
   - 使用临时目录，分析完成后清理
   - 对敏感仓库建议使用 SSH 密钥认证

2. **性能**:
   - 使用 `--depth 2` 只克隆最近2次提交，加快速度
   - 对于大型仓库，可能需要限制分析的文件数量

3. **准确性**:
   - LLM 分析仅供参考，需要人工确认
   - 复杂的业务逻辑需要结合上下文理解

## 7. 清理工作

```bash
# 分析完成后清理临时目录
rm -rf $REVIEW_DIR
rm -f /tmp/latest_diff.txt
```

---

## 📝 Prompt 模板

当使用此 Skill 时，向 LLM 发送的 Prompt 模板：

```
你是一位资深代码审查专家。请分析以下 Git Diff，从代码质量、潜在 Bug 和安全漏洞三个维度进行审查。

## 变更信息
- Commit: {commit_hash}
- Message: {commit_message}
- 变更文件: {changed_files}

## Diff 内容
```diff
{diff_content}
```

请按以下格式输出审查结果：
1. 严重问题 (必须立即修复)
2. 重要问题 (需要尽快处理)
3. 一般建议 (可选改进)
4. 优点 (值得肯定的地方)
5. 总体评价
```
