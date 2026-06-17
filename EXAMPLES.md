# 使用示例

## 示例 1：Skill 加载报告

当你向 Copilot 提问时，如果 AI 加载了某个 Skill，会在回复开头看到：

```
User: 帮我写一个 React 组件

Agent:
🔧 已加载 skill: `karpathy-guidelines` — 避免过度设计，做最小化修改

好的，我来帮你创建 React 组件...
```

## 示例 2：任务完成工具汇总

当一个任务完成后，会在回复末尾看到工具使用汇总：

```
User: 把 utils.ts 里的 calculateTotal 函数改成 async 的

Agent:
... 完成修改 ...

🛠 使用的工具
- replace_string_in_file — 将 calculateTotal 改为 async 函数
```

## 示例 3：复杂多步任务

```
User: 创建新的 API 模块，包含路由、控制器和测试

Agent:
🔧 已加载 skill: `project-setup-info-local` — 项目结构初始化

... 创建文件、编写代码 ...

🛠 使用的工具
- create_file — 创建 routes/api.ts
- create_file — 创建 controllers/userController.ts
- create_file — 创建 tests/api.test.ts
- run_in_terminal — 安装依赖包
```

## 示例 4：不会出现的情况

以下情况你**不会**看到报告，这是设计意图（避免刷屏）：

- 每个 tool 调用后 — 不会在中间步骤报告
- 用户说"好的""继续"之后 — 不会触发报告
- 纯聊天/问答 — 没有工具调用时不报告
