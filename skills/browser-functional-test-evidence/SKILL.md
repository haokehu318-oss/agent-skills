---
name: browser-functional-test-evidence
description: Use when designing, debugging, or reviewing browser functional tests with Selenium or similar drivers, especially when dynamic controls, iframes, Shadow DOM, tabs, or mismatched screenshots affect reproducibility.
---

# 浏览器功能测试证据

1. 把需求映射到可独立执行的用例。记录用例 ID、初始状态、输入组合、可观察的业务预期和证据时点。动态值按需求核对格式、关系、归属或受控样本。每次执行前恢复必要的会话、草稿和筛选条件。
2. 先用一个代表用例打通动作、断言和证据。显式等待实际业务状态更新，避免仅等待同名旧元素继续存在。受控输入先替换并验证最终值；下拉选择后验证实际选择项。
3. 定位前核对当前顶层页面、窗口、iframe 和开放的 Shadow DOM。用稳定的业务标记识别新窗口，避免取句柄列表的最后一个。进入 iframe 后退出再操作外层控件。瞬时提示用明确的等待条件，在出现时抓取。
4. 成功断言绑定本轮输入及本轮结果。示例：订单列表从「待处理」切至「已完成」，截图前校验选中的筛选项、加载完成及结果中状态。重复运行使用各自的证据目录，失败截图另标为诊断材料。
5. 交付时按用例 ID 核对需求、测试节点、结果、截图内容和本次运行标识。执行通过而截图显示旧筛选或错误窗口时，证据仍待补。仅设计用例时保留待执行状态。持续依赖错误时留日志和受影响用例，按实际结果报告。
