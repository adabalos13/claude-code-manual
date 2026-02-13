# Jak rozjet novou aplikaci s Claude Code

> Osvědčený postup z VinylBox projektu. Použij jako checklist pro každý nový nápad.

---

## Krok 0: Nápad (5 minut)

Než začneš cokoliv kódovat, popiš Claudovi svůj nápad. Stačí 2-3 věty:

```
Chci udělat appku na [CO TO DĚLÁ].
Je to pro [PRO KOHO].
Potřebuju [HLAVNÍ FUNKCE].
```

**Příklad z VinylBoxu:**
> "Chci udělat webovku na správu sbírky vinylů a CD. Je to pro mě, abych měl přehled co mám. Potřebuju skenování čárových kódů, napojení na Discogs a statistiky sbírky."

Claude ti pomůže vybrat tech stack - zeptá se na potřeby (databáze? mobilní? API?) a navrhne řešení.

---

## Krok 1: Založení projektu

### 1.1 Vytvoř složku a inicializuj projekt

```bash
# Příklad pro Next.js (osvědčený stack z VinylBoxu):
npx create-next-app@latest nazev-projektu --typescript --tailwind --app --eslint
cd nazev-projektu
```

### 1.2 Git + GitHub

```bash
git init
# Na GitHubu vytvoř nový repozitář, pak:
git remote add origin https://github.com/tvoje-jmeno/nazev-projektu.git
```

### 1.3 Environment variables

Vytvoř `.env.local` a zkontroluj, že je v `.gitignore`:

```bash
# .env.local - NIKDY NECOMMITUJ!
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
# ... další API klíče
```

---

## Krok 2: Dokumenty (nejdůležitější krok!)

Tohle je ta hlavní vychytávka. **Před psaním jakéhokoliv kódu** vytvoř 4 soubory v kořenu projektu. Claude si je vždy přečte jako první a díky nim ví, co a jak dělat. Je to "paměť projektu", protože context window se časem přeplní.

Řekni Claudovi: *"Pomoz mi vytvořit PRD.md pro mou appku"* a postupně projděte všechny čtyři dokumenty.

### 2a) `PRD.md` — Co stavíme

Product Requirements Document. Popisuje CO appka dělá.

```markdown
# PRD - Název Appky

## Vize
Jedna věta - co to je a proč to děláme.

## Cílová skupina
Pro koho to je.

## Klíčové funkce

### 1. Hlavní funkce
- Popis co to dělá
- Detaily chování

### 2. Další funkce
- ...

## User Stories
| ID | Jako | Chci | Abych |
|----|------|------|-------|
| US-01 | Uživatel | [akce] | [důvod] |

## Požadavky na UI/UX
- Responsivní design
- Čeština
- ...
```

**Tip:** Rozděl features do fází (Phase 1, 2, 3...). Nedělej všechno najednou.

### 2b) `TECHSTACK.md` — Čím to stavíme

Popisuje technologie a architekturu.

```markdown
# Tech Stack - Název Appky

## Frontend
- **Next.js 16** - React framework s App Router
- **Tailwind CSS v4** - styling
- **shadcn/ui** - UI komponenty

## Backend & Databáze
- **Supabase** (PostgreSQL) - hostovaná DB

## API integrace
- **Název API** - k čemu, endpoint, rate limity

## Hosting
- **Vercel** - deployment z GitHubu

## Struktura projektu
[strom složek]

## Databázové schéma
[SQL tabulky]

## Environment Variables
[seznam potřebných proměnných]
```

### 2c) `CLAUDE.md` — Pravidla pro AI (klíčový soubor!)

Tohle je soubor, který Claude čte VŽDY jako první. Definuje pravidla práce.

