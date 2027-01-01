# Contributing to Still

Start with [the repository instructions](AGENTS.md) and [the architecture](docs/architecture.md). A small change that protects a writer’s work is valuable.

## Choose a contribution

- **Rendering.** Include a minimal Markdown input, expected rendering and exact exported text. Identify which part of the [supported subset](public/markdown.js) should handle it.
- **Editing.** Give the text, selection boundaries, keystroke and expected caret position. Mention the browser and input method.
- **Persistence.** Use disposable, synthetic data. Report which draft must survive and what the writer should see if saving fails. Never attach a real recovery archive.
- **Documentation.** Try a [workflow](docs/launch/use-cases.md) and identify the first ambiguous step.

## Work locally

1. Fork the repository and create a topic branch off `main`.
2. Read [AGENTS.md](AGENTS.md) before running local code. Respect Storage Guard. With enough space, Node.js 22+ runs `npm run dev` without any dependency install. The guest editor opens at `http://127.0.0.1:3210`.
3. Keep browser code in `public/` and server changes in `api/` or `lib/`. Use native APIs. Preserve imported source until a rich edit and provide a recovery path for failed saves.
4. Run `git diff --check` and `node --check path/to/changed-file.js` for touched scripts. Include the exact checks and any gaps in the PR. Respect the separate approval gates for protected suites, browser and backend checks. Do not edit historical verification receipts.

The [offline document](docs/launch/index.html) uses an inline copy of the renderer so a downloaded file works without a server. If rendering changes, copy the portion of `public/markdown.js` before `const blockTags` into the marked section. Preserve the module exports. Keep this sample isolated from accounts, storage, external resources and network calls.

## Open the pull request

Describe the writing problem, the smallest reproduction and your change. For visible changes, include an example with fictional content when available. Mention import/export or migration implications. Omit emails, document contents, environment files, authentication links and secrets. Keep issue reports free of private pages. Contributions are covered by the [MIT license](LICENSE).
