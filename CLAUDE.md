# CLAUDE.md

## Environment

- **OS**: WSL2 — Ubuntu Linux
- **IDE**: Visual Studio Code, connected via the Remote – WSL extension
- **Terminal**: Windows Terminal, mapped directly to the WSL2 distro and docked
- **Runtime**: Node.js (managed through pnpm or bun)

All shell commands must run inside WSL2 (bash). Never issue PowerShell or cmd.exe commands.

## Package Management

Use **pnpm** (primary) or **bun**. Never use `npm` or `yarn`.

```bash
pnpm install          # install all dependencies
pnpm add <pkg>        # add a package
pnpm add -D <pkg>     # add a dev dependency
pnpm remove <pkg>     # remove a package
pnpm run <script>     # run a package.json script
```

If the project uses bun instead:

```bash
bun install
bun add <pkg>
bun run <script>
```

## Next.js (Frontend)

```bash
pnpm dev        # start local dev server (http://localhost:3000)
pnpm build      # compile production build
pnpm start      # serve the compiled production build
pnpm lint       # run ESLint
```

The frontend lives in the repo root (or `app/` if a monorepo layout is adopted later).
Next.js is compiled — do not serve unbuilt source in production.

## Python Scripting

Python scripts for local directory sweeping live in `scripts/`.

```bash
python3 scripts/<script-name>.py
```

- Use Python 3; do not invoke `python` (no version suffix).
- Scripts should be self-contained and accept paths as arguments where possible.
- Do not install packages globally; use a `venv` or note dependencies in `scripts/requirements.txt`.

## Version Control

Raw git CLI only. No GitHub Desktop, no GUI wrappers.

```bash
git status
git add <file>
git commit -m "message"
git push -u origin <branch>
git pull origin <branch>
```

- Commit messages: imperative mood, concise (e.g. `add sweep script for assets dir`).
- Never force-push to `main` without explicit instruction.
- Branch naming: `feature/<name>`, `fix/<name>`, or `claude/<name>` for Claude-initiated branches.

## Claude Code Guidance

- Always run commands in the WSL2 bash shell.
- Do not use `sudo` unless a command explicitly requires elevated privileges.
- Do not modify `.git/` internals directly.
- When adding dependencies, always update the lockfile (`pnpm-lock.yaml` or `bun.lock`).
- Prefer editing existing files over creating new ones.
- Keep Python scripts in `scripts/` and Next.js source in the repo root (or `app/`).
