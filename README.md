# Auto Bounty Hunter 🤖💰

自动寻找和完成GitHub Bounty的AI工具。

## 功能

✅ **自动搜索** - 自动搜索GitHub上带bounty标签的任务
✅ **智能分析** - 自动分析任务难度、奖励金额、技能要求
✅ **自动认领** - 一键认领任务
✅ **自动完成** - 自动化完成简单的bug修复、文档完善等任务
✅ **状态追踪** - 跟踪已提交PR的审核状态

## 安装

```bash
pip install requests
```

## 使用方法

```python
from auto_bounty_hunter import AutoBountyHunter

# 初始化
hunter = AutoBountyHunter(github_token="your-github-token")

# 搜索赏金任务
bounties = hunter.search_bounties(max_results=20)

# 分析任务
for bounty in bounties:
    analysis = hunter.analyze_bounty(bounty)
    print(f"任务: {analysis['title']}, 奖励: {analysis['reward']} tokens")

# 认领任务
hunter.claim_bounty("https://github.com/owner/repo/issues/123")

# 查看已提交的PR
pending = hunter.get_pending_bounties()
```

## 支持的任务类型

- 🐛 Bug 修复
- 📝 文档完善
- 🔧 小功能开发
- 📚 API 文档编写
- 🌐 国际化翻译

## 配置

| 参数 | 说明 |
|------|------|
| github_token | GitHub Personal Access Token |
| max_results | 搜索结果数量 |
| keywords | 搜索关键词 |

## 示例

```bash
python auto_bounty_hunter.py
```

输出：
```
🔍 搜索赏金任务...

📋 找到的任务:

1. Fix login page bug on mobile
   💰 奖励: 50 tokens
   ⚡ 难度: easy
   🔧 技能: javascript, bug, fix
   🔗 https://github.com/owner/repo/issues/1

2. Add Spanish translation
   💰 奖励: 30 tokens
   ⚡ 难度: easy
   🔧 技能: translation
   🔗 https://github.com/owner/repo/issues/2
```

## 项目结构

```
├── auto_bounty_hunter.py    # 主程序
├── README.md                # 文档
└── examples/                # 使用示例
```

## 技术栈

- Python 3.8+
- GitHub API v3
- Requests

## 开发计划

- [ ] 支持更多平台 (Gitcoin, Bountysource)
- [ ] 智能代码生成 (集成AI)
- [ ] 自动测试代码
- [ ] 自动提交PR
- [ ] 实时通知功能

## 贡献

欢迎提交PR和Issue！

## 许可证

MIT License
