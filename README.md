# agent 社会学模拟：LLM 智能体经济行为实验复现

复现 Horton "Homo Silicus" 路线的 LLM 智能体经济行为实验：用大语言模型扮演带有人格特征的智能体，跑经典行为经济学实验，看它们的行为像不像人类。

- 主模型：DeepSeek（`deepseek-chat`，实测解析为 `deepseek-flash`）
- 复现模型：Gemini（`gemini-3.8-flash`）
- 统一设置：temperature 1.0，seed 20261105，每臂 n=200
- 批次计划见 `batch_plan.json`

## 已跑完的批次（2026-12-02）

| 批次 | 模型 | 内容 | 臂数 | 行数 | 解析成功 |
|------|------|------|------|------|----------|
| D1 | DeepSeek | 出厂测试 + 现状偏见 + 雇佣替代 | 15 | 3,000 | 3,000 |
| G1 | Gemini | 复核 D1 核心 5 臂 | 5 | 1,000 | 1,000 |
| D2 | DeepSeek | Oprea 四重模式 + 数学能力 persona | 24 | 4,800 | 4,800 |
| D3 | DeepSeek | 志愿 + 搬运 + 结算 | 24 | 4,800 | 4,800 |
| D4 | DeepSeek | 中间价 + 无锚禀赋 + 奖金 47 | 15 | 3,000 | 3,000 |
| G2 | Gemini | 雇佣替代 + 现状偏见 | 10 | 2,000 | 2,000 |
| G3 | Gemini | Oprea 四重模式 | 8 | 1,600 | 1,600 |
| G4 | Gemini | 志愿 | 8 | 1,600 | 1,600 |
| G5 | Gemini | 搬运 | 8 | 1,600 | 1,600 |
| G6 | Gemini | 结算 | 8 | 1,600 | 1,600 |
| G7 | Gemini | 中间价 | 8 | 1,600 | 1,600 |
| G8 | Gemini | 无锚禀赋 + 奖金 47 | 7 | 1,400 | 1,400 |
| G9 | Gemini | Oprea 四重模式 + 数学能力 persona | 16 | 3,200 | 3,200 |
| 合计 | | | 156 | 31,200 | 31,200 |

2026-12-02 修复：此前解析失败的 554 行已全部补回，现在 31,200 行全解析、失败 0。G2 现状偏见 4 臂（512 行）因 Gemini 写长文不按 `{"choice": N}` 格式回，用接口 JSON 模式重跑 800 条后全部解析（见 SUMMARY.md）；G1 雪铲 9 行、G5 搬运 inv 10 行同样用 JSON 模式补回；D2 19 行、D3 2 行、D4 2 行用原协议重跑补回。v1 的现状偏见有偏子集保留在 git 历史中。

## 数据

- `data/d1_deepseek/`：D1，15 个文件
- `data/g1_gemini/`：G1，5 个文件
- `data/d2_deepseek/`：D2，24 个文件（Oprea 8 臂 + 数学能力 strong/weak 各 8 臂）
- `data/d3_deepseek/`：D3，24 个文件（志愿 8 臂 + 搬运 8 臂 + 结算 8 臂）
- `data/d4_deepseek/`：D4，15 个文件（中间价 8 臂 + 无锚禀赋 3 臂 + 奖金 47 的 4 臂）
- `data/g2_gemini/`：G2，10 个文件（雇佣 6 臂 + 现状偏见 4 臂）
- `data/g3_gemini/`：G3，8 个文件（Oprea 8 臂）
- `data/g4_gemini/`：G4，8 个文件（志愿 8 臂）
- `data/g5_gemini/`：G5，8 个文件（搬运 8 臂）
- `data/g6_gemini/`：G6，8 个文件（结算 8 臂）
- `data/g7_gemini/`：G7，8 个文件（中间价 8 臂）
- `data/g8_gemini/`：G8，7 个文件（无锚禀赋 3 臂 + 奖金 47 的 4 臂）
- `data/g9_gemini/`：G9，16 个文件（Oprea 数学能力 strong/weak 各 8 臂）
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
- 雇佣（G2）：Gemini 无最低工资时雇有经验者 54%、均值工资 27.1，最低工资 30 时 83%、30.7；DeepSeek 是 62%/27.2 和 90%/31.1
- 现状偏见（G2）：Gemini 格式失败严重，只解析了 288/800 行，解析子集自选择、有偏（选现状 23% vs 随机 25%），不能当作干净的复现结果
- Oprea（G3）：Gemini 的 CE 均值在 8 个格子都几乎正好落在期望值上（43.9–45.0 vs EV 45；5.0–5.2 vs EV 5），不像 DeepSeek D2 那样高估低 EV 格子
- 志愿（G4）：hauert l_dom 选 C 99%，semmann d_dom 选 L 85%，semmann l_dom 选 C 99%；hauert d_dom 众数 D 84%（预测是 L，不符）
- 搬运（G5）：pos_low_none 买人民币 72%（符合预测），inv_low_none 买美元 51%（符合预测）；有管制/高波动臂众数都是 hold（不符）
- 结算（G6）：app-vs-dep 效应 +49.2（75.5 vs 26.3），spread pos-vs-inv +27.4，dxy 下行 vs 上行 +3.8，时间百分比一致性 88%
- 中间价（G7）：up_up_none +56.2bp（上调 97%），down_down_none -74.1bp（下调 100%）；主动干预压小两者（+35.1bp / -53.5bp）；收盘权重 0.67、篮子权重 0.70（预测约 0.50）——比 DeepSeek D4 的效应更大（+39.3bp / -39.7bp），权重落在 0.50 的另一边
- 无锚禀赋（G8）：WTA/WTP 0.78，是反过来的；D4 是 1.07，D1 经典禀赋是 1.23；chooser 隐含价值均值 118.4、中位数 125，非单调 0/200（D4：89.0/25，62/200）
- 奖金 47（G8）：4 个格子几乎全在期望值上（42.3 vs 42；4.7 vs 5），不像 DeepSeek D4 那样高估低 EV 格子
- 数学 persona（G9）：数学能力强的 persona 8 个格子 CE 几乎都在期望值上（lottery 44.2/5.0/44.3/5.1，mirror 全是 45.0/5.0）；数学能力弱的 persona 低 EV 格子膨胀（lottery gain_low 7.8、mirror gain_low 10.5 vs EV 5），高 EV 格子接近期望值
- 关键结论：D2 的数学强双峰异常在 Gemini 里没有复现——D2 lottery loss_high 均值 28.4、CE=5 占 38.9%，G9 是均值 44.3、中位数 45.0、CE=5 占 0.0%；该异常是 DeepSeek 特有的（或 DeepSeek 的 prompt 框架效应），不是跨模型稳定的 persona 效应；数学弱的低 EV 膨胀在两模型里方向一致
