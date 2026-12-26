# Hi, I'm Karvis

I created and maintain **[Ramo · 千枝](https://github.com/wang5333/ramo)**, a free, open-source mind mapping app built in Rust for macOS, Windows, and Linux.

Open an existing `.xmind` file, edit it offline, and save it in the same format. You can also connect an AI assistant through MCP, watch it edit your map, and undo changes right in the app.

**[Download Ramo](https://github.com/wang5333/ramo/releases/latest)** · [Source code](https://github.com/wang5333/ramo) · [简体中文](https://github.com/wang5333/ramo/blob/HEAD/README.zh-CN.md) · [Report an issue](https://github.com/wang5333/ramo/issues)

## Other Open Source Projects

- **[AgentReady](https://github.com/wang5333/Agent-ready)** (`npx github:wang5333/Agent-ready doctor`) — Zero-dependency CLI, library (with bundled TypeScript declarations), and GitHub Action that audits, scores (`0–100`), and scaffolds repository readiness for **OpenAI Codex**, **Claude Code**, **Cursor**, and **MCP** agents. Validates `.codex/config.toml` & MCP JSON configs, catches `AGENTS.md` ↔ `package.json` script drift, exports **SARIF 2.1.0**, and scaffolds a JSON-RPC 2.0 project-local MCP stdio server.
- **[oink-ddc-sync](https://github.com/wang5333/oink-ddc-sync)** — Event-driven macOS + Windows DDC/CI monitor input switcher & cursor utility for shared-display workflows.
- **[claude-to-dsh](https://github.com/wang5333/claude-to-dsh)** — MCP tool bridging Claude sessions into local desktop agent workflows.

---

## Selected Upstream Contributions

### Merged
- **[nrwl/nx#36169](https://github.com/nrwl/nx/pull/36169)** — `fix(core): detect unquoted codex mcp config` *(OpenAI Codex MCP config detection in Nx)*
- **[Lee-xeo/Claude-Cage#1682](https://github.com/Lee-xeo/Claude-Cage/pull/1682)** — Follow-up UX, split-pane exit/toolbar alignment & paste readiness polish *(Collaborator on 11.6k+ ★ repo)*
- **[Lee-xeo/Claude-Cage#1585](https://github.com/Lee-xeo/Claude-Cage/pull/1585)** — Side-by-side split workspace support for default Desktop and standalone instances
- **[Lee-xeo/Claude-Cage#1587](https://github.com/Lee-xeo/Claude-Cage/pull/1587)** — Fix macOS shared clipboard breaking Excel cell copy state & align Linux/guest spreadsheet format detection
- **[Lee-xeo/Claude-Cage#1589](https://github.com/Lee-xeo/Claude-Cage/pull/1589)** — Support Bundle ID override during iOS IPA build & export

### Active Engineering PRs Under Review
- **[TanStack/router#9197](https://github.com/TanStack/router/pull/9197)** — `fix(router-core): only carry path-derived scroll offsets for the same element`
- **[unovue/reka-ui#3627](https://github.com/unovue/reka-ui/pull/3627)** — `fix(DateField): handle mobile virtual keyboard input via beforeinput`
- **[langgenius/dify#48495](https://github.com/langgenius/dify/pull/48495)** — `fix(api): guard non-string transfer_method in file reference parser`
- **[langgenius/dify#48497](https://github.com/langgenius/dify/pull/48497)** — `fix(api): resolve tool file references in agent session snapshots`
- **[stablyai/orca#67777](https://github.com/stablyai/orca/pull/67777)** — `fix(bots): keep working spinner visible when another chat recently failed`
- **[stablyai/orca#59389](https://github.com/stablyai/orca/pull/59389)** — `fix(ai-vault-search): index archived Codex sessions`
- **[modelcontextprotocol/typescript-sdk#3284](https://github.com/modelcontextprotocol/typescript-sdk/pull/3284)** — `fix(server,node): surface stateless transport reuse via onerror and JSON-RPC 500`
- **[yamadashy/repomix#2106](https://github.com/yamadashy/repomix/pull/2106)** — `fix(core): use tree-sitter to strip JS/TS/JSX/TSX comments`
- **[TanStack/query#12789](https://github.com/TanStack/query/pull/12789)** — `fix(svelte-query): unsubscribe observer when $effect.root is disposed`
- **[TanStack/router#9125](https://github.com/TanStack/router/pull/9125)** — `perf(start-plugin-core): exclude node_modules from import-protection transform filter`
- **[shadcn-ui/ui#11050](https://github.com/shadcn-ui/ui/pull/11050)** — `fix(cli): resolve aliases from referenced vite tsconfig`

---

## Focus Areas

`Rust` · `TypeScript / Node.js` · `Python` · `AI Agent Tooling (Codex / MCP / AGENTS.md)` · `Developer Experience & CI Automation` · `Cross-platform Desktop Tooling`
