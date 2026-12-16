# 04 Evidence and Conflicts

## 信息性质与状态分离
- `Fact`：有证据的事实；`Decision`：已作出的选择；`Hypothesis`：待验证假设；`Inference`：有依据的解释；`Experience`：带适用条件的实践经验。
- `Pending` / `Active` / `Disputed` / `Superseded` / `Archived` / `Rejected` 与信息性质相互独立。用户批准保存假设也不能把未验证假设变成事实。

## 判断与冲突处理
- 工程状态以实际代码、配置和运行记录为准；科研事实以原始证据、协议和复现质量为准。
- 冲突未解时保留最后可信版本，说明争议范围、各方证据及最小判别方法，在 `Review Queue` 标记 `Disputed`，不擅自改写原结论。
- 核实并获批后更新唯一正式位置；旧结论被替代时保留依据并指向新版本，不得制造多个有效副本。
