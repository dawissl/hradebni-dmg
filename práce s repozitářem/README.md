# Práce s repozitářem portfolia

Návod, jak spravovat své portfolio na GitHubu: kde co v repozitáři je, jak upravovat text a přidávat obrázky, jak ukládat verze (commit), jak pracovat z počítače a co dělat, když se verze rozejdou nebo vznikne konflikt.

Portfolio vzniká ze šablony [portfolio-simple](https://github.com/dawissl/portfolio-simple). Jak zapnout GitHub Pages a jak psát v Markdownu, najdete přímo v šabloně. Tady se řeší **práce s repozitářem**.

---

## Tři způsoby práce

Všechny tři pracují se stejným repozitářem a dají se kombinovat. Právě při kombinování ale musíte dodržet [zlaté pravidlo](#zlaté-pravidlo).

| Způsob | Kdy se hodí | Návod |
|---|---|---|
| **Web GitHubu** | rychlá oprava textu, nahrání obrázku, práce odkudkoli bez instalace | [1. Práce přes web](1-web-github.md) |
| **VS Code** | delší psaní, víc souborů najednou, náhled Markdownu, práce offline | [2. VS Code a terminál](2-vscode-terminal.md) |
| **Terminál (Git Bash)** | totéž co VS Code, jen příkazy; ukáže přesně, co Git dělá | [2. VS Code a terminál](2-vscode-terminal.md) |

Pokročilejší témata (větve, pull requesty, konflikty, rebase) jsou v části [3. Větve, pull requesty a konflikty](3-vetve-konflikty.md). Přečtěte si alespoň kapitolu o [rozcházejících se verzích](3-vetve-konflikty.md#1-když-se-verze-rozejdou). Do té situace se dřív nebo později dostane každý.

---

## Základní pojmy

| Pojem | Co znamená |
|---|---|
| **repozitář** (repo) | složka s projektem, ve které Git hlídá historii všech změn |
| **commit** | uložená verze (snímek) souborů se zprávou, co se změnilo |
| **push** | odeslání commitů z počítače na GitHub |
| **pull** | stažení nových commitů z GitHubu do počítače |
| **clone** | první stažení celého repozitáře do počítače |
| **větev** (branch) | samostatná linie historie; hlavní větev se jmenuje `main` |
| **pull request** (PR) | žádost o sloučení (merge) jedné větve do jiné, s možností kontroly |
| **konflikt** | dvě různé změny stejného místa v souboru; Git neví, kterou použít, a rozhodnout musí správce repozitáře |

![Kde jsou vaše soubory: pracovní složka → připraveno → lokální repozitář → GitHub](img/tri-mista.svg)

Při práci přes web GitHubu se nic z levé části neděje. Upravujete rovnou vzdálený repozitář. Při práci ve VS Code nebo v terminálu máte v počítači vlastní kopii a musíte ji s GitHubem synchronizovat (pull a push).

---

## Zlaté pravidlo

![Pracovní cyklus: pull, úpravy, stage, commit, push](img/cyklus.svg)

> **Než začnete pracovat v počítači, stáhněte si změny (`git pull`). Když skončíte, odešlete je (`git push`).**
>
> Když na to zapomenete a mezitím něco upravíte přes web (nebo z jiného počítače), verze se rozejdou a GitHub váš push odmítne. Co pak dělat, je v [části 3](3-vetve-konflikty.md#1-když-se-verze-rozejdou).
