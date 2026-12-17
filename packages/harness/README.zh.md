# AI代码审查与Git拆分提交 · ClaimDiff（DeepSeek Harness 原生插件）

**AI Agent 一次改几十个文件、上千行代码，传统按文件平铺的 Git Review 工具早已力不从心。**  
**ClaimDiff** 专为 Agent 编程打造：在 **DeepSeek Harness 文档预览工具栏** 新增一键入口，围绕 Agent 输出的**每一个优化点与功能项自动聚合全部代码修改**，在右侧分栏生成按意图组织的**可点击改动导读**，成倍提升 Code Review 效率：

![ClaimDiff 演示](https://www.zhiyuanv.com/gifs/demo-claimdiff-zh.gif)

- **点击功能点直看对应代码**：按功能模块聚合零散的 `git diff`，点哪项看哪项，告别跨十几个文件来回翻找。
- **自动揪出漏改与暗改**：总结里说了但代码没改（虚报）、代码改了但总结只字未提（暗改）、或改了同文件里未声明的函数，全部自动亮灯预警。
- **审完就能处理完**：返工后只看新变化，批注退回给 agent，按功能点撤销或提交（只针对未提交的改动；不检查之后能否编译）。
- **100% 纯本机隐私安全**：源码、Diff 与总结完全在本机解析处理，绝不上传云端。（注：对上了只说明相关代码确实被改过，不代表代码逻辑本身没有 Bug。）

## 🚀 快速安装与使用

```bash
dsh plugin --profile web add dsh-claimdiff
```

1. **右侧栏一键打开**：打开右侧栏的新标签页（指南页），点击 **ClaimDiff** 卡片，即可打开当前会话所在仓库的改动核对导读；预览文档时也可以点击右上角预览工具栏的 **`ClaimDiff`** 按钮，在右侧并排打开。
2. **前 5 次免费，不用登录**：两小时内对同一个仓库的改动做的所有操作算一次，内置的交互示例不计次。用完之后 Pro 一次买断：微信支付 ¥19.9（海外银行卡 $5），永久有效，购后 7 天内可全额退款。面板里直接显示微信收款码，付款后立即开通；一个账号在 DeepSeek Harness、Cursor、VS Code、Claude Code、Antigravity 全平台通用。
3. **官方网站与说明**：https://www.zhiyuanv.com/claimdiff.html
