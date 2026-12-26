# shmodel GGUF — 测试用二创模型

> **测试用二创，随时可删。** 本仓库是非官方、非商业的研究/测试发布；维护者保留随时删除仓库、Release 或资源文件的权利。

仅发布量化后的 GGUF 权重、渲染后的 system prompt、许可证与校验信息。**不包含训练数据、原始聊天日志、原始角色卡，也不包含 Neuro 权重。**

## 模型

| 模型 | 基座 | 用途 | 许可证 |
|---|---|---|---|
| **A1.0.1** | Qwen3.5-4B | 通用对话/状态理解基线 | Apache 2.0 |
| **A1.0.1-Furina** | Qwen3.5-4B | 非官方 Furina 二创测试 | Apache 2.0 |
| **大肥鱼 v2-60** | Qwen2.5-3B-Instruct | 非官方大肥鱼二创测试 | **Qwen Research License** |

说明：

- A1.0.1 与 A1.0.1-Furina 是文本层合并结果，不包含 MTP 层。
- 大肥鱼 v2-60 是早期 3B 小规模实验版本。
- 三者均未上传 Neuro 版本。
- 量化类型均为 **Q4_K_M**。

## 必须配套 system prompt

**GGUF 文件里没有人设。** 本地原测试由 `chat_server.py` 读取 `character.json`、渲染完整 system prompt 后注入；如果只加载 GGUF、不传 system，模型会明显偏离本地测试效果。

请把对应文件作为 `system` 消息传给模型，或在 llama.cpp WebUI 的 system prompt 栏中粘贴：

| 模型 | system prompt 文件 |
|---|---|
| A1.0.1 | `A1.0.1.system.txt` |
| A1.0.1-Furina | `A1.0.1-Furina.system.txt` |
| 大肥鱼 v2-60 | `Dafeiyu-v2-60.system.txt` |

说明：

- 这些是渲染后的 prompt，不是原始角色卡；
- 大肥鱼 v2-60 的人设 prompt 约 2407 tokens，启动上下文不能小于它，建议 `-c 8192`；
- A1.0.1-Furina 也建议使用 `-c 8192`，避免长提示被截断；
- 原始本地测试是 BF16 基座 + LoRA；这里是 Q4_K_M 合并模型，3B 模型对量化差异会更敏感。

## 下载

资源放在 GitHub Release：**v1.0.0-test**。

| 文件 | 说明 |
|---|---|
| `A1.0.1-Q4_K_M-00001-of-00002.gguf` | A1.0.1 分卷 1 |
| `A1.0.1-Q4_K_M-00002-of-00002.gguf` | A1.0.1 分卷 2 |
| `A1.0.1-Furina-Q4_K_M-00001-of-00002.gguf` | Furina 分卷 1 |
| `A1.0.1-Furina-Q4_K_M-00002-of-00002.gguf` | Furina 分卷 2 |
| `Dafeiyu-v2-60-Q4_K_M.gguf` | 大肥鱼 v2-60，单文件 |
| `A1.0.1.system.txt` | A1.0.1 system prompt |
| `A1.0.1-Furina.system.txt` | Furina system prompt |
| `Dafeiyu-v2-60.system.txt` | 大肥鱼 v2-60 system prompt |
| `SHA256SUMS.txt` | 资源 SHA256 校验 |
| `NOTICE.md` | Qwen 归属与修改说明 |

分卷模型请把两个分卷放在同一目录，然后让 llama.cpp 加载第一个分卷。不要只下载分卷 1。

A1.0.1 示例：

```bash
llama-server \
  -m A1.0.1-Q4_K_M-00001-of-00002.gguf \
  --host 127.0.0.1 --port 8081 \
  -c 8192 -ngl 0 --reasoning off \
  --temp 0.8 --top-p 0.95 --top-k 50 --repeat-penalty 1.08 -n 96
```

大肥鱼 v2-60 示例：

```bash
llama-server \
  -m Dafeiyu-v2-60-Q4_K_M.gguf \
  --host 127.0.0.1 --port 8083 \
  -c 8192 -ngl 0 \
  --temp 0.8 --top-p 0.95 --top-k 50 --repeat-penalty 1.08 -n 96
```

调用时把对应 system prompt 作为 system 消息传入。A1.0.1 与 Furina 还需要关闭 thinking：

```text
--reasoning off
```

> 当前验证环境是 CPU 部署。GPU 是否可用取决于你的 llama.cpp 构建和驱动。

## 许可证与归属

本项目包含两类基座许可证，不是统一单一许可证：

- A1.0.1 / A1.0.1-Furina：Qwen3.5-4B，**Apache License 2.0**。见 `LICENSES/Apache-2.0.txt`。
- 大肥鱼 v2-60：Qwen2.5-3B-Instruct，**Qwen Research License**。见 `LICENSES/Qwen-Research-License.txt`。

大肥鱼 v2-60 的许可证要求：

- 仅限 **Non-Commercial** 研究或评估；
- 再分发时附上完整协议；
- 说明文件已被修改；
- 保留 Qwen 归属声明；
- 在产品文档中标注 “Built with Qwen” / “Improved using Qwen”。

相关归属与修改说明见 `NOTICE.md`。如果你要商用，需另行向阿里云取得许可。

## 角色 IP 声明

- **Furina / 芙宁娜** 是《原神》的角色；本项目是非官方二创测试，**与米哈游/HoYoverse 无关**，未获得其官方授权。
- **大肥鱼** 是 DeepSeek 蓝鲸形象的网友二创；本项目是 **非官方二创测试**，与 DeepSeek 无关，未获得其官方授权。
- 请勿将本仓库描述为官方模型、官方产品，或使用官方 Logo 做背书。

Qwen 的许可证只解决基座模型部分，不会自动授予角色 IP 使用权。

## 隐私说明

发布前检查了三个 GGUF 的元数据字段：

- 未发现本地路径、用户名、邮箱、API key、密码或聊天日志；
- 仓库与 Release 不包含训练数据、原始角色卡或 Neuro 文件。

但模型权重仍可能记住训练文本，无法保证内部绝对不存在隐私信息。本发布仅用于测试与研究，请不要输入敏感信息。

## 删除

这是可随时删除的测试发布。维护者可在任何时间下架或删除本仓库及 Release 资源。
