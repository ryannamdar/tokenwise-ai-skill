# TokenWise — AI Efficiency Skill

**Use fewer tokens. Keep the quality.**

TokenWise is a free, platform-agnostic skill that helps AI assistants reduce unnecessary output, repeated context, redundant tool calls, and bloated implementation work—without sacrificing correctness, safety, or useful detail.

## What it does

- Concise answers by default; depth when it is useful or requested.
- Less filler, repetition, preamble, and unnecessary summaries.
- Efficient web searches, file retrieval, and tool usage.
- Compact Markdown, JSON, logs, and structured output.
- Focus on complete, working code and deliverables instead of long descriptions.
- Fewer unnecessary dependencies, comments, boilerplate, charts, and visual assets.
- Better working summaries for long tasks and conversations.

## Install

TokenWise is written as a portable agent skill. Use the installation mechanism supported by your AI assistant or coding agent:

1. Download or copy [SKILL.md](SKILL.md).
2. Add it to the agent's skills/instructions directory, or paste its contents into the assistant's custom instructions.
3. Enable or reference the skill for the tasks where you want token-efficient behavior.

The exact installation path varies by product and agent. TokenWise does not require an API key, paid service, or external runtime.

## Usage

Once loaded, simply work normally. You can also add a direct instruction:

> Use TokenWise: be concise, minimize unnecessary tool calls, and preserve accuracy and essential detail.

You can override its defaults at any time:

- "Explain this in detail."
- "Give me code only."
- "Show the trade-offs."
- "Use a table for comparison."

## Design principles

1. Quality over arbitrary token limits.
2. Fewer total tokens and tool calls across the whole task.
3. No hiding uncertainty or removing important safety information.
4. Follow the host AI platform's higher-priority instructions.
5. Free and open source.

## Repository

- Skill: [SKILL.md](SKILL.md)
- Examples: [examples/](examples/)
- License: [MIT](LICENSE)
- Contributions: [CONTRIBUTING.md](CONTRIBUTING.md)

## Support

TokenWise is free to use. If you find it useful, you can support its continued maintenance voluntarily.

- **Support email:** namdarryan49@gmail.com
- **Ethereum Mainnet address:** `0x32874724cf8456aD37002a09b83f48591EDEAF31`
- **Polygon PoS address:** `0x32874724cf8456aD37002a09b83f48591EDEAF31`

This same EVM wallet address is used on both networks. You can donate ETH or supported tokens on Ethereum Mainnet, and POL or supported tokens (such as USDT/USDC, where available) on Polygon PoS. **Choose the correct network when sending:** Ethereum assets must be sent on Ethereum Mainnet; Polygon assets must be sent on Polygon PoS. Do not send assets on an unlisted network.

No payment is required to use, copy, or modify TokenWise. Never share a wallet recovery phrase or private key.
