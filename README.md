# UI/UX Unslop

Shorten UI copy and fix interaction bugs without changing your design. Works with Claude Code and Codex.

## Demo

Orbit Studio is a fictional team invitation page. The original has invented metrics, fake live activity, jargon-filled controls, and a success message that appears before an invite exists. A fresh Codex session received only the original page, the installed skill, and a request for a full UX pass.

### Before

![Original invitation page with invented metrics, generic success feedback, and unclear controls.](demo/before.png)

### After

![The same invitation page with plain labels, real sample counts, and distinct invitation statuses.](demo/after.png)

The session kept the stylesheet and layout structure. It renamed the actions, replaced invented metrics with sample counts, kept drafts through refreshes, and blocked duplicate sends while a request was pending.

Download either HTML file to try the interaction locally. The demo uses sample data and cannot send email. [Before HTML](demo/before.html) · [After HTML](demo/after.html)

## Install

```sh
npx skills add mo7lish/ui-ux-unslop
```

Run this from your project. Add `-g` to install across projects. [Skills CLI documentation](https://skills.sh/docs/cli)

[View on skills.sh](https://skills.sh/mo7lish/ui-ux-unslop/ui-ux-unslop)

## Try it

**Claude Code**

```text
/ui-ux-unslop Tighten the checkout copy. Keep the fees and cancellation terms.
```

**Codex**

```text
$ui-ux-unslop Fix duplicate sends in the estimate form. Keep the retry option.
```

| Ask for | What happens |
| --- | --- |
| “Unslop this screen” | Checks all 40 points and the states the user can encounter. Fixes issues within the existing design. |
| “Review only” | Lists problems by impact and flags anything that requires a design decision. No edits. |
| “Copy only” | Returns the revised strings with the original keys and variables. |
| A specific fix | Changes only the named behavior and verifies the surrounding flow. |

## What stays the same

Your colors, fonts, spacing, layout, icons, effects, motion, and component styles. If a fix would change the design, the agent flags it for review. It also keeps working behavior, accessibility cues, and essential details such as limits and costs.

## Inside the skill

- [Main instructions](skills/ui-ux-unslop/SKILL.md) cover scope, design preservation, and verification.
- [40 checks](skills/ui-ux-unslop/references/checks.md) map each check to its video and point number.
- [Task and state tests](skills/ui-ux-unslop/references/interaction.md) cover comparisons, partial loading, late responses, editing, and navigation.
- [Copy examples](skills/ui-ux-unslop/references/copy.md) show what to cut and what customers need to keep.

[Try the evaluation scenarios](evals.md) to check how an agent applies the skill.

## Credits

OpenAI's [How we built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui/) informed the focus on useful defaults, responsive feedback, and preserving user input.

The checks adapt ideas from [@gkurttech](https://x.com/gkurttech)'s *How to unslop your UI* series. [Part 1](https://x.com/gkurttech/status/2136014514784989589) · [Part 2](https://x.com/gkurttech/status/2136422260567314558) · [Part 3](https://x.com/gkurttech/status/2137095387035128179) · [Part 4](https://x.com/gkurttech/status/2137453999968153607)

[MIT License](LICENSE)
