# agent 社会学模拟：LLM 智能体经济行为实验复现

复现 Horton "Homo Silicus" 路线的 LLM 智能体经济行为实验：用大语言模型扮演带有人格特征的智能体，跑经典行为经济学实验，看它们的行为像不像人类。

- 主模型：DeepSeek（`deepseek-chat`，实测解析为 `deepseek-flash`）
- 复现模型：Gemini（`gemini-3.8-flash`）
- 统一设置：temperature 1.0，seed 20261105，每臂 n=200
- 批次计划见 `batch_plan.json`

## 已跑完的批次（2026-11-30）

| 批次 | 模型 | 内容 | 臂数 | 行数 | 解析成功 |
|------|------|------|------|------|----------|
| D1 | DeepSeek | 出厂测试 + 现状偏见 + 雇佣替代 | 15 | 3,000 | 3,000 |
| G1 | Gemini | 复核 D1 核心 5 臂 | 5 | 1,000 | 991 |
| D2 | DeepSeek | Oprea 四重模式 + 数学能力 persona | 24 | 4,800 | 4,781 |
| D3 | DeepSeek | 志愿 + 搬运 + 结算 | 24 | 4,800 | 4,798 |
| D4 | DeepSeek | 中间价 + 无锚禀赋 + 奖金 47 | 15 | 3,000 | 2,998 |
| 合计 | | | 83 | 16,600 | 16,568 |

解析失败共 32 行：G1 雪铲 9 行（4.5%），D2 共 19 行（0.4%），D3 2 行，D4 2 行，失败行不计入分析。

## 数据

- `data/d1_deepseek/`：D1，15 个文件
- `data/g1_gemini/`：G1，5 个文件
- `data/d2_deepseek/`：D2，24 个文件（Oprea 8 臂 + 数学能力 strong/weak 各 8 臂）
- `data/d3_deepseek/`：D3，24 个文件（志愿 8 臂 + 搬运 8 臂 + 结算 8 臂）
- `data/d4_deepseek/`：D4，15 个文件（中间价 8 臂 + 无锚禀赋 3 臂 + 奖金 47 的 4 臂）
- 每行是一条 JSON，含 persona、prompt 回复和解析结果；详见 `SUMMARY.md`

## 关键结果（详见 SUMMARY.md）

- 独裁者：DeepSeek 均值 25.8，Gemini 27.9；Gemini 给 50 的占 49%，DeepSeek 只有 18%
- 最后通牒 20 元：DeepSeek 拒绝率 2%，Gemini 38%，人类基线约 50%——这是最大的复现差异
- 禀赋效应：两模型 WTA/WTP 都是约 1.22–1.23，复现得很干净
- 雪铲：DeepSeek 认为不公平 46%，Gemini 58%，人类基线 82%
- Oprea（D2）：数学能力弱的 persona 会高估低期望值彩票（gain_low 确定性等价 15.4 vs 期望值 5）；数学能力强的 persona 在 lottery loss_high 上确定性等价掉到 28.4（期望值 45），是值得注意的异常
- 志愿（D3）：DeepSeek 在 l_dom 两臂偏 L，与 Gemini 的 C 99% 完全相反
- 结算（D3）：app-vs-dep 效应 +32.7（Gemini 是 +49.2）；spread 效应只有 +2.2（Gemini 是 +27.4）
- 无锚禀赋（D4）：WTA/WTP 1.07，低于经典禀赋的 1.23
- 奖金 47（D4）：低 EV 格子再次膨胀（gain_low 13.7、loss_low 17.3 vs 期望值 5），与 D2 一致
