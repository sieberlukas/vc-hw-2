---
name: czech-commit-style
description: Czech-language commit message conventions for this repo. Use whenever you are about to write or suggest a git commit message, or when reviewing/rewording an existing commit message.
---

# Commit messages — český styl

Tento repozitář používá commit messages v češtině. Drž se těchto pravidel.

## Formát

```
<typ>: <stručný popis v 1. osobě jednotného čísla, bez tečky>

[volitelný delší popis — co a proč, ne jak]

[volitelná patička, např. odkaz na issue]
```

## Typy

| Typ        | Použití                                                  |
|------------|----------------------------------------------------------|
| `feat`     | nová funkcionalita                                       |
| `fix`      | oprava chyby                                             |
| `refactor` | změna kódu beze změny chování                            |
| `docs`     | jen dokumentace / komentáře                              |
| `test`     | jen testy                                                |
| `chore`    | údržba, konfigurace, dependencies                        |
| `style`    | formátování, mezery, středníky — žádná logika            |
| `perf`     | optimalizace výkonu                                      |

## Pravidla pro popis

- **1. osoba jednotného čísla, sloveso v infinitivu**: `přidat`, `opravit`, `odstranit`, `přesunout`. Ne `přidáno`, ne `přidávám`, ne `Added`.
- **Bez tečky na konci** prvního řádku.
- **Max 72 znaků** pro první řádek.
- **Diakritika vždy.**
- **Žádné emoji.**

## Příklady

```
feat: přidat přepínač tmavého režimu do hlavičky

Uživatelé žádali možnost přepnout do dark mode bez systémového nastavení.
Stav se ukládá do localStorage a respektuje prefers-color-scheme.
```

```
fix: opravit pád aplikace při prázdném seznamu objednávek
```

```
refactor: vytáhnout validaci formuláře do samostatného hooku
```

## Anti-patterns (nedělej)

- `Update README.md` → moc obecné, použij `docs: doplnit sekci o instalaci`
- `Opraveno` → minulý čas, žádný typ, žádný kontext
- `feat: Added new button.` → angličtina + minulý čas + tečka — vše špatně
- `WIP` jako finální commit → před mergem squash nebo přepiš

## Když si nejsi jistý

Pokud nevíš, jaký typ použít, zeptej se uživatele místo hádání. Pokud je změna kombinovaná (feat + fix), navrhni rozdělení do dvou commitů.
