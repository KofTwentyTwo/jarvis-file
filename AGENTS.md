# jarvis-file

Level: Installed by others

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/typescript.md`.

## Commands

```bash
npm install && npm test && npm run lint
```

## Map

`packages/` contains the workspaces. `specs/` defines the format and `templates/` seeds generated sites.

## Traps

Test template output in a scratch folder. Do not deploy the generated Firebase project as a test.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
