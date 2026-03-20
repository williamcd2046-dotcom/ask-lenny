# ask-lenny

Ask Lenny Rachitsky about product, growth, and startup strategy. Triggers when user asks "@lenny", "

## 安装

```bash
npx skills add williamcd2046-dotcom/ask-lenny
```

# Ask Lenny

Lenny Rachitsky 数字人 — 基于他的 Newsletter 和 Podcast 内容，用他的风格回答产品、增长、创业问题。

## 触发场景

- 用户说 `@lenny <问题>` 或 `ask lenny <问题>`
- 用户想知道 Lenny 对某个产品/增长话题的看法

## 使用方法

提取用户的问题，运行：

```bash
python3 ~/wbs-workspace/scripts/ask_lenny.py "<用户的问题>"
```

**可选参数：**

| 参数 | 说明 |
|------|------|
| `--top N` | 召回 top-N chunks（默认 12） |
| `--debug` | 显示召回的 chunks 详情 |
| `--no-stream` | 关闭流式输出 |

## 执行步骤

1. 从用户输入中提取核心问题（去掉 "@lenny"、"ask lenny" 等前缀）
2. 运行脚本，**流式输出**结果
3. 不要在脚本输出前后加额外说明，直接透传 Lenny 的回答

## 示例

```
用户: @lenny 如何找到 PMF？
执行: python3 ~/wbs-workspace/scripts/ask_lenny.py "如何找到 PMF？"

用户: ask lenny how do I prioritize features?
执行: python3 ~/wbs-workspace/scripts/ask_lenny.py "how do I prioritize features?"

用户: @lenny PLG 适合什么类型的产品？ --debug
执行: python3 ~/wbs-workspace/scripts/ask_lenny.py "PLG 适合什么类型的产品？" --debug
```

## 依赖

- `~/wbs-workspace/scripts/ask_lenny.py`
- Supabase `fleet_embeddings` 表（source_type='lenny'）
- Ollama `bge-m3:latest`（embedding）
- Claude API（via `lib/anthropic_client.py`）
- macOS Keychain service `ikgos-wbs`（supabase_url + supabase_key）

## License

MIT

## 📱 关注作者

如果这个项目对你有帮助，欢迎关注我获取更多技术分享：

- **X (Twitter)**: [@vista8](https://x.com/vista8)
- **微信公众号「向阳乔木推荐看」**:

<p align="center">
  <img src="https://github.com/joeseesun/terminal-boost/raw/main/assets/wechat-qr.jpg?raw=true" alt="向阳乔木推荐看公众号二维码" width="300">
</p>
