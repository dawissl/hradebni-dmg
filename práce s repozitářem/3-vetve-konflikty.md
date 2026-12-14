# 3. Větve, pull requesty a konflikty

[← Rozcestník](README.md) · [1. Web](1-web-github.md) · [2. VS Code a terminál](2-vscode-terminal.md) · **3. Větve, pull requesty, konflikty**

Pokročilejší práce s repozitářem. **Kapitoly 1 a 2 si přečtěte v každém případě.** Rozcházející se verze a konflikt potkají každého, kdo pracuje přes web i z počítače, nebo z víc počítačů. Větve a pull requesty (kap. 4 a 5) se hodí hlavně pro týmové projekty a pro pokusy, které nemají hned skončit na webu.

---

## 1. Když se verze rozejdou

### Jak to vznikne

Typická situace:

1. Ve škole upravíte `about.md` **přes web GitHubu** (commit C).
2. Doma otevřete VS Code, **zapomenete na pull**, upravíte blok a commitnete (commit D).
3. Dáte push a GitHub ho **odmítne**.

![GitHub má commit C, počítač má commit D – push je odmítnut](img/rozchazeni.svg)

Git nedovolí push, který by na GitHubu přepsal commit C. Vy ho v počítači nemáte, takže by se ztratil.

V terminálu to vypadá takto:

```console
$ git push
To https://github.com/jan-novak/portfolio.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/jan-novak/portfolio.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
```

Ve VS Code vyskočí hláška *Can't push refs to remote. Try running "Pull" first to integrate your changes.*

### Řešení

Nejdřív si stáhněte, co je na GitHubu, a pak teprve pushněte:

```console
$ git pull
Successfully rebased and updated refs/heads/main.

$ git push
To https://github.com/jan-novak/portfolio.git
   8f7346c..96f2087  main -> main
```

Ve VS Code stačí kliknout na **⟳ Sync Changes** (nebo **⋯ → Pull** a pak **Push**).

