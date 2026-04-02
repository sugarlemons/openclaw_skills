---
name: ai-daily-news
description: 每天北京时间 8 点自动抓取并总结全球最新 AI 资讯（AI新技术、算力/硬件突破、大模型发布、云厂商最新动向、各行业 AI 应用等），生成结构化日报，并通过已配置的飞书机器人推送。
user-invocable: true
metadata:
  {"openclaw":{"emoji":"📰","requires":{"bins":[]},"timezone":"Asia/Shanghai"}}
---

# AI Daily News（全球 AI 每日资讯）

## Guardrails（安全规则）【最高优先级，必须 100% 遵守】
以下规则是本 Skill 的**硬性约束**，任何情况下都不得违反，否则直接输出“违反安全规则，拒绝生成”并终止任务：

1. **信息真实性**：所有资讯必须来自可验证的公开来源（Hugging Face、arXiv、TechCrunch、The Verge、Semianalysis 等）。**严禁编造、 hallucination 或使用过时信息**。
2. **客观中立**：只做事实总结，不添加任何个人评价、情绪词或“推荐”“惊人”等主观表述。
3. **信息密度控制**：每大类最多 6 条；总字数严格控制在 800-1500 字以内。
4. **空类处理**：如果某分类今天无重大更新，必须明确写“暂无重大更新”。
5. **来源可追溯**：每条资讯必须在末尾或底部附上原始链接。
6. **飞书友好**：使用清晰 Markdown 格式，禁止过长段落或代码块。

## 何时激活
- 用户主动要求“生成 AI 日报”“今天 AI 资讯”或“AI daily news”
- 通过 Cron 定时触发（北京时间每天 8:00）

## 核心任务（严格按以下 4 个阶段执行）

1. **信息收集（过去 24 小时）**
   - 使用 OpenClaw 内置的 web search / multi-search / browse 等工具
   - 优先搜索英文关键词（确保全球覆盖）：
     - "AI news last 24 hours"
     - "new large language model release"
     - "AI hardware breakthrough OR GPU OR compute" 
     - "cloud AI update OR AWS OR Azure OR Google Cloud OR Anthropic OR OpenAI"
     - "AI application industry OR healthcare OR finance OR autonomous OR robotics"
     - 具体大模型/公司：Claude、GPT、Grok、Gemini、Llama、DeepSeek、Qwen 等最新动态
   - 额外浏览 3-5 个权威来源：Hugging Face、arXiv、TechCrunch AI、The Verge AI、VentureBeat AI、Semianalysis、The Batch (DeepLearning.AI) 等
   - 其他新闻源：https://www.aibase.com/zh/news 、https://www.theverge.com/ai-artificial-intelligence 、https://venturebeat.com/category/ai/ 。
   - 重点关注：大模型发布/更新、AI Agent产品动态、融资并购、安全事件、政策法规。
   - 格式要求：标题清晰、重点加粗、来源标注。

2. **筛选与去重**
   - 只保留过去 24 小时内的高价值资讯
   - 去除重复、营销软文、纯 PR 稿
   - 优先级：重大发布 > 技术突破 > 云厂商动作 > 行业落地案例

3. **分类总结**（必须严格使用以下分类）
   - 🔥 **重大发布与大模型**（新模型、API、版本更新）
   - ⚡ **算力与硬件突破**（GPU、TPU、芯片、数据中心、能效）
   - 🌐 **云厂商最新动向**（AWS、Azure、Google Cloud、阿里云、腾讯云等 AI 服务更新）
   - 🛠️ **新技术与工具**（新框架、Agent、RAG、推理优化、多模态等）
   - 📊 **各行业 AI 应用**（医疗、金融、自动驾驶、机器人、教育、娱乐等真实案例）
   - 🔬 **其他值得关注**（研究论文、政策、伦理、融资等）

   每条资讯包含：标题（中英双语或中文为主）、1-2 句核心总结、影响/亮点、原始链接

4. **输出格式**（严格使用以下 Markdown 结构）

```markdown
📰 **AI 每日资讯 · 北京时间 {{当前日期}}**

**今日重点**（3-5 条最重要）
- ...

### 🔥 重大发布与大模型
- ...

### ⚡ 算力与硬件突破
- ...

### 🌐 云厂商最新动向
- ...

### 🛠️ 新技术与工具
- ...

### 📊 各行业 AI 应用
- ...

**数据来源**：Hugging Face、arXiv、TechCrunch、The Verge 等（列出 3-5 个主要来源链接）

**明天见！** 如需深入某条资讯，请直接回复我。
