# 2. Práce ve VS Code a v terminálu

[← Rozcestník](README.md) · [1. Web](1-web-github.md) · **2. VS Code a terminál** · [3. Větve, pull requesty, konflikty](3-vetve-konflikty.md)

Při práci přes web upravujete soubory přímo na GitHubu. Tady si repozitář **stáhnete do počítače**, upravujete ho ve VS Code (případně jiném oblíbeném IDE) a změny pak odešlete zpátky. Každý krok jde udělat klikáním ve VS Code i příkazem v terminálu. Výsledek je stejný, VS Code totiž na pozadí spouští právě tyto příkazy.

![Pracovní cyklus: pull, úpravy, stage, commit, push](img/cyklus.svg)

---

## 1. Instalace (jednou)

| Program | Kde | Poznámka |
|---|---|---|
| **Git** | [git-scm.com/downloads](https://git-scm.com/downloads) | Ve Windows nechte při instalaci výchozí volby. Nainstaluje se i **Git Bash** (terminál) a přihlašování ke GitHubu. Na Macu stačí v Terminálu napsat `git --version` a potvrdit instalaci. |
| **VS Code** | [code.visualstudio.com](https://code.visualstudio.com) | Podporu Gitu má VS Code vestavěnou, žádné rozšíření není potřeba. |

Ověření v terminálu (Git Bash nebo terminál ve VS Code, který otevřete přes **Terminal → New Terminal** nebo **Ctrl + `**):

```bash
$ git --version
git version 2.47.1.windows.1
```

---

## 2. Představte se Gitu (jednou na počítači)

Git ke každému commitu zapisuje jméno a e-mail autora. Bez nich commit neudělá.

```bash
git config --global user.name "Jan Novák"
git config --global user.email "jan.novak@example.com"
git config --global pull.rebase true
git config --global core.editor "code --wait"
```

- **e-mail:** použijte ten, se kterým jste registrováni na GitHubu. Kdo ho nechce zveřejnit, najde náhradní adresu na GitHubu v **Settings → Emails** (`…@users.noreply.github.com`).
- **`pull.rebase true`:** když se verze rozejdou, `git pull` vaše commity přeskládá za ty z GitHubu. Bez tohoto nastavení skončí pull chybou *Need to specify how to reconcile divergent branches*. Podrobnosti v [části 3](3-vetve-konflikty.md#3-merge-nebo-rebase).
- **`core.editor`:** pokud Git potřebuje, aby se napsala zpráva, otevře ji ve VS Code místo terminálového editoru Vim.

Kontrola nastavení: `git config --global --list`

---

## 3. Stažení repozitáře do počítače – clone (jednou)

Nejdřív si zkopírujte adresu repozitáře. Na GitHubu v repozitáři klikněte na zelené tlačítko **Code**, vyberte **HTTPS** a zkopírujte adresu, např. `https://github.com/jan-novak/portfolio.git`.

### Ve VS Code

1. **Ctrl + Shift + P** → napište `Git: Clone` → Enter.
2. Vložte adresu repozitáře → Enter.
3. Vyberte složku, kam se repozitář uloží (např. `Dokumenty/skola`).
4. Na dotaz *Would you like to open the cloned repository?* klikněte **Open**.
5. Na dotaz, zda věříte autorům složky (*Do you trust the authors…*), klikněte **Yes, I trust the authors**.

### V terminálu

```bash
cd ~/Documents                    # přejde do složky, kam chcete repozitář uložit
git clone https://github.com/jan-novak/portfolio.git
cd portfolio                      # vstup do staženého repozitáře
code .                            # otevře složku ve VS Code
```

### Přihlášení ke GitHubu

Při prvním `push` se Git zeptá na přihlášení. Ve VS Code klikněte **Allow** / **Sign in with GitHub**. V Git Bash se otevře okno s volbou **Sign in with your browser**. Pak přihlášení potvrdíte v prohlížeči. Heslo k účtu se do terminálu nezadává, GitHub ho tam nepřijme.

> **Kam repozitář neukládat:** do složek synchronizovaných přes OneDrive, Google Drive nebo Dropbox. Synchronizace se s Gitem pere a umí rozbít složku `.git`. Na sdíleném školním počítači před odchodem vždy pushněte. Pokud složku pak smažete, nic neztratíte, všechno je na GitHubu.

---

## 4. Běžná práce ve VS Code

![Panel Source Control ve VS Code s popisem](img/vscode-source-control.svg)

Každé sezení vypadá takto:

1. **Otevřete složku** repozitáře: **File → Open Recent** nebo **File → Open Folder…**
2. **Stáhněte změny (pull):** v panelu **Source Control** (**Ctrl + Shift + G**) klikněte na **⋯ → Pull**, nebo dole ve stavovém řádku na **⟳**.
   - Když se VS Code zeptá *Would you like Code to periodically run "git fetch"?*, klikněte **Yes**. Ve stavovém řádku pak uvidíte, kolik commitů čeká ke stažení (↓).
3. **Upravujte soubory** a ukládejte přes **Ctrl + S**.
   - Náhled Markdownu: **Ctrl + Shift + V**, nebo vedle textu **Ctrl + K** a pak **V**.
   - Změněné soubory se v průzkumníku obarví: žlutě **M** (změněný), zeleně **U** (nový).
4. **Stage:** v Source Control najeďte na soubor a klikněte na **+**. Pro všechny soubory klikněte na **+** u nadpisu *Changes*.
   - Když nic nenastagujete a dáte rovnou Commit, VS Code se zeptá, jestli má přidat všechny změny. Odpovězte **Yes**.
5. **Zpráva a commit:** do pole nahoře napište, co se změnilo, a klikněte **✓ Commit** (nebo **Ctrl + Enter**).
6. **Odešlete změny (push):** tlačítko se změní na **Sync Changes 1↑**. Klikněte na něj. VS Code udělá pull i push najednou.

Za 1–2 minuty je změna na webu (kontrola v záložce **Actions** na GitHubu, viz [část 1](1-web-github.md#8-kontrola-že-se-změna-dostala-na-web)).

### Obrázky ve VS Code

- Obrázek zkopírujte do `portfolio/assets/images/` v průzkumníku souborů, nebo ho myší přetáhněte do panelu **Explorer** ve VS Code.
- Pokud obrázek přetáhnete **se stisknutým Shiftem** přímo do otevřeného `.md` souboru, VS Code sám vloží odkaz `![](…)` se správnou cestou.
- Pravidla pro názvy (malá písmena, bez mezer a diakritiky) platí stejně jako na webu.

### Historie ve VS Code

- **Timeline** (dole v panelu Explorer) ukazuje historii otevřeného souboru. Klikem na položku zobrazíte rozdíl oproti předchozí verzi.
- V panelu Source Control je sekce **Graph** s historií celého repozitáře, včetně větví.

---

## 5. Totéž v terminálu

Stejné sezení jako výše, jen příkazy. Řádky začínající `$` píšete vy (znak `$` se nepíše), ostatní vypisuje Git.

```console
$ cd ~/Documents/portfolio

$ git pull
Already up to date.

$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   portfolio/blocks/blok-03.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        portfolio/assets/images/blok3_render.png

$ git add .

$ git commit -m "Blok 3: doplněna reflexe a render"
[main a403538] Blok 3: doplněna reflexe a render
 2 files changed, 12 insertions(+)
 create mode 100644 portfolio/assets/images/blok3_render.png

$ git push
Enumerating objects: 13, done.
…
To https://github.com/jan-novak/portfolio.git
   33ca9c2..a403538  main -> main
```

Jak to číst:
- `Already up to date.`: na GitHubu nic nového není, můžete pracovat.
- `modified`: soubor, který Git zná a vy jste ho změnili.
- `Untracked files`: nové soubory, které Git zatím nesleduje.
- `git add .`: tečka znamená „všechno v aktuální složce“. Jednotlivý soubor přidáte zápisem `git add portfolio/blocks/blok-03.md`.
- `33ca9c2..a403538 main -> main`: push proběhl, GitHub teď má váš commit `a403538`.

> **`git status` je váš nejlepší kamarád.** Když nevíte, co se děje, napište ho. Řekne vám, na jaké větvi jste, co je změněné, co je připravené k commitu a často i co máte udělat dál (řádky v závorkách).

---

## 6. Tahák příkazů

| Příkaz | Co udělá |
|---|---|
| `git status` | co je změněné, připravené, na jaké jsem větvi |
| `git pull` | stáhne změny z GitHubu |
| `git add soubor` / `git add .` | připraví soubor / všechny změny do commitu |
| `git commit -m "zpráva"` | uloží verzi se zprávou |
| `git push` | odešle commity na GitHub |
| `git log --oneline -10` | posledních 10 commitů, každý na jednom řádku |
| `git diff` | co přesně jsem změnil (zatím bez add) |
| `git restore soubor` | **zahodí** neuložené změny souboru (vrátí poslední commit) |
| `git restore --staged soubor` | vrátí soubor z „připraveno“ zpět (změny zůstanou) |
| `cd složka` / `cd ..` | přejde do složky / o úroveň výš |
| `ls` | vypíše soubory v aktuální složce |
| `code .` | otevře aktuální složku ve VS Code |

Větve, slučování a konflikty: [tahák v části 3](3-vetve-konflikty.md#7-tahák-příkazů).

---

## 7. Časté chyby

**`fatal: not a git repository (or any of the parent directories): .git`**
Nejste ve složce repozitáře. Přejděte do ní (`cd ~/Documents/portfolio`). Ve VS Code otevřete správnou složku: ne nadřazenou, ne `portfolio/blocks`, ale tu, ve které je `README.md` a `_config.yaml`.

**`Author identity unknown` / `Please tell me who you are.`**
Chybí jméno a e-mail, viz [kap. 2](#2-představte-se-gitu-jednou-na-počítači).

**`! [rejected] main -> main (fetch first)`** při push
Na GitHubu je něco, co nemáte v počítači. Udělejte `git pull` a pak znovu `git push`. Podrobně v [části 3](3-vetve-konflikty.md#1-když-se-verze-rozejdou).

**`error: cannot pull with rebase: You have unstaged changes.`**
**`error: Your local changes to the following files would be overwritten by merge`**
Máte rozpracované změny, které nejsou v commitu. Nejdřív je commitněte (`git add .` a `git commit -m "…"`) a pak pullněte. Případně je odložte, viz [`git stash` v části 3](3-vetve-konflikty.md#odložení-rozpracovaných-změn-git-stash).

**V terminálu se otevřelo něco divného s `~` na začátku řádků a nejde to zavřít**
To je editor **Vim**. Git chce zprávu (napsali jste `git commit` bez `-m`, nebo se při pull vytváří slučovací commit). Zavřete ho takto: stiskněte **Esc**, napište **`:wq`** a dejte **Enter** (uloží a zavře). Aby se to neopakovalo, nastavte editor na VS Code ([kap. 2](#2-představte-se-gitu-jednou-na-počítači)).

**Push chce jméno a heslo a heslo nefunguje**
GitHub hesla v terminálu nepřijímá. Ve Windows přeinstalujte Git s výchozími volbami (obsahuje *Git Credential Manager*), nebo pushujte z VS Code, které přihlásí přes prohlížeč.

**Ve VS Code nevidím panel Source Control nebo v něm stojí „no folder opened“**
Otevřete **složku** repozitáře (File → Open Folder), ne jen jednotlivý soubor.
