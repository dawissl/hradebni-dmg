# 1. Práce přes web GitHubu

[← Rozcestník](README.md) · **1. Web** · [2. VS Code a terminál](2-vscode-terminal.md) · [3. Větve, pull requesty, konflikty](3-vetve-konflikty.md)

Vše se dělá ve webovém prohlížeči na [github.com](https://github.com), nic se neinstaluje. Tato část popisuje i strukturu repozitáře a pravidla, která platí pro všechny způsoby práce.

---

## 1. Vytvoření vlastního repozitáře ze šablony

Uděláte jen jednou, na začátku studia.

1. Otevřete šablonu [github.com/dawissl/portfolio-simple](https://github.com/dawissl/portfolio-simple).
2. Klikněte na zelené tlačítko **Use this template** → **Create a new repository**.
3. Vyplňte:
   - **Owner:** váš účet
   - **Repository name:** např. `portfolio` (bez mezer a diakritiky; název bude součástí adresy webu)
   - **Public** – musí být veřejný, jinak GitHub Pages na bezplatném účtu nefunguje
4. Klikněte **Create repository**.
5. Zapněte GitHub Pages podle návodu v šabloně.

Adresa webu pak bude `https://vase-jmeno.github.io/nazev-repozitare/`.

> Šablona se jen **zkopíruje**. Změny ve vašem repozitáři se šablony ani spolužáků nijak nedotknou.

---

## 2. Co je v repozitáři

```
README.md                ← úvodní stránka webu (přehled bloků + odkazy)
about.md                 ← stránka „O mně“
_config.yaml             ← nastavení webu (jméno, popis, vzhled)
logo.png                 ← obrázek v záhlaví webu
portfolio/
├── blocks/blok-01.md    ← praktická část bloku (projekt)
├── teorie/teorie-01.md  ← teoretické pozadí bloku (pojmy)
└── assets/images/       ← obrázky a screenshoty
work/
└── blok-01/             ← vaše pracovní poznámky a rozpracované texty
    ├── draft.md
    ├── notes.md
    └── resources.md
```

| Složka / soubor | K čemu slouží |
|---|---|
| `portfolio/` | **Hotový** obsah, který se ukazuje na webu |
| `work/` | **Rozpracované** věci: poznámky, koncepty, odkazy. Sem si pište během práce na bloku a do `portfolio/` přeneste až hotový text. |
| `README.md` | Rozcestník. Když přidáte nový blok, přidejte sem odkaz. |
| `_config.yaml` | Upravte jen `title` (vaše jméno) a `description`. Ostatní řádky není třeba měnit (jen pokud chcete změnit vizuální styl apod.) |

Vzorové bloky jsou ukázka. Přepište je **vlastním** obsahem, nenechte v nich text o Kamilovi. Případně je můžete odstranit.

---

## 3. Úprava existujícího souboru

Je to nejčastější činnost: přepsat text, doplnit odstavec, opravit chybu.

1. V repozitáři klikněte na soubor, např. `portfolio/blocks/blok-01.md`.
2. Vpravo nahoře klikněte na **tužku** (*Edit this file*).
3. Upravte text. Na záložce **Preview** vidíte, jak bude vypadat.
4. Klikněte na zelené tlačítko **Commit changes...**.
5. V dialogu:
   - **Commit message:** stručně, jaká změna proběhla, např. `Blok 1: doplněn postup a reflexe`
   - nechte vybrané **Commit directly to the `main` branch**
6. Klikněte **Commit changes**.

Hotovo. Změna je uložená a za 1–2 minuty se objeví na webu.

> **Tip:** Na stránce repozitáře stiskněte klávesu **`.`** (tečka). Otevře se editor **github.dev** (vypadá jako VS Code). Můžete v něm upravit víc souborů najednou a uložit je jedním commitem (ikona větvení vlevo → napište zprávu → **Commit & Push**).

---

## 4. Vytvoření nového souboru nebo složky

GitHub nemá tlačítko „nová složka“. Složka vznikne sama, když do názvu souboru napíšete lomítko.

1. Otevřete složku, kam chcete soubor dát (např. `portfolio/blocks`).
2. Klikněte **Add file** → **Create new file**.
3. Napište název souboru, např. `blok-08.md`.
   - Napíšete-li `nova-slozka/soubor.md`, po napsání `/` se vytvoří i složka.
4. Napište obsah a uložte přes **Commit changes...** (jako v kroku 3).

**Pravidla pro názvy souborů a složek:**
- malá písmena, **bez diakritiky a mezer** (místo mezery `-`)
- dobře: `blok-08.md`, `blok8_schema.png`
- špatně: `Blok 8.md`, `Schéma zapojení.PNG`

Mezery a diakritika v názvech dělají problémy v odkazech na webu.

---

## 5. Nahrání obrázku

1. Otevřete složku `portfolio/assets/images`.
2. Klikněte **Add file** → **Upload files**.
3. Přetáhněte obrázek do okna (nebo klikněte na *choose your files*).
4. Dole napište commit message, např. `Blok 3: přidán render scény`.
5. Klikněte **Commit changes**.

Obrázek pak vložíte do textu bloku. Cesta je relativní ze složky `blocks` (`..` = o složku výš):

```markdown
![Render scény](../assets/images/blok3_render.png)
```

**Než obrázek nahrajete:**
- přejmenujte ho podle pravidel výše (`blok3_render.png`, ne `IMG_20260114_093512.jpg`)
- zmenšete ho, šířka do ~1600 px stačí; fotka z mobilu má klidně 5 MB
- velikost písmen v názvu musí přesně sedět: `obrazek.PNG` ≠ `obrazek.png`

---

## 6. Přidání nového bloku

Postup, kterým projdete na každý odborný blok:

1. **Během práce** si pište do `work/blok-XX/`:
   - `notes.md`: poznámky z hodin, nápady, co nefungovalo
   - `resources.md`: odkazy, které jste použili
   - `draft.md`: koncept textu
   
   Pro nový blok vytvořte složku `work/blok-08/` (viz kap. 4).
2. **Na konci bloku** vytvořte hotové soubory:
   - `portfolio/blocks/blok-08.md` (můžete zkopírovat strukturu z jiného bloku)
   - `portfolio/teorie/teorie-08.md`
3. Nahrajte obrázky do `portfolio/assets/images/` (kap. 5).
4. Do `README.md` přidejte odkazy:
   ```markdown
   ## **Blok 8 – Název bloku**
     - [Praktická část](portfolio/blocks/blok-08.md)
     - [Teoretické pozadí](portfolio/teorie/teorie-08.md)
   ```
5. Zkontrolujte web (kap. 8), že odkazy i obrázky fungují.

---

## 7. Přesun, přejmenování a smazání souboru

- **Přejmenování / přesun:** otevřete soubor → tužka → přepište název v poli s cestou nahoře. Pro přesun do nadřazené složky smažte část cesty klávesou Backspace na začátku pole. Pak **Commit changes**.
- **Smazání:** otevřete soubor → **⋯** (tři tečky vpravo nahoře) → **Delete file** → **Commit changes**.

Po přejmenování nebo přesunu opravte odkazy, které na soubor vedou (hlavně v `README.md`).

---

## 8. Kontrola, že se změna dostala na web

Po každém commitu GitHub web znovu sestaví (trvá 1–2 minuty).

1. V repozitáři otevřete záložku **Actions**.
2. Nahoře je poslední běh *pages build and deployment*:
   - 🟡 žlutá: běží, počkejte
   - ✅ zelená: hotovo, obnovte web (**Ctrl + F5**)
   - ❌ červená: sestavení selhalo, viz kap. 10
3. Případně se podívejte na hlavní stránku repozitáře. Vpravo v části **Deployments** je odkaz na web.

---

## 9. Historie a návrat k předchozí verzi

Každý commit je uložená verze. Nic se neztratí, i když text přepíšete nebo soubor smažete.

**Prohlížení historie:**
- celý repozitář: na hlavní stránce klikněte na **🕓 N Commits** (vpravo nad seznamem souborů)
- jeden soubor: otevřete soubor → **History**
- klikem na commit uvidíte, co se změnilo: červeně odebrané, zeleně přidané řádky

**Obnovení starší verze textu:**
1. Otevřete soubor → **History** → najděte commit, kdy byl text ještě v pořádku.
2. Klikněte na **⋯** u commitu → **View file** (nebo ikonu `<>` *Browse repository at this point*).
3. Zobrazí se soubor v té době. Klikněte na **Raw**, nebo text označte a zkopírujte.
4. Vraťte se na aktuální verzi souboru, otevřete úpravy (tužka), vložte starý text a uložte commitem `Obnovena předchozí verze bloku 3`.

**Obnovení smazaného souboru:** v historii repozitáře najděte commit, který soubor smazal, otevřete ho, u souboru dejte **⋯** → **View file** a obsah vytvořte znovu (kap. 4).

---

## 10. Řešení problémů

**Web ukazuje starou verzi**
- Počkejte, až je běh v **Actions** zelený, a obnovte stránku přes **Ctrl + F5** (Mac: **Cmd + Shift + R**).
- Zkuste anonymní okno prohlížeče.

**Obrázek se nezobrazuje**
- Sedí název přesně, včetně velkých/malých písmen a přípony (`.png` × `.jpg`)?
- Sedí cesta? Z `portfolio/blocks/` se jde `../assets/images/...`.
- Nemá název mezery nebo diakritiku?

**Odkaz vede na 404**
- V odkazu je cesta k `.md` souboru, např. `portfolio/blocks/blok-08.md`. GitHub ji na webu sám převede na stránku.
- Neodkazujte s lomítkem na začátku (`/about.md`). Na webu `vase-jmeno.github.io/portfolio/` by vedl mimo váš repozitář. Použijte `about.md`.

**V Actions je červený křížek**
- Klikněte na něj a přečtěte chybu. Nejčastěji jde o překlep v `_config.yaml` (odsazení, chybějící dvojtečka).
- Vraťte `_config.yaml` na poslední funkční verzi (kap. 9).

**Omylem jsem něco smazal(a) / přepsal(a)**
- Nic se neztratilo, viz kap. 9.

---

## 11. Zásady

✅ **Doporučuji**
- commitujte průběžně, ne jednou na konci pololetí
- pište srozumitelné commit message: co a proč (`Blok 2: doplněna reflexe`), ne `update` nebo `asdf`
- rozpracované věci držte ve `work/`, hotové v `portfolio/`
- po změně zkontrolujte web

❌ **Výrazně nedoporučuji**
- nenahrávejte hesla, osobní údaje (adresa, telefon) ani cizí fotky bez svolení; repozitář je **veřejný**
- nepřejmenovávejte `README.md`, `_config.yaml` a složku `portfolio/`
- nenahrávejte obrovské soubory (videa, `.exe`, celé projekty v ZIPu). U videa dejte odkaz na YouTube nebo Disk, u kódu odkaz na samostatný repozitář projektu.
- pro běžnou práci na portfoliu nejsou větve ani pull requesty potřeba; kdy se hodí, je v [části 3](3-vetve-konflikty.md)
- pokud máte repozitář i v počítači (VS Code), před začátkem práce **vždy nejdřív stáhněte změny** (`git pull`), viz [část 2](2-vscode-terminal.md)
