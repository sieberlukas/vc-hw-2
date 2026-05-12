# vc-hw-2 — Nastavení kódovacího agenta (Claude Code)

Domácí úkol k 5. lekci kurzu **Vibe Coding** (Claude Agent SDK).

> **Zadání:** Nasdílejte nastavení Vašeho kódovacího agenta, využijte MCP Servery, Skilly, Subagenty. **NEPOUŽÍVAT PLUGINS ANI MARKETPLACE.**

## Struktura

```
vc-hw-2/
├── .mcp.json                              # MCP server (Playwright)
├── CLAUDE.md                              # context pro Claude Code
├── README.md                              # tento soubor
└── .claude/
    ├── settings.json                      # projektová nastavení
    ├── agents/
    │   ├── code-reviewer.md               # subagent: review změn před commitem
    │   └── czech-translator.md            # subagent: EN↔CS překlady v kódu
    └── skills/
        ├── brand-colors/SKILL.md          # skill: paleta barev demo brandu
        └── czech-commit-style/SKILL.md    # skill: pravidla commit messages CZ
```

## MCP server

[.mcp.json](.mcp.json) registruje **Playwright MCP** přímým zápisem (ne přes plugin):

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

Server je v [.claude/settings.json](.claude/settings.json) zapnutý přes `enabledMcpjsonServers: ["playwright"]`, takže Claude Code se neptá na povolení při každém startu projektu.

Ověření: v Claude Code spusť `/mcp` — měl by být vidět `playwright`.

## Subagenti

Dva projektoví subagenti v [.claude/agents/](.claude/agents/). Každý má frontmatter s `name`, `description`, omezeným seznamem `tools` a vlastním system promptem.

| Subagent          | Kdy se vyvolá                                                      | Tools                       |
|-------------------|--------------------------------------------------------------------|-----------------------------|
| `code-reviewer`   | po změně netriviálního kódu, před commitem, při žádosti o review   | Read, Grep, Glob, Bash      |
| `czech-translator`| překlady UI / komentářů / dokumentace mezi EN a CS                 | Read, Edit, Grep, Glob      |

Vyvolání: `/agents` v Claude Code, nebo automaticky podle `description` ve frontmatteru.

## Skilly

Dva projektové skilly v [.claude/skills/](.claude/skills/). Aktivují se podle obsahu konverzace na základě `description` ve frontmatteru — uživatel je nemusí nikde explicitně volat.

| Skill                | Spouští se na...                                                |
|----------------------|------------------------------------------------------------------|
| `brand-colors`       | dotazy na palette, theming, CSS proměnné, barvy tlačítek         |
| `czech-commit-style` | psaní/úpravu commit message                                      |

## Jak ověřit, že vše funguje

V kořeni repa spusť:

```powershell
claude
```

a v Claude Code:

1. `/mcp` — uvidíš `playwright` (po prvním spuštění naběhne přes npx).
2. `/agents` — uvidíš `code-reviewer` a `czech-translator` v sekci *Project*.
3. Napiš zprávu: *"Jakou hex hodnotu má naše primary barva?"* — měl by se aktivovat skill `brand-colors`.
4. Napiš zprávu: *"Napiš mi commit message pro přidání dark mode."* — měl by se aktivovat skill `czech-commit-style`.
5. Napiš zprávu: *"Udělej review posledních změn."* — měl by se vyvolat subagent `code-reviewer`.

## Co tu záměrně NENÍ

- žádné `plugins[]` v settings
- žádné `marketplaces`
- žádné odkazy na `.claude/plugins/` ani `.claude-plugin/`

Vše je čistá projektová konfigurace podle dokumentace Claude Code.
