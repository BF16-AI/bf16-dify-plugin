# bf16.ai Dify 模型插件

[bf16.ai](https://bf16.ai) 的 Dify 官方模型插件，通过 OpenAI 兼容协议提供 1M 上下文免审查开源权重模型推理，默认严格零数据留存（ZDR），支持按量付费。

## 支持模型

| 模型 ID | 上下文窗口 | 最大输出 | 模态 | 核心能力 |
| --- | --- | --- | --- | --- |
| `deepseek/deepseek-v4.1-flash-uncensored` (1214) | 1M | 131,072 | 文本 + 视觉 | 原生并行工具调用、结构化输出、推理 |
| `deepseek/deepseek-v4.1-flash-uncensored-fast` (1214 Fast) | 1M | 131,072 | 文本 + 视觉 | ~200+ tok/s（1214 同款权重约 3 倍解码提速）、原生并行工具调用、结构化输出、推理 |
| `qwen/qwen4-35b-a3b-uncensored` | 1M | 131,072 | 文本 + 视觉 | 高性价比子代理、工具调用、结构化输出、推理 |
| `zai-org/glm-5.3-flash-uncensored` | 1M | 131,072 | 文本 + 视觉 | 工具调用、结构化输出、推理 |
| `zai-org/glm-5.3-uncensored` | 1M | 131,072 | 文本 | 工具调用、结构化输出、推理 |
| `zai-org/glm-5.4-uncensored` | 1M | 131,072 | 文本 + 视觉 | 工具调用、结构化输出、推理；输出比 GLM-5.3 慢 |
| `moonshotai/kimi-k3.1-pro-uncensored` | 1M | 131,072 | 文本 + 视觉 | 工具调用、结构化输出、推理 |

## DeepSeek 1214 计费

每百万 token 的美元单价，依次为未缓存输入、缓存读取和输出。

- 标准版 `deepseek/deepseek-v4.1-flash-uncensored` 为 $0.0765 / $0.030 / $0.342。
- Fast `deepseek/deepseek-v4.1-flash-uncensored-fast` 为 $0.108 / $0.050 / $0.405。

Dify 按模型元数据中的输入、输出单价估算费用，可能把缓存命中部分也按未缓存输入计算。请在[用量明细](https://bf16.ai/zh-CN/dashboard/usage)核对实际命中量与扣费。

## 配置方式

1. 在 [bf16.ai 开发者控制台](https://bf16.ai/dashboard/keys) 创建 API Key。
2. 在 Dify 中打开 **设置 -> 模型供应商 -> bf16.ai**。
3. 填入你的 `sk-bf16-v1-...` API Key（可选填写自定义 API Base URL，默认 `https://api.bf16.ai/v1`）。

## 文档与定价格表

- 接口文档：https://bf16.ai/docs
- 实时定价与速率档位：https://bf16.ai/pricing

## 开源仓库与支持

- 源码仓库：https://github.com/BF16-AI/bf16-dify-plugin
- 接入文档：https://bf16.ai/zh-CN/docs/clients/dify
- 联系邮箱：hello@bf16.ai
