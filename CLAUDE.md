# Vibe Coding — domácí úkol 5: Nastavení kódovacího agenta

Tento repozitář je odevzdání úkolu k 5. lekci kurzu Vibe Coding. Demonstruje konfiguraci Claude Code pomocí **MCP serveru, vlastních skillů a subagentů — bez použití pluginů a marketplace.**

## Co je tady nastaveno

- **`.mcp.json`** — projektový MCP server `playwright` (browser automation).
- **`.claude/settings.json`** — povolení MCP serveru a allowlist běžných příkazů.
- **`.claude/agents/`** — dva subagenti: `code-reviewer`, `czech-translator`.
- **`.claude/skills/`** — dva skilly: `brand-colors`, `czech-commit-style`.

## Jak s tímto repem pracovat

1. Subagenti se vyvolávají automaticky podle popisu, nebo ručně přes Task tool / `@code-reviewer`.
2. Skilly se aktivují, když se v konverzaci objeví relevantní téma (barvy → `brand-colors`, commit message → `czech-commit-style`).
3. Playwright MCP nabíhá při prvním použití (`npx -y @playwright/mcp@latest`).

## Konvence projektu

- Commit messages v češtině podle skillu `czech-commit-style`.
- UI texty v češtině s diakritikou, technické termíny v angličtině.
- Před commitem proveď code review přes subagenta `code-reviewer`.
