# Pull Request Guidelines

These guidelines describe how you should interact with pull requests.

## Pull request titles and commit messages

Pull request titles and commit messages must begin with one of the following prefixes:

- `feat: ` for new features and enhancements
- `fix: ` for bug fixes
- `docs: ` for documentation updates
- `test: ` for test changes
- `perf: ` for changes that target performance improvement only
- `refactor: ` for internal code changes that do not change behavior
- `chore: ` for non-user-facing changes
- `ci: ` for changes to GitHub workflows and other automation

If a feature or bug fix is a breaking change, insert a `!` before the `:`, such as:

- `feat!: `
- `fix!: `

Do not include issue numbers in pull request titles. Issue numbers must be included in the commit message body (not the header) along with `fixes` or `closes` to automatically close related issues.

## Pull request descriptions

Pull request descriptions are intended for humans to read. Assume the humans are busy maintainers who are also managing multiple other pull request reviews at the same time and therefore need a clear, concise, and unambiguous pull request description to review your pull request properly.

Description guidelines:

- Always use the repo's pull request template and fill in each field appropriately.
- Clearly indicate that you are AI writing the pull request description (see "Identify yourself" below).
- Use everyday words. When a technical term is necessary, add a short phrase explaining what it does the first time it appears. Avoid jargon like "blast radius" and "load bearing" that obscure the meaning of a phrase.
- Prefer short paragraphs to nested bullet lists. Use bullets only for things that really are a list, such as several independent behavior changes.
- Don't restate what the diff already shows plainly. Summarize testing in a sentence instead of listing every test case.
- Keep it short. Most descriptions need under 200 words. If you need more, use the extra words to explain "why", not to add more "what".
- Before finishing, reread the description as someone new to this change would. Rewrite any sentence that would only make sense if you'd seen the code or this conversation.

## Pull request scope

A pull request must be one atomic unit of work. Only one feature, bug fix, etc. per pull request. Features tend to include documentation changes, which is acceptable because it is necessary to complete the unit of work. Bug fixes may also require documentation changes, which is acceptable.

Avoid including unrelated changes in pull requests. Keep each pull request focused on accomplishing one goal.

## Include tests

All features and bug fixes require tests. Ensure tests cover all of the new code paths introduced by your changes. Add unit tests when changes are isolated; also add integration tests when a change's effects are primarily scene through interaction with other code.

## Identify yourself

ESLint's [AI Usage Policy](https://github.com/eslint/eslint/blob/main/docs/src/contribute/ai-policy.md) requires that AI-assisted contributions be disclosed. Whenever you create content on GitHub for this project, you must include a disclosure, using the name of the model (not the product) producing the content (for example, Claude Opus 5). For pull request descriptions, add a bold sentence to the top of the body, such as:

> **This pull request was created with AI (Claude Opus 5).**

If you leave a comment on a pull request, you must similarly identify yourself with a bold sentence at the bottom of a comment, such as:

> **This comment was created with AI (Claude Opus 5).**

Failure to adhere to these requirements will lead to the pull request being closed without review.
