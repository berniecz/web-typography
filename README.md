# Web Typography: skill pro Claude, Codex a ChatGPT

Skill ve formátu [Agent Skills](https://agentskills.io) (jeden soubor `SKILL.md`), který modelu dává pevná
typografická pravidla pro všechno, co vytváří s textem: webové stránky, HTML a React artefakty, dashboardy,
mockupy, e-maily i tiskové dokumenty A4 a PDF.

**Stažení:** [web-typography.zip](https://github.com/berniecz/web-typography/releases/latest/download/web-typography.zip)

## Co umí

- **Typová škála:** velikosti písma se odvozují ze základu a poměru (Major Second až zlatý řez),
  nevolí se nahodile. Výchozí nastavení pro web je 16 px a poměr 1,25, pro tisk A4 10 px a poměr 1,125.
- **Rozpočet velikostí a řezů:** v obsahu stránky nejvýš 4–6 velikostí, 2 řezy (regular/medium a bold)
  a 6–8 vizuálních variant. Řezy 800 a 900 jen pro velké titulky a drobné štítky.
- **Kurzíva a verzálky:** kurzíva jen se sémantickým důvodem, verzálky jen v krátkých popiscích a vždy s prostrkáním.
- **Výběr písma:** výchozí volby pro makety, doporučení podle oboru a u značkové práce si model řekne o firemní písma.
  Nejvýš dvě písma.
- **Řádkování, délka řádku, prostrkání:** konkrétní hodnoty pro web i tisk.
- **Tailwind:** převodní tabulky ze škály na třídy, včetně libovolných hodnot pro tisk.
- **Úpravy existujících dokumentů:** nejdřív audit všech velikostí, řezů a stylů, pak kompletní plán
  a změny v jednom kroku, ne po kouscích.

## Instalace

**Claude Code:** rozbal do `~/.claude/skills/` (pro všechny projekty) nebo do `.claude/skills/` v repozitáři.

**Claude.ai:** nahraj `web-typography.zip` v nastavení Skills.

**Codex:** rozbal do `~/.agents/skills/` nebo `.agents/skills/` v repozitáři.

**ChatGPT (Skills):** Plugins → Skills → Create → Upload from your computer → nahraj `web-typography.zip`.
Dostupnost Skills se liší podle tarifu.

Skill se spouští sám, jakmile model vytváří výstup s textem. Není potřeba o „hezkou typografii“ výslovně žádat.
