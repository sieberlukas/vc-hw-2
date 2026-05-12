---
name: brand-colors
description: Brand color palette and usage guidelines for the Vibe Coding homework demo. Use whenever the user asks about colors, theming, palette, CSS variables, button/background/text colors, or any UI styling that needs to match the brand.
---

# Brand Colors — Vibe Coding Demo

Použij přesně tyto hodnoty. Nevymýšlej si vlastní odstíny ani je nezaokrouhluj.

## Primární paleta

| Role            | Název       | HEX       | Kdy použít                                            |
|-----------------|-------------|-----------|-------------------------------------------------------|
| Primary         | Vibe Indigo | `#4F46E5` | CTA tlačítka, odkazy, focus ring                      |
| Primary hover   | Indigo Deep | `#4338CA` | hover/active stav primárních prvků                    |
| Accent          | Sunset Coral| `#FB7185` | zvýraznění, badge, decorative highlights              |
| Success         | Mint        | `#10B981` | úspěšné stavy, validace OK                            |
| Warning         | Amber       | `#F59E0B` | upozornění, neblokující chyby                         |
| Danger          | Crimson     | `#EF4444` | destruktivní akce, blokující chyby                    |

## Neutrály

| Role            | HEX       | Použití                              |
|-----------------|-----------|--------------------------------------|
| Background      | `#0F172A` | dark mode pozadí                     |
| Surface         | `#1E293B` | karty, modaly v dark mode            |
| Border          | `#334155` | oddělovače v dark mode               |
| Text primary    | `#F8FAFC` | hlavní text na dark pozadí           |
| Text muted      | `#94A3B8` | sekundární text, popisky             |

V light mode invertuj: pozadí `#F8FAFC`, text `#0F172A`, border `#E2E8F0`.

## Pravidla použití

1. **Nikdy** nemíchej Vibe Indigo s Sunset Coral na stejném tlačítku — působí to chaoticky. Coral je výhradně pro decorative accenty.
2. **Kontrast WCAG AA**: Vibe Indigo na bílé je OK pro text 16px+. Pro menší velikosti použij Indigo Deep.
3. **CSS proměnné** generuj pod prefixem `--vc-`:
   ```css
   :root {
     --vc-primary: #4F46E5;
     --vc-primary-hover: #4338CA;
     --vc-accent: #FB7185;
     /* atd. */
   }
   ```
4. **Tailwind**: pokud projekt používá Tailwind, rozšiř `theme.extend.colors` namísto `theme.colors` (zachová default paletu jako fallback).

## Anti-patterns

- Žádné inline `style="color: #..."` — vždy přes CSS proměnnou nebo utility class.
- Žádný `red`, `blue`, `green` jako jméno — vždy sémantická role (`danger`, `primary`, `success`).
- Neměň hue per-page. Pokud potřebuješ víc variant, použij stávající škálu.
