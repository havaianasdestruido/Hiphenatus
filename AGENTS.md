# AGENTS.md

## Git commits: Conventional Commits (REQUIRED)

Every git commit in this repo MUST follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification (v1.0.0).

Before writing any commit message, fetch the **latest version** of the spec from <https://www.conventionalcommits.org/> in your sandbox and follow it exactly.

Structure:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- `feat:` new feature (MINOR), `fix:` bug fix (PATCH); other types allowed (`build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`, `revert`, ...).
- Breaking changes: append `!` after the type/scope (e.g. `feat(api)!:`) and/or add a `BREAKING CHANGE:` footer (MAJOR).
- Scope is optional, a noun in parentheses (e.g. `feat(parser): add ability to parse arrays`).
- Body and footers, when present, start after a blank line.

Example: `docs: correct spelling of CHANGELOG`