```markdown
# CLAUDE.md - Pravidla pro AI asistenta

## POVINNÉ: Dokumentace PŘED každým commitem

Po každé změně kódu MUSÍŠ aktualizovat:
1. **TODO.md** - označ hotové [x], přidej nové úkoly
2. **TECHSTACK.md** - pokud měníš API, DB, nebo strukturu
3. **PRD.md** - pokud měníš/přidáváš funkce

### Proč je to kritické
- Kontext se ZTRATÍ (context window overflow)
- Dokumentace = jediná "paměť" projektu

## Před KAŽDOU prací přečti:
- CLAUDE.md, TODO.md, PRD.md, TECHSTACK.md

## Příkazy pro vývoj
- `npm run dev` - vývojový server
- `npm run build` - produkční build
- `npm run lint` - kontrola kódu

## Konvence kódu
- Komponenty: PascalCase (AlbumCard.tsx)
- Funkce: camelCase (getAlbumById)
- DB sloupce: snake_case (cover_image)
- Jazyk UI: čeština

## Struktura projektu
[strom složek - aktualizuj průběžně]

## Workflow pro nové funkce
1. Přečti PRD.md - ověř, že funkce je v plánu
2. Zkontroluj TODO.md - najdi relevantní úkol
3. Prostuduj existující kód
4. Implementuj
5. Otestuj (npm run build)
6. Aktualizuj dokumentaci
```

### 2d) `TODO.md` — Co je hotovo, co zbývá

Rozpad features na konkrétní checkboxy, rozdělené do fází.

```markdown
# TODO - Název Appky

## Legenda
- [ ] K udělání
- [x] Hotovo
- [ ] 🔥 Priorita

## Fáze 1: Základy
- [ ] Inicializace projektu
- [ ] Nastavení databáze
- [ ] Základní UI layout
- [ ] CRUD operace

## Fáze 2: Hlavní funkce
- [ ] Feature A
- [ ] Feature B

## Fáze 3: Integrace
- [ ] API napojení
- [ ] ...

## Bugs a technický dluh
(sem přidávej bugy jak je najdeš)
```

---

## Krok 3: Databáze

### 3.1 Supabase setup (osvědčené z VinylBoxu)

