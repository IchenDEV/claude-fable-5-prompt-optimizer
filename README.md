# Claude Fable 5 Prompt Optimizer

A Codex plugin that turns rough ideas and existing prompts into lean, context-rich prompts for Claude Fable 5. It follows Anthropic's current Fable 5 prompting guidance and asks targeted questions when missing information would materially change the result.

## Install

Add this GitHub repository as a Codex plugin marketplace, then install the plugin:

```bash
codex plugin marketplace add IchenDEV/claude-fable-5-prompt-optimizer
codex plugin add claude-fable-5-prompt-optimizer@claude-fable-5-prompt-optimizer
```

If the plugin does not appear immediately, restart Codex.

## Use

Invoke the bundled skill explicitly:

```text
$optimize-claude-fable-5-prompts Optimize this prompt for Claude Fable 5: ...
```

The skill also supports Chinese requests and recognizes `Fabel` as a likely spelling variant:

```text
$optimize-claude-fable-5-prompts 优化下面的 Fable 5 提示词：……
```

## What it does

- Preserves the original goal, facts, constraints, output contract, and prompt-layer boundaries.
- Asks one to three focused questions when the outcome, input, evidence, schema, or permission boundary is materially unclear.
- Does not produce a provisional prompt while blocking information is missing.
- Rewrites clear requests into direct prompts suited to Fable 5's strong instruction following.
- Defines assessment versus implementation, authorization boundaries, evidence, verification, and completion where relevant.
- Keeps API effort, adaptive-thinking configuration, refusal handling, and fallback routing outside prompt text.
- Replaces requests for hidden chain of thought with concise rationale, supporting evidence, and checks.
- Uses XML structure only when it clarifies complex, example-heavy, or long-document prompts.

## Distribution structure

This repository follows the Codex plugin distribution layout:

```text
.agents/plugins/marketplace.json
plugins/claude-fable-5-prompt-optimizer/
├── .codex-plugin/plugin.json
└── skills/optimize-claude-fable-5-prompts/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/official-guidance.md
```

## Validation

The skill was tested with six independent forward cases covering vague requests, prompt-only output, external actions, long-running coding work, hidden-reasoning requests, and long-document question answering. All six passed. One prompt-only formatting ambiguity was found, fixed, and regression-tested.

The source skill, installed copy, plugin package, share archive, and extracted archive have passed the relevant Skill and Plugin validators. A fresh Codex process also discovered and invoked the installed skill successfully.

## Official sources

- [Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Build plugins](https://learn.chatgpt.com/docs/build-plugins)
- [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Introducing Claude Fable 5 and Claude Mythos 5](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)

## License

MIT
