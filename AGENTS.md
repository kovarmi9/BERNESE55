# BERNESE55 – instrukce pro Codex

## Účel projektu

Projekt slouží k vědecké analýze výstupů Bernese GNSS Software 5.5 při zpracování družicových drah systému DORIS.

Samotné výpočty probíhají na vzdáleném linuxovém serveru Amálie na Geodetické observatoři Pecný (VÚGTK). Tento repozitář slouží především ke stahování výstupních dat, jejich lokálnímu ukládání, zpracování a analýze v Pythonu.

## Hlavní cíle

- Vytvořit Python skripty pro stahování výstupů Bernese 5.5 z Amálie prostřednictvím SSH, SCP nebo SFTP.
- Ukládat stažená data do přehledné lokální adresářové struktury.
- Umožnit výběr dat podle kampaně, družice, výpočetní varianty a časového období, pokud to struktura výstupů umožňuje.
- Zpracovávat družicové dráhy, výpočetní protokoly a další relevantní výstupy.
- Vytvářet Jupyter notebooky pro porovnávání drah, statistickou analýzu a vizualizaci výsledků.
- Zajistit reprodukovatelnost vědeckých experimentů.

## Navrhovaná struktura projektu

```text
BERNESE55/
├── data/           # Stažená data z Amálie
├── scripts/        # Python skripty pro stahování a další úlohy
├── src/            # Opakovaně použitelné Python funkce
├── notebooks/      # Jupyter notebooky
├── results/        # Výsledky analýz, grafy a tabulky
├── AGENTS.md
├── README.md
└── .gitignore
```

Struktura je počáteční návrh. Rozšiřuj ji postupně podle skutečných potřeb projektu.

## Práce se serverem Amálie

- Výchozím účelem připojení je čtení a stahování souborů.
- Před implementací ověř způsob připojení, vzdálené adresáře a názvy souborů s uživatelem.
- Nevymýšlej neověřené cesty ani parametry Bernese.
- Bez výslovného souhlasu uživatele nespouštěj vzdálené výpočty, neměň konfigurace, neupravuj ani nemaž soubory na serveru.
- Nepřepisuj existující výsledky bez souhlasu uživatele.
- Při stahování zachovávej informaci o původu dat, kampani, družici, variantě a období, pokud je známá.
- Ošetři chyby připojení, neexistující soubory a neúplné přenosy.
- Ověřuj identitu SSH serveru; nevypínej kontrolu jeho klíče.

## Pravidla pro Python a Jupyter

- Piš jednoduchý, přehledný a srozumitelný kód.
- Používej výstižné názvy, typové anotace a dokumentaci funkcí.
- Odděluj konfiguraci připojení a výběru dat od vlastní implementace.
- Opakovaně použitelné funkce ukládej mimo notebooky.
- Notebooky používej zejména pro analýzu, interpretaci a vizualizaci dat.
- Při analýze ověřuj jednotky, časové škály a souřadnicové systémy.
- Preferuj přenositelnost mezi Windows a Linuxem a minimum zbytečných závislostí.
- Zvaž využití existujícího kódu z projektu MasterThesis-DorisAnalysis (https://github.com/kovarmi9/MasterThesis-DorisAnalysis) po ověření jeho vhodnosti.

## Git a ochrana dat

- Do Gitu neukládej stažená výzkumná data, hesla, privátní SSH klíče ani neveřejné konfigurace serveru.
- Nastav `.gitignore` tak, aby vylučoval obsah `data/`, lokální tajné konfigurace a další neveřejné či objemné výstupy.
- Nezveřejňuj interní informace VÚGTK bez příslušného svolení, a to ani v privátním repozitáři.
- Git commit a push prováděj pouze na pokyn uživatele.

## Způsob spolupráce

- Pracuj postupně a vysvětluj navrhovaná řešení v češtině.
- Před rozsáhlejší implementací projednej návrh s uživatelem.
- Průběžně dokumentuj ověřené informace a důležitá rozhodnutí v README.md nebo další dokumentaci.
- Jasně rozlišuj ověřené informace, předpoklady a návrhy.
- Nevytvářej zbytečně složitou architekturu.

## Počáteční postup

1. Prozkoumej lokální repozitář a navrhni základní adresářovou strukturu.
2. S uživatelem ověř způsob připojení k Amálii a umístění výstupů Bernese 5.5.
3. Navrhni jednoduchý skript pro stažení jednoho konkrétního souboru.
4. Po ověření funkčnosti rozšiř stahování na více souborů podle parametrů experimentu.
5. Následně připrav první Jupyter notebook pro analýzu stažených dat.

Samotné vytvoření tohoto souboru není pokynem ke spuštění výpočtů ani k připojení na server.