Pokud jste upravovali **různé soubory nebo různá místa** v souboru, Git změny spojí sám a je hotovo. Pokud jste vy a GitHub změnili **stejný řádek**, vznikne **konflikt**, viz [kap. 2](#2-konflikt).

### Když `git pull` skončí chybou „divergent branches“

```console
$ git pull
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint:
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
…
fatal: Need to specify how to reconcile divergent branches.
```

Git se ptá, **jakým způsobem** má vaše a vzdálené commity spojit. Nic se nepokazilo. Napište:

```bash
git pull --rebase
```

a pro příště si nastavte výchozí chování (stačí jednou):

```bash
git config --global pull.rebase true
```

Co je rebase a proč ho doporučuju, vysvětluje [kap. 3](#3-merge-nebo-rebase).

### Odložení rozpracovaných změn (git stash)

Pull nejde udělat, dokud máte v souborech změny, které nejsou v commitu:

```console
$ git pull
error: cannot pull with rebase: You have unstaged changes.
error: Please commit or stash them.
```

Máte dvě možnosti:

- **commitněte je** (`git add .` a `git commit -m "…"`) a pak pullněte. To je obvykle nejjednodušší.
- **odložte je stranou**, pullněte a vraťte je zpátky:
  ```bash
  git stash        # schová neuložené změny, soubory se vrátí do stavu posledního commitu
  git pull
  git stash pop    # vrátí schované změny zpět (i tady může vzniknout konflikt)
  ```

Ve VS Code: **⋯ → Stash → Stash**, pak Pull, pak **⋯ → Stash → Pop Latest Stash**.

### Jak se tomu vyhnout

- **Začněte práci pullem, skončete pushem.** Vždy.
- Neupravujte stejný soubor zároveň přes web a v počítači.
- Commitujte a pushujte průběžně. Čím déle máte změny jen u sebe, tím větší je šance na konflikt.

---

## 2. Konflikt

Konflikt nastane, když dvě verze změnily **stejné místo** ve stejném souboru a Git neví, která je správná. Rozhodnout musíte vy. Není to chyba ani nic nebezpečného, jen otázka, na kterou Git čeká odpověď.

### Jak konflikt vypadá

```console
$ git pull
Auto-merging about.md
CONFLICT (content): Merge conflict in about.md
error: could not apply a233c76... Zkrácené jméno
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
```

Do souboru Git vložil obě verze a oddělil je značkami:

```text
# O mně

<<<<<<< HEAD
Jmenuji se Petr Novák z 1.A.
=======
Jmenuji se Petr N.
>>>>>>> a233c76 (Zkrácené jméno)

## Zájmy
```

| Značka | Význam |
|---|---|
| `<<<<<<< HEAD` | začátek první verze |
| `=======` | hranice mezi verzemi |
| `>>>>>>> …` | konec druhé verze |

Konflikt vyřešíte tak, že soubor upravíte do podoby, kterou chcete mít, a **všechny tři značky smažete**. Můžete nechat jednu verzi, druhou, obě, nebo napsat úplně nový text.

### Řešení ve VS Code

![Konflikt ve VS Code s volbami Accept Current / Incoming / Both](img/konflikt-vscode.svg)

1. V panelu **Source Control** se soubor objeví v sekci **Merge Changes** s vykřičníkem. Otevřete ho.
2. Nad každým konfliktem jsou volby:
   - **Accept Current Change**: nechat zelenou verzi
   - **Accept Incoming Change**: nechat modrou verzi
   - **Accept Both Changes**: nechat obě pod sebou (pak je případně upravte ručně)
   - **Compare Changes**: zobrazit obě verze vedle sebe
3. Klikněte na volbu, nebo text upravte ručně. Zkontrolujte, že v souboru nezůstala žádná značka `<<<<<<<`, `=======`, `>>>>>>>`.
4. Uložte (**Ctrl + S**) a v Source Control klikněte u souboru na **+** (stage = „konflikt vyřešen“).
5. Klikněte na **Continue** (při rebase) nebo **Commit** (při merge).
6. Klikněte na **Sync Changes** (push).

> **Pozor na Current a Incoming při rebase.** Při `git pull --rebase` Git bere jako základ verzi z GitHubu a vaše commity na ni postupně „přehrává“. Proto je **Current (HEAD) = verze z GitHubu** a **Incoming = vaše změna**. Při obyčejném merge je to obráceně. Nejjistější je číst **text**, ne popisky: vyberte ten, který chcete mít.

U složitějších konfliktů pomůže tlačítko **Resolve in Merge Editor**. Otevře tři panely (obě verze a výsledek) a v každém konfliktu zaškrtáváte, co se má do výsledku převzít.

### Řešení v terminálu

```console
$ git status
interactive rebase in progress; onto 50e88c1
…
Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
        both modified:   about.md
```

1. Otevřete soubor (`code about.md`), upravte ho a smažte značky. Uložte.
2. Označte konflikt za vyřešený a pokračujte:
   ```bash
   git add about.md
   git rebase --continue
   ```
   Pokud se otevře editor se zprávou commitu, jen ho zavřete (ve VS Code zavřete záložku, ve Vimu **Esc** a `:wq` a **Enter**).
3. Odešlete výsledek:
   ```bash
   git push
   ```

Pokud jste pullnuli **merge** (bez rebase), místo `git rebase --continue` napište `git commit --no-edit`.

### Úniková cesta

Když se v konfliktu ztratíte, můžete se vrátit do stavu **před** pullem a zkusit to znovu:

```bash
git rebase --abort     # pokud probíhá rebase („rebase in progress“)
git merge --abort      # pokud probíhá merge („You have unmerged paths“)
```

Ve VS Code: **Ctrl + Shift + P** → `Git: Abort Rebase` (nebo `Git: Abort Merge`).

`git status` vždy napíše, který z těch dvou stavů právě probíhá.

---

## 3. Merge, nebo rebase?

Když máte vy i GitHub nové commity, Git je umí spojit dvěma způsoby:

![Srovnání merge a rebase](img/merge-vs-rebase.svg)

- **Merge** (`git pull --no-rebase`): obě linie spojí novým **slučovacím commitem** M („Merge branch 'main' of github.com…“). Nic se nepřepisuje, ale historie je plná slučovacích commitů a větví se.
- **Rebase** (`git pull --rebase`): vaše commity **odebere, stáhne nové commity z GitHubu a vaše commity přidá znovu na konec**. Historie je rovná, jako byste pullnuli včas. Vaše commity ale dostanou nové ID (D → D′).

**Doporučení pro portfolio: rebase** (`git config --global pull.rebase true`). Přeskládávají se jen vaše commity, které ještě nejsou na GitHubu, takže to nikomu nevadí a historie zůstane čitelná.

> **Pravidlo pro rebase:** nepřeskládávejte commity, které už jsou na GitHubu a pracuje s nimi někdo další. `git pull --rebase` tohle pravidlo dodržuje sám. Pozor ale na ruční `git rebase` a hlavně na **`git push --force`**. Ten na GitHubu přepíše historii a může smazat práci spolužáků. Bez porozumění ho nepoužívejte.

---

## 4. Větve

Větev je samostatná linie historie. Hlavní větev je `main` a z ní se staví web. Na vedlejší větvi můžete pracovat, commitovat i pushovat, a na webu se nic nezmění, dokud větev nesloučíte zpátky do `main`.

![Větev blok-08 odbočí z main a vrátí se přes pull request](img/vetve-pr.svg)

**Kdy se větev hodí:**
- **týmový projekt:** každý pracuje ve své větvi a změny se slučují přes pull request (kap. 5), takže si nepřepisujete práci
- rozpracovaný blok, který ještě nechcete ukazovat na webu
- pokus (nový vzhled, přestavba struktury), u kterého nevíte, jestli ho necháte

Pro běžné psaní portfolia stačí pracovat rovnou v `main`.

### Vytvoření větve a přepínání

| | Web GitHubu | VS Code | Terminál |
|---|---|---|---|
| **nová větev** | rozbalovací seznam **main** vlevo nahoře → napište název → **Create branch: … from main** | klik na název větve ve stavovém řádku vlevo dole → **+ Create new branch…** → název | `git switch -c blok-08` |
| **přepnutí** | stejný seznam → vyberte větev | klik na název větve → vyberte | `git switch main` |
| **odeslání nové větve** | (vzniká rovnou na GitHubu) | tlačítko **Publish Branch** | `git push -u origin blok-08` |
| **seznam větví** | **Branches** (nad seznamem souborů) | klik na název větve | `git branch -a` |

```console
$ git switch -c blok-08
Switched to a new branch 'blok-08'

$ git push -u origin blok-08
…
 * [new branch]      blok-08 -> blok-08
branch 'blok-08' set up to track 'origin/blok-08'.
```

`-u` stačí při prvním pushi nové větve. Propojí ji s větví na GitHubu, takže dál už stačí `git push` a `git pull`.

> **Vždy kontrolujte, na jaké větvi jste.** Ukazuje to `git status`, stavový řádek VS Code i seznam na webu. Častá chyba: commit na špatné větvi a pak hledání, proč se změna neobjevila na webu.

---

## 5. Pull request

Pull request (PR) je na GitHubu **žádost o sloučení** jedné větve do druhé, obvykle `blok-08` → `main`. Před sloučením se dají změny prohlédnout, okomentovat a případně opravit. V týmu tak spolužák zkontroluje vaši práci dřív, než se dostane do hlavní větve.

### Vytvoření a sloučení PR

1. Pushněte větev na GitHub (kap. 4).
2. Na GitHubu se v repozitáři objeví žlutý pruh ***blok-08* had recent pushes** a tlačítko **Compare & pull request**. Klikněte na něj.
   - Pokud tam pruh není: záložka **Pull requests** → **New pull request** → nastavte **base: `main`** ← **compare: `blok-08`**.
3. Vyplňte **název** (např. *Blok 8 – Střih videa*) a **popis** (co je hotové, na co se má kontrolor podívat).
4. Klikněte **Create pull request**.
5. Na záložce **Files changed** jsou všechny změny. Spolužák nebo vyučující může u řádků přidat komentář. Opravy uděláte dalšími commity do stejné větve a PR se aktualizuje sám.
6. Když je vše v pořádku: **Merge pull request** → **Confirm merge**.
7. Klikněte **Delete branch**. Větev už není potřeba, její commity jsou v `main`.
8. V počítači se přepněte zpátky a stáhněte výsledek:
   ```bash
   git switch main
   git pull
   git branch -d blok-08     # smaže větev i v počítači
   ```

### Konflikt v pull requestu

Pokud se mezitím změnila i `main` na stejných místech, GitHub v PR ukáže **This branch has conflicts that must be resolved**.

**Jednoduchý konflikt vyřešíte přímo na webu:**
1. Klikněte na **Resolve conflicts**.
2. V editoru uvidíte stejné značky `<<<<<<<`, `=======`, `>>>>>>>` jako v kap. 2. Upravte text a značky smažte.
3. Klikněte **Mark as resolved** a pak **Commit merge**.
4. PR už jde sloučit.

**Pokud je tlačítko neaktivní** (složitý konflikt), vyřešte ho v počítači. Stáhněte `main` do své větve:

```bash
git switch blok-08
git pull origin main          # stáhne a připojí změny z main → konflikt
# vyřešte konflikt jako v kap. 2 (úprava souboru, git add …)
git rebase --continue         # nebo git commit --no-edit, podle toho, co píše git status
git push --force-with-lease   # jen po rebase, viz poznámka níže
```

> Pokud se `main` připojila **rebasem** (výchozí při `pull.rebase true`), commity vaší větve dostanou nová ID a obyčejný `git push` bude odmítnut. Tady výjimečně použijte `git push --force-with-lease`. Přepíše **jen vaši větev** a jen pokud do ní mezitím nikdo jiný nepushnul. Na `main` to nedělejte nikdy. Kdo se chce force push úplně vyhnout, použije `git pull --no-rebase origin main` (merge) a pak obyčejný `git push`.

### Týmový projekt

- Autor repozitáře přidá ostatní v **Settings → Collaborators → Add people**. Pozvaní musí pozvánku přijmout (přijde e-mailem).
- Každý člen pracuje ve **své větvi** (např. `jan-uvod`, `petra-grafy`) a hotovou práci posílá přes **pull request**.
- PR sloučí někdo jiný než autor, ten druhý tím změny zkontroluje.
- Před začátkem práce: `git switch main`, `git pull` a teprve pak `git switch -c nova-vetev`. Nová větev tak vychází z aktuálního stavu.

---

## 6. Cvičení: vyrobte si konflikt naschvál

Nejlepší je si konflikt vyzkoušet v klidu, ne až když hoří odevzdání. Zabere to asi 15 minut.

1. V počítači udělejte `git pull`, ať máte aktuální stav.
2. **Na webu GitHubu** upravte v `about.md` první větu (např. připište třídu) a commitněte.
3. **Ve VS Code** (bez pullu!) upravte **stejnou větu** jinak a commitněte.
4. Zkuste push. Měl by být odmítnut (kap. 1).
5. Udělejte pull. Vznikne konflikt (kap. 2).
6. Vyřešte ho tak, aby výsledná věta obsahovala obě změny. Dokončete rebase a pushněte.
7. Prohlédněte si historii: `git log --oneline -5` nebo **Graph** ve VS Code. Oba commity (z webu i z PC) jsou za sebou.

Bonus: totéž zkuste s nastavením `git pull --no-rebase` a porovnejte historii (vznikne slučovací commit).

---

## 7. Tahák příkazů

| Příkaz | Co udělá |
|---|---|
| `git pull --rebase` | stáhne změny a vaše nové commity přeskládá na konec |
| `git pull --no-rebase` | stáhne změny a spojí je slučovacím commitem (merge) |
| `git stash` / `git stash pop` | odloží neuložené změny / vrátí je zpět |
| `git switch -c název` | vytvoří novou větev a přepne se na ni |
| `git switch název` | přepne na existující větev |
| `git branch -a` | vypíše všechny větve (i ty na GitHubu) |
| `git push -u origin název` | první push nové větve |
| `git branch -d název` | smaže větev v počítači (jen pokud je sloučená) |
| `git add soubor` | při konfliktu: označí soubor jako vyřešený |
| `git rebase --continue` | pokračuje v rebase po vyřešení konfliktu |
| `git rebase --abort` / `git merge --abort` | zruší rebase / merge, vrátí stav před pullem |
| `git log --oneline --graph --all` | historie všech větví jako graf |

---

## 8. Čemu se vyhnout

- **`git push --force`** na `main`: přepíše historii na GitHubu a smaže, co tam bylo navíc. Pokud vám ho radí internet nebo AI, zastavte se a nejdřív zjistěte, proč push neprošel (téměř vždy stačí `git pull`).
- **`git reset --hard`** bez porozumění nevratně smaže necommitnuté změny.
- **Mazání složky `.git`** nebo kopírování repozitáře jako obyčejné složky „pro jistotu“. Když je v repozitáři zmatek, `git status` a `git log` vám řeknou víc. Nejhorší případ: commitnuté změny jsou na GitHubu, složku smažte a udělejte nový `git clone`.
- **Commit se značkami konfliktu** (`<<<<<<<` v textu). Před dokončením vždy zkontrolujte, že v souboru žádné nezůstaly. Na webu by byly vidět.