1. Jdi na [supabase.com](https://supabase.com) a vytvoř nový projekt
2. Zkopíruj URL a anon key do `.env.local`
3. Vytvoř `supabase/schema.sql` s databázovým schématem
4. Spusť SQL v Supabase SQL Editoru

### 3.2 Schema soubor

Uchovávej SQL schema v repozitáři - slouží jako dokumentace i jako záloha:

```sql
-- supabase/schema.sql
CREATE TABLE nazev (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  -- ... sloupce
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 3.3 Otestuj připojení

Řekni Claudovi: *"Vytvoř Supabase klienta a otestuj připojení k databázi"*

---

## Krok 4: Vývoj po fázích

### Zlaté pravidlo: Jedna fáze = jeden ucelený kus

Nedělej všechno najednou. Postup z VinylBoxu:

```
Fáze 1: Setup + základní UI + CRUD         ← appka funguje, byť jednoduše
Fáze 2: Filtry, řazení, vyhledávání        ← lepší UX
Fáze 3: Integrace (API, skenování...)      ← hlavní feature
Fáze 4: Statistiky, dashboardy             ← přidaná hodnota
Fáze 5: Polish, optimalizace               ← vyladění
```

### Po každé fázi:

1. **Otestuj** - `npm run build` musí projít
2. **Commitni** - s aktualizovanou dokumentací
3. **Aktualizuj TODO.md** - označ hotové úkoly
4. **Deploy** (volitelně) - ať vidíš výsledek na produkci

---

## Krok 5: Deploy na Vercel

### 5.1 První deploy

1. Pushni kód na GitHub
2. Jdi na [vercel.com](https://vercel.com), propoj GitHub repo
3. Nastav Environment Variables (stejné jako v `.env.local`)
4. Deploy!

### 5.2 Automatický deploy

Po propojení se Vercel automaticky deployuje při každém pushu na `main` branch.

```bash
git add . && git commit -m "popis změny" && git push
# → Vercel automaticky deployne novou verzi
```

---

## Osvědčený tech stack (z VinylBoxu)

| Kategorie | Technologie | Proč |
|-----------|-------------|------|
| Framework | **Next.js** (App Router) | SSR, API routes, optimalizace obrázků |
| Jazyk | **TypeScript** | Typová bezpečnost, méně bugů |
| Styling | **Tailwind CSS** | Rychlý vývoj, responsivita |
| Komponenty | **shadcn/ui** | Kvalitní, přístupné, kopíruješ jen co potřebuješ |
| Ikony | **Lucide Icons** | Konzistentní, lehké |
| Databáze | **Supabase** (PostgreSQL) | Zdarma tier, real-time, RLS |
| Hosting | **Vercel** | Nejlepší pro Next.js, free tier |
| Repo | **GitHub** | Verzování + propojení s Vercel |

**Poznámka:** Tohle nemusíš používat vždy. Pro jednoduchou appku bez databáze stačí Next.js + Vercel. Pro složitější věci můžeš přidat Supabase.

---

## Tipy a vychytávky

### shadcn/ui — přidávej jen co potřebuješ
```bash
# Nepřidávej celou knihovnu! Jen konkrétní komponenty:
npx shadcn@latest add button card input dialog
```

### API klíče — nikdy na frontend
Pokud potřebuješ volat externí API s klíčem, udělej to přes Next.js API route:
```
Frontend → /api/nazev/route.ts → Externí API
```
Tím zůstane klíč na serveru a není vidět v prohlížeči.

### Supabase RLS (Row Level Security)
Zapni pro produkci - chrání data na úrovni databáze.

### Obrázky z externích zdrojů
Přidej domény do `next.config.ts`:
```typescript
images: {
  remotePatterns: [
    { protocol: 'https', hostname: 'domena-obrazku.com' }
  ]
}
```

### Mobilní responsivita od začátku
S Tailwindem je to jednoduché - používej breakpointy:
```
grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3
```

### DB konverze názvů
Databáze používá `snake_case`, frontend `camelCase`. Vytvoř si konverzní funkci jednou a používej všude.

---

## Rychlý start — copy-paste pro Claudea

Až budeš mít nový nápad, pošli Claudovi tenhle prompt jako základ:

```
Mám nápad na novou appku: [POPIS NÁPADU]

Pomoz mi s tímhle postupem:
1. Vyber vhodný tech stack
2. Založ projekt (Next.js + TypeScript + Tailwind)
3. Vytvoř tyto dokumenty:
   - PRD.md (co stavíme, features po fázích, user stories)
   - TECHSTACK.md (technologie, struktura, DB schéma)
   - CLAUDE.md (pravidla pro AI, příkazy, konvence)
   - TODO.md (úkoly rozdělené do fází s checkboxy)
4. Nastav Supabase databázi (pokud potřebuju)
5. Začni s Fází 1

Jazyk UI: čeština
```

---

## Checklist — spusť nový projekt za 30 minut

- [ ] Popsat nápad Claudovi (2-3 věty)
- [ ] Vybrat tech stack
- [ ] `npx create-next-app@latest` + git init
- [ ] Vytvořit `PRD.md`
- [ ] Vytvořit `TECHSTACK.md`
- [ ] Vytvořit `CLAUDE.md`
- [ ] Vytvořit `TODO.md`
- [ ] Nastavit Supabase (pokud potřebuju DB)
- [ ] `.env.local` s proměnnými
- [ ] Spustit `npm run dev` — jede to!
- [ ] Začít Fázi 1

---

---

## Bonus: Co bych příště udělal líp (poučení z VinylBoxu)

> Vysvětleno jednoduše, se Scrum analogiemi. Nemusíš být programátor, abys tomu rozuměl.

### 1. CLAUDE.md — auto-memory pro projekt

**Scrum analogie: Retrospektiva, ale pro AI.**

Claude si při každé nové konverzaci "zapomene" všechno, co předtím dělal — jeho paměť (context window) se resetuje. `CLAUDE.md` je soubor, který si Claude přečte vždy jako první. Je to jeho jediná "paměť".

Vychytávka: přidej do něj sekci **"Známé problémy a řešení"**. Když narazíte na záludný bug a vyřešíte ho, zapíšeš to tam. Příště Claude ten samý bug vyřeší hned, místo aby ho zase 20 minut debugoval.

**V praxi řekni Claudovi:** *"Zapiš tohle do CLAUDE.md do sekce známé problémy."*

```markdown
## Známé problémy a řešení

### Obrázky se nenačítají
- Příčina: chybí doména v next.config.ts (remotePatterns)
- Řešení: přidat hostname do `images.remotePatterns`

### iOS Safari kamera nefunguje
- Příčina: html5-qrcode potřebuje specifický qrbox jako funkci
- Řešení: použít dynamický qrbox s CSS centeringem
```

---

### 2. Větve místo přímého pushe na main

**Scrum analogie: `main` = produkční release. Větev = Sprint práce.**

Git má něco jako "paralelní světy" — větve (branches). U VinylBoxu jsme dělali změny přímo na `main` větvi. To je jako kdyby vývojáři pushovali rovnou do produkce bez testování.

Lepší postup:
- **`main`** = to co běží na webu, co vidí uživatelé (vždy funkční)
- **`feature/barcode-scanner`** = rozpracovaná funkce (může být rozbitá)

Až je funkce hotová a otestovaná, "mergnete" ji zpět do main.

```bash
git checkout -b feature/nazev-funkce    # vytvoř novou větev
# ... práce na funkci ...
git push -u origin feature/nazev-funkce  # pošli na GitHub
# → Na GitHubu vytvoříš Pull Request
# → Merge do main → automatický deploy
```

**Pro hobby projekt:** Klidně pushuj na main, je to jednodušší. Ale jakmile máš appku, kterou reálně používáš (jako VinylBox), větve tě ochrání — když něco rozbiješ, stará verze pořád běží.

---

### 3. Testování na mobilu dřív

**Scrum analogie: Testovat s reálnými uživateli co nejdřív, ne až na konci sprintu.**

U VinylBoxu jsme skenování čárových kódů testovali na počítači a vypadalo to dobře. Pak jsme to otevřeli na iPhonu a... nefungovalo. Kamera se na iOS Safari chovala úplně jinak. Museli jsme to přepisovat.

**Tip:** Jakmile máš první deploy na Vercel (dostaneš URL typu `tvoje-appka.vercel.app`), otevři to na telefonu. Vercel deployuje automaticky — po každém pushu máš novou verzi i na mobilu.

Většina lidí dnes appky používá hlavně na telefonu, takže mobilní bugy chceš chytit co nejdřív.

---

### 4. Přidej si `.claude/settings.json` do projektu

**Scrum analogie: Definition of Done — pravidla nastavená jednou, platí automaticky.**

Když Claude Code spouští příkazy v terminálu (`npm run build`, `git commit`...), ptá se tě pokaždé na povolení. Klikáš "Ano, Ano, Ano..." — to je otravné u příkazů, které víš, že jsou bezpečné.

Soubor `.claude/settings.json` říká: *"Tyhle příkazy můžeš spouštět bez ptaní."* Je to whitelist bezpečných operací.

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run dev)",
      "Bash(npm run build)",
      "Bash(npm run lint)",
      "Bash(git *)"
    ]
  }
}
```

**Pozor:** Dej tam jen příkazy, kterým rozumíš. `npm run dev` (spuštění lokálního serveru) a `npm run build` (sestavení appky) jsou vždy bezpečné.

---

### 5. Seed data pro vývoj

**Scrum analogie: Testovací prostředí s reálnými daty, ne prázdná databáze.**

Představ si, že vyvíjíš VinylBox a máš nulové záznamy v databázi. Nevidíš, jak vypadá seznam alb, jestli se karty zobrazují správně, jak funguje filtrování. Musíš ručně přidat 5 testovacích alb pokaždé, když resetuješ databázi.

**Seed data** = předpřipravené testovací záznamy. Jeden SQL soubor, spustíš ho v Supabase, a máš v databázi 10 alb se všemi údaji. Okamžitě vidíš, jak appka vypadá "v reálu".

**V praxi řekni Claudovi:** *"Vytvoř seed.sql s 10 testovacími záznamy pro naši databázi."*

```sql
-- supabase/seed.sql
INSERT INTO albums (title, artist, year, genre, format)
VALUES
  ('Abbey Road', 'The Beatles', 1969, 'Rock', 'vinyl'),
  ('Dark Side of the Moon', 'Pink Floyd', 1973, 'Rock', 'vinyl');
```

---

### 6. Prettier + Tailwind plugin od začátku

**Scrum analogie: Coding standards — pravidla formátování, na kterých se dohodnete na začátku.**

**Prettier** = nástroj, který automaticky formátuje kód (odsazení, uvozovky, mezery...). Nemusíš řešit, jestli má být mezera tady nebo tam — Prettier to udělá za tebe.

**Tailwind plugin** = navíc řadí CSS třídy v Tailwindu do správného pořadí. Místo chaosu jako `"text-white p-4 bg-blue-500 flex mt-2 rounded"` dostaneš vždy konzistentní pořadí.

Nemusíš tomu rozumět dopodrobna. Prostě řekni Claudovi na začátku projektu: *"Nastav Prettier s Tailwind pluginem"* a od té chvíle se kód formátuje sám.

```bash
npm install -D prettier prettier-plugin-tailwindcss
```

---

### 7. Commituj po menších celcích

**Scrum analogie: Malé user stories místo jednoho obřího epicu.**

**Commit** = uložený bod v historii projektu. Jako "save" v počítačové hře.

Špatně: `commit: "Přidáno skenování, Discogs, filtrování a statistiky"`
→ Když se něco rozbije, nevíš co přesně způsobilo problém.

Dobře:
```
commit 1: "Přidána BarcodeScanner komponenta"
commit 2: "Napojení na Discogs API"
commit 3: "Přidáno filtrování podle žánru"
```
→ Když filtrování rozbije appku, vrátíš se ke commitu 2 a skenování + Discogs ti zůstanou.

**V praxi:** Po každém uceleném kusu řekni Claudovi: *"Commitni tuhle změnu."*

---

### 8. CHANGELOG.md pro větší projekty

**Scrum analogie: Release Notes — co je v každé verzi nového.**

`TODO.md` sleduje co **zbývá udělat**. `CHANGELOG.md` sleduje co **už bylo uděláno a kdy**.

Pro VinylBox to asi nepotřebuješ. Ale kdyby sis dělal appku, kterou sdílíš s kamarády nebo ji rozvíjíš rok, je fajn mít historii:

```markdown
# Changelog

## [0.3.0] - 2026-03-10
### Přidáno
- Export do CSV

## [0.2.0] - 2026-02-15
### Přidáno
- Skenování čárových kódů
- Discogs integrace

## [0.1.0] - 2026-02-10
### Přidáno
- Základní CRUD operace
- Filtrování a řazení
```

**Kdy to řešit:** Až budeš mít projekt, který rozvíjíš déle než měsíc. Pro jednorázové věci to nepotřebuješ.

---

### 9. Supabase types generování

**Jednoduše:** Automaticky vytvoří "kontrolní pravidla" z databáze.

TypeScript = jazyk, který kontroluje, že neděláš chyby. Třeba že do pole "rok" nedáš text místo čísla.

V databázi máš tabulku `albums` se sloupci jako `title` (text), `year` (číslo), `rating` (číslo 1-5). Na frontendu potřebuješ říct TypeScriptu: *"Album má title jako string, year jako number..."*

**Normálně** to píšeš ručně (a může se to rozejít s reálnou databází).
**S generováním** se to vytvoří automaticky — vždy přesně odpovídá tomu, co máš v Supabase.

**V praxi řekni Claudovi:** *"Vygeneruj TypeScript typy ze Supabase."* On ví co dělat.

```bash
npx supabase gen types typescript --project-id tvoje-id > src/types/database.ts
```

---

### 10. Claude Code `/memory` soubor

**Scrum analogie: `CLAUDE.md` = projektové normy. Memory = tvoje osobní preference napříč všemi projekty.**

`CLAUDE.md` je specifický pro jeden projekt (VinylBox má svůj, další appka bude mít svůj). Ale Claude Code má i **globální paměť** v `~/.claude/`, která funguje napříč všemi tvými projekty.

**Rozdíl:**
- `CLAUDE.md` ve VinylBoxu: *"Používej Supabase, UI v češtině, shadcn komponenty"*
- Globální paměť: *"Adam preferuje český jazyk UI, používá Next.js + Tailwind, je vibe coder — vysvětluj věci jednoduše"*

**V praxi řekni Claudovi:** *"Zapamatuj si, že vždy chci UI v češtině a vysvětlení bez technického žargonu."* A bude to platit v každé budoucí konverzaci, i v jiných projektech.

---

*Vytvořeno na základě workflow z VinylBox projektu (vinyl-collection), únor 2026*
