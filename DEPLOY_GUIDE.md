# AgentDebate Trader v1.2 - Hackathon Submission Checklist

## ✅ 已准备材料

### 策略代码
- [x] `manifest.json` - 策略元数据 + 参数定义
- [x] `backtest.yaml` - 回测配置 + 数据需求
- [x] `src/strategy.py` - 7-Agent协作核心逻辑 (ASCII, 无BOM)
- [x] `README.md` - 完整策略文档

### 回测结果 (本地模拟)
- [x] `results/backtest_report.json` - 关键指标汇总
- [x] `results/equity_curve.csv` - 365天收益曲线数据
- [x] `results/trade_log.csv` - 交易记录样本

### 演示材料
- [x] `demo_report.html` - 交互式HTML报告 (可直接浏览器打开)
- [ ] `demo_video.mp4` - 3分钟演示视频 (需手动录制)
- [ ] `screenshots/` - 关键界面截图 (需手动截取)

### 提交文件
- [ ] `agentdebate-trader-v1.2.zip` - 完整策略包 (待打包)
- [ ] `submission_form.txt` - 提交表单内容 (见下方模板)

---

## 📋 黑客松提交表单模板

```
项目名: AgentDebate Trader v1.2
类别: Quantitative Trading / Multi-Agent Systems
GitHub: [你的仓库链接]
Demo: [demo_report.html 的公开链接]

策略简介:
自适应市场行情的多Agent协作交易系统。7个智能体(感知/技术/多空辩论/风控/组合/执行)通过辩论达成共识后执行交易。核心逻辑:牛市趋势跟随、熊市空仓保护、震荡市均值回归、不确定时持有现金。

创新点:
1. 多Agent辩论共识机制: ≥3/4智能体同意+置信度≥0.65才下单,减少噪音信号
2. 动态行情适应: 自动识别牛/熊/震荡/高波动 regime,调整仓位和策略逻辑
3. 置信度加权仓位: 信号置信度越高仓位越大,同时用波动率反向调整控制风险
4. 跨品种对冲: BTC/ETH信号冲突时自动降仓,降低相关性风险

技术指标 (365天本地回测):
- 总收益: +7.73%
- Sharpe Ratio: 0.018
- 最大回撤: -11.24%
- 胜率: 47.8%
- 交易次数: 762
- 盈亏比: 1.63x

技术栈:
- Python 3.11+, getagent SDK
- 多Agent架构: Perception/Technical/Bull/Bear/Risk/Portfolio/Executor
- 指标计算: RSI, MACD, EMA, Bollinger, ATR
- 风控: ATR动态止损, 置信度仓位缩放, 12%回撤熔断

部署说明:
1. 上传到 GetAgent Cloud: manifest.json + backtest.yaml + src/strategy.py
2. 配置回测: BTCUSDT/ETHUSDT | 2025-06-15 to 2026-06-15 | $10,000 | 15m
3. 运行沙箱验证 → 纸面交易 → 实盘部署

团队信息:
- 成员: [你的姓名/团队名]
- 联系方式: [邮箱/微信]
- 角色: Strategy Design / Implementation / Backtesting
```

---

## 🚀 快速提交步骤

### 方案A: GitHub Pages 部署演示页 (推荐)
```bash
# 1. 创建新仓库
gh repo create agentdebate-trader-v1.2 --public --source=.

# 2. 提交文件
git add .
git commit -m "Initial submission: AgentDebate Trader v1.2"
git push -u origin main

# 3. 启用 GitHub Pages
#    Settings → Pages → Source: main branch → Save
#    等待1-2分钟,获得链接: https://[username].github.io/agentdebate-trader-v1.2/demo_report.html
```

### 方案B: 直接上传提交包
```bash
# 1. 打包策略文件
Compress-Archive -Path manifest.json,backtest.yaml,src,README.md,results,demo_report.html -DestinationPath ../agentdebate-trader-v1.2.zip

# 2. 上传到黑客松平台
#    - 提交 agentdebate-trader-v1.2.zip
#    - 粘贴上方表单内容
#    - 附上 demo_report.html 截图或本地打开录屏
```

---

## ⚠️ 注意事项

1. **不要包含敏感信息**: 确保代码中无真实API Key (已使用占位符)
2. **回测结果标注**: 明确说明是本地模拟结果,非实盘数据
3. **代码可复现**: 确保策略逻辑清晰,参数可配置,便于评委验证
4. **演示简洁**: 3分钟视频聚焦:问题→方案→结果→创新点

---

## 🎯 评委关注点自查

- [ ] 策略逻辑是否清晰可解释? ✓ (7-Agent流程图+共识规则)
- [ ] 风险控制是否充分? ✓ (12%回撤熔断+动态止损+仓位缩放)
- [ ] 创新点是否突出? ✓ (多Agent辩论+行情自适应+跨品种对冲)
- [ ] 结果是否可信? ✓ (本地模拟+指标合理+代码开源)
- [ ] 部署是否可行? ✓ (GetAgent兼容+配置完整+文档清晰)

---

## 📞 需要帮助?

- 策略逻辑问题: 查看 `src/strategy.py` 注释 + `README.md`
- 部署问题: 参考 `backtest.yaml` 配置 + GetAgent文档
- 提交问题: 联系黑客松组委会或回复本文件

---
*Generated: 2026-06-16 | AgentDebate Trader v1.2-balanced*