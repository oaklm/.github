### One API key for low-cost AI models

[OakLM](https://oaklm.com) works with Claude Code, Codex, OpenCode, Cline, n8n and any app that speaks the OpenAI or Anthropic format. Most of the models also read pictures. Pay as you go from $5. The credit never expires, and you need no email address.

![A coding agent finds two security holes in a small shop, fixes them and adds three tests. It took 16 seconds and cost $0.0004.](session.gif)

A real session with DeepSeek V4.1 Flash 1214 in OpenCode, 31 December 2026. A small example: bigger projects cost more. The clock shows the real time.

**Start in one line**

```bash
npm install -g @oaklm/cli && oak
```

**What is here**

- [claude-code-deepseek](https://github.com/oaklm/claude-code-deepseek): use Claude Code, Codex and OpenCode with DeepSeek, and what 100 steps cost
- [VS Code add-on](https://marketplace.visualstudio.com/items?itemName=oaklm.oaklm): our models in the chat and the agent of VS Code, without a Copilot plan ([source](https://github.com/oaklm/vscode-oaklm))
- [pull-request-review](https://github.com/marketplace/actions/ai-code-review-with-deepseek-by-oaklm): a GitHub Action that reads each pull request and leaves one comment with the bugs it found
- [token-receipt](https://github.com/oaklm/token-receipt): see what your coding agent already used, without sending anything anywhere
- [image-tokens](https://github.com/oaklm/image-tokens): how many tokens a picture costs at OpenAI, Claude, Gemini and DeepSeek, also [in the browser](https://oaklm.com/image-tokens)
- [receipt-test](https://github.com/oaklm/receipt-test): 60 test pictures, and what it costs to read 1,000 of them with three models
- [bug-hunt](https://github.com/oaklm/bug-hunt): twelve small projects with a bug each, to see which low-cost models really fix them
- [reasoning-content-test](https://github.com/oaklm/reasoning-content-test): a small script that shows whether an API answers 400 when an agent leaves out `reasoning_content`
- Add-ons for [Hermes Agent](https://github.com/oaklm/hermes-oaklm), [Pi](https://github.com/oaklm/pi-oaklm) and [n8n](https://github.com/oaklm/n8n-nodes-oaklm)

**Good to know**

- We opened in December 2026. We do not train the models or run them ourselves. We buy capacity from model providers and sell it with one key and one balance.
- We do not store prompts or answers. Other companies answer the requests, and [the page of each model](https://oaklm.com/models) says when one of them could read what you send.
- Models are sometimes busy. A request that fails before any answer text arrives costs nothing.

[Models and prices](https://oaklm.com/models) · [Docs](https://oaklm.com/docs) · [FAQ](https://oaklm.com/faq) · support@oaklm.com

<sub>Not affiliated with the makers of the tools and models named here.</sub>
