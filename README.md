# cosmic-plugins

A [Claude Code](https://code.claude.com) plugin marketplace by [Giuseppe Bellamacina](https://github.com/GiuseppeBellamacina).

## Add the marketplace

```text
/plugin marketplace add GiuseppeBellamacina/cosmic-plugins
```

Where `/plugin` isn't available (e.g. the VS Code extension), use the CLI in a terminal:

```bash
claude plugin marketplace add GiuseppeBellamacina/cosmic-plugins
```

## Plugins

| Plugin | What it does | Install |
| --- | --- | --- |
| [**setup-sync**](https://github.com/GiuseppeBellamacina/claude-code-sync) | Move your whole Claude Code setup (settings, plugins, MCP servers, skills, agents, hooks, LSP servers, mods) to a new machine with `/setup-sync:push` and `/setup-sync:pull`. Handles existing setups with overwrite / replace / ask modes, verifies the result and writes a checklist report. | `/plugin install setup-sync@cosmic-plugins` |
| [**pr-review-helper**](https://github.com/GiuseppeBellamacina/pr-review-helper) | Find open GitHub pull requests nobody has reviewed yet with `/pr-review-helper:find` (by repo, user or topic such as LLMs or security, sorted by popularity or date), then review one with `/pr-review-helper:review`: a focused draft you confirm or edit before it is posted with `gh` under your own account. | `/plugin install pr-review-helper@cosmic-plugins` |
| [**prompt-queue**](https://github.com/GiuseppeBellamacina/prompt-queue) | Type `>> on` (or `>> <message>`): what you send while Claude works waits until the current task is finished, in a queue above the prompt where you reorder, cancel or clear messages. `>> off` is back to normal, and `>>` lines never reach Claude's history. `/now <message>` interrupts and sends at once. | `/plugin install prompt-queue@cosmic-plugins` |
| [**omniboard**](https://github.com/GiuseppeBellamacina/omniboard) | See where Claude is in its plan: its progress in one row above the prompt, and the plan itself in a local browser board, `/board`, where you can edit it while Claude works (add micro-steps, rename, skip, reorder, stop; finished sections are locked, and Claude reads every change at its next step). Follows subagents and background tasks, keeps session statistics (cost, tokens, agent time, activity), and brings a plan back when you reopen its session. | `/plugin install omniboard@cosmic-plugins` |
| [**downtime**](https://github.com/GiuseppeBellamacina/downtime) | Something to do while Claude works: it opens the windows you chose (a feed, a film, a PDF, a program you confirmed) and puts them down when Claude needs you or is done, with `/dt`. Claude can open and minimize them on request. Windows is supported; macOS and Linux are experimental. | `/plugin install downtime@cosmic-plugins` |
| [**sound-alerts**](https://github.com/GiuseppeBellamacina/sound-alerts) | Notification sounds: Claude finished, asked you a question, needs a permission, your tests passed or failed, a usage limit or the context is almost full. Two presets come with it (`soft`, `retro`), and a preset of your own is a folder of `.wav` files: `/alert new pippo`, then `/alert preset pippo`. Claude can play a sound itself to mark what the plugin cannot see. | `/plugin install sound-alerts@cosmic-plugins` |
| [**session-manager**](https://github.com/GiuseppeBellamacina/session-manager) | Every session on the computer in a local page (style of omniboard) and in `/sessions`: open one, move it or a whole project to another folder, delete it, or delete the orphans (folder gone) with one command. Deletes go to the system trash, and every change is previewed and done only with the code you confirm. | `/plugin install session-manager@cosmic-plugins` |
| [**cosmic-skills**](https://github.com/GiuseppeBellamacina/cosmic-skills) | My own skills. `epic-flow` runs a piece of work as a GitHub epic: a plan, a sub-issue and a branch for each macro-step, each merged back through its own pull request (which closes the sub-issue), the whole epic shown on the omniboard plan, and it stops to ask before merging the epic. `web-excellence` builds websites to a high standard: reference sites, mocks before new UI, modern web guidance, and speed, accessibility, security and privacy checks. `update-plugins` refreshes marketplaces and plugins and cleans the cache of the old versions. | `/plugin install cosmic-skills@cosmic-plugins` |
| [**plugin-presets**](https://github.com/GiuseppeBellamacina/plugin-presets) | Sets of plugins, MCP servers and skills you switch with a click (`/presets`): tick two and the union of both is on, everything else known goes off except your always-on items. A local page (style of omniboard) creates, edits and deletes presets and shows what another preset already holds; Claude can apply a preset with a command or tool, never change one. | `/plugin install plugin-presets@cosmic-plugins` |
| [**cosmic-seasons**](https://github.com/GiuseppeBellamacina/cosmic-seasons) | Snow behind your conversation in the desktop app's Code tab, from 1 December to 7 January: it falls, piles up on the floor and on the prompt box, and you can dig it, roll it into snowballs and stack them into snowmen. The × top right closes it for the session; the dates, the snowballs, the pointer wind and the piling up are settings. The same snow decorates any element of a website, as a web component, a React component or a Svelte action. | `/plugin install cosmic-seasons@cosmic-plugins` |

Each plugin lives in its own repository, linked above. This repository only holds the catalog (`.claude-plugin/marketplace.json`).

## License

[MIT](LICENSE)
