# Moved to Prompt Optimizer Plugins

This repository has moved to [IchenDEV/prompt-optimizer-plugins](https://github.com/IchenDEV/prompt-optimizer-plugins).

The unified repository contains both the Claude Fable 5 and GPT-5.6 prompt optimizers. It supports the Claude Code plugin protocol and the Codex plugin protocol from one marketplace repository.

## Codex

```bash
codex plugin marketplace add IchenDEV/prompt-optimizer-plugins
codex plugin add claude-fable-5-prompt-optimizer@optimize-gpt-5-6-prompts
```

## Claude Code

```bash
claude plugin marketplace add IchenDEV/prompt-optimizer-plugins
claude plugin install claude-fable-5-prompt-optimizer@prompt-optimizer-plugins
```

The original `v1.0.0` release remains available here for historical reference.
