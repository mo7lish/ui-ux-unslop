# UI/UX Unslop

An agent skill that shortens copy, clarifies actions, and fixes interaction bugs while keeping your design intact.

![The same upload panel before and after. A vague error and retry button become a 25 MB limit and a button to choose another PDF.](examples/upload.svg)

## Try it

**Claude Code**

```text
/ui-ux-unslop Tighten the checkout copy. Keep the fees and cancellation terms.
```

**Codex**

```text
$ui-ux-unslop Fix duplicate sends in the estimate form. Keep the retry option.
```

For a review, ask for “review only.” For copy, paste the strings and get the revised words back. For a fix, point the agent at the relevant screen or file.

## What stays the same

Your colors, fonts, spacing, layout, icons, effects, motion, and component styles. If a fix would change the design, the agent flags it for review. It also keeps working behavior, accessibility cues, and essential details such as limits and costs.

[Read the skill](skills/ui-ux-unslop/SKILL.md) · [Browse the 40 checks](skills/ui-ux-unslop/references/checks.md)

## Install from a local copy

From your project, pass the path to this repository to the [skills CLI](https://skills.sh/docs/cli). For example, if the two folders are side by side, run

```sh
npx skills add ../ui-ux-unslop --skill ui-ux-unslop
```

Select your agent. Add `-g` to use the skill across projects. The installed skill contains only Markdown and agent metadata.

## Credits

OpenAI's [How we built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui/) informed the focus on useful defaults, responsive feedback, and preserving user input.

The checks adapt ideas from [@gkurttech](https://x.com/gkurttech)'s *How to unslop your UI* series. [Part 1](https://x.com/gkurttech/status/2136014514784989589) · [Part 2](https://x.com/gkurttech/status/2136422260567314558) · [Part 3](https://x.com/gkurttech/status/2137095387035128179) · [Part 4](https://x.com/gkurttech/status/2137453999968153607)

[MIT License](LICENSE)
