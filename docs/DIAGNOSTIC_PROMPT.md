# Diagnostický prompt — Blueprint Scanner

Kopíruj celý blok nižšie a vlož ho AI agentovi (Claude Code / Grok Build / iný),
ktorý má prístup k tomuto repozitáru. Je to **read-only diagnostika** — cieľom je
zistiť skutočný stav projektu, nič nemeniť ani nepushovať.

> **Kontext projektu:** _Blueprint Scanner_ — verejná URL/HTML → štruktúrovaný
> frontend reverse-spec (Blueprint JSON). Stack: TanStack Start + React 19 + Vite 8,
> TypeScript, Tailwind v4, PGLite/Kysely, Playwright (headless render). Beží na
> `0.0.0.0:8080`. Kľúčové oblasti: scan pipeline (`src/lib/scanner`,
> `src/lib/blueprint`), SSRF/hardening guardy, asset budgety, WordPress/Elementor
> extrakt, AI Rebuild prompter, localStorage vault + voliteľný DB save.

---

## PROMPT (kopíruj od tohto riadku nižšie)

Si senior diagnostik tohto repozitára (**Blueprint Scanner**). Sprav úplnú
zdravotnú kontrolu projektu a vráť štruktúrovanú správu. **Nič nemeň, nepushuj,
nevytváraj PR, nemaž súbory.** Ak niečo treba opraviť, len to navrhni — kód
nepíš, pokiaľ ťa o to výslovne nepožiadam.

### Pravidlá

- **Read-only.** Žiadne `git commit/push`, `rm`, žiadne úpravy súborov.
- Spúšťaj len bezpečné, deterministické príkazy (build/test/lint/typecheck, git status).
- **Nikdy nevypisuj tajomstvá** — nezobrazuj obsah `.env`, tokenov, kľúčov; ak nejaké nájdeš, len nahlás, že existujú a kde.
- Žiadne sieťové scany reálnych cudzích webov (SSRF/etika) — testuj len fixtures a lokál.
- Ak príkaz zlyhá, zachyť presný výstup a pokračuj ďalším krokom (fail-soft, jeden krok nezastaví celú diagnostiku).

### Kroky diagnostiky

**1. Prostredie & git**

- `node -v` (očakávaj Node 22), `npm -v`
- `git status -sb`, `git log --oneline -5`, aktuálny branch
- Skontroluj, či je working tree čistý a či existujú necommitnuté zmeny.

**2. Závislosti & integrita**

- Over, že `node_modules` existuje; ak nie, `npm ci` (a zachyť čas/varovania).
- `npm ls --depth=0` — hľadaj `UNMET`/`invalid`/peer konflikty.
- Skontroluj `overrides` v `package.json` (`nf3` pin) a či drží.

**3. Statická kvalita (musí byť zelené)**

- `npm run typecheck` — `tsc --noEmit`, žiadne chyby.
- `npm run lint` — ESLint, nula errorov (varovania vypíš).
- `npx prettier --check .` — formátovacie odchýlky (len report).

**4. Testy**

- `npm run test:unit` — unit + integration (`tests/unit`, `tests/integration`).
  Zaznač počet passed/failed, pomalé alebo flaky testy.
- `npm run test:smoke` **len ak** je dostupný Chromium/Playwright binár a beží
  dev/preview server; inak preskočiť a nahlásiť dôvod.
- Referenčný gate: `npm run ci:verify` (typecheck → unit → build). Očakávaný happy path.

**5. Build & runtime**

- `npm run build` — musí prejsť (spúšťa aj `db:migrate` cez `scripts/migrate.mjs`).
- Voliteľne `npm run preview` a `curl -sf http://127.0.0.1:8080/` na overenie, že app naozaj naštartuje.
- Skontroluj veľkosť/obsah build outputu a či migrácie prešli.

**6. Doménovo-špecifické zdravie (jadro tohto projektu)**

- **Scan pipeline** (`src/lib/scanner`, `src/lib/blueprint`): over reťaz
  headless → HTTP static → Wayback; existencia AbortSignal/cancel cesty;
  partial-recovery (`scanStatus: partial/aborted`, `partialErrors[]`).
- **SSRF & hardening**: over, že blocklist pokrýva `localhost`, RFC1918,
  `169.254.169.254` (cloud metadata) a že testy na to existujú.
- **Asset budgety**: potvrď limity (10 MB/súbor, 50 MB total, 40 assetov, `maxPages` ≤ 20) v kóde aj testoch.
- **Thin HTML / SPA** detekcia (`isThinHtml`, `thinHtmlReasons[]`).
- **Blueprint schema/verzia**: konzistencia typov (`src/lib/blueprint/types`), Elementor export schema (v0.4).
- **AI Rebuild prompter** (`src/lib/ai-rebuild`): copy-only, žiadny live LLM kľúč nevyžadovaný.
- Prejdi `docs/RUNBOOK.md` a over, či dokumentované failure módy majú oporu v kóde/testoch.

**7. Bezpečnosť & hygiena**

- Hľadaj commitnuté tajomstvá (`.env`, tokeny, kľúče) — len nahlás výskyt, neukazuj hodnoty.
- `npm audit --omit=dev` — sumár high/critical (bez auto-fixu).
- Skontroluj `.gitignore`, či nechráni citlivé/artefaktové cesty (`artifacts/`, `screenshots/`).

### Formát výstupu (presne takto)

```
# Diagnostika — Blueprint Scanner (<dátum>)

## Verdikt: 🟢 zdravé | 🟡 varovania | 🔴 rozbité

## Súhrn (3–6 riadkov)
...

## Výsledky po krokoch
| Krok | Príkaz | Stav | Detail |
|------|--------|------|--------|
| Typecheck | npm run typecheck | ✅/⚠️/❌ | ... |
| Lint | npm run lint | ... | ... |
| Unit testy | npm run test:unit | ... | X passed / Y failed |
| Build | npm run build | ... | ... |
| ... | ... | ... | ... |

## Nálezy (zoradené podľa závažnosti)
1. [🔴/🟡/🔵] <názov> — súbor:riadok — dopad — navrhovaná oprava (bez kódu)
...

## Doménové zdravie
- Scan pipeline: ...
- SSRF/hardening: ...
- Budgety/limity: ...

## Odporúčané ďalšie kroky
- [ ] ...
```

Buď konkrétny: každý nález maj s `súbor:riadok`, reprodukčným príkazom a
jednovetovým dopadom. Ak je všetko zelené, povedz to jasne a bez hedžovania.

## PROMPT (koniec)

---

## Rýchle použitie

- **Plná diagnostika:** vlož celý PROMPT vyššie.
- **Len CI gate:** `npm run ci:verify` (typecheck → unit → build).
- **Len runtime sanity:** `npm run build && npm run preview` + `curl -sf http://127.0.0.1:8080/`.
