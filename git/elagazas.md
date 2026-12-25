
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](./main.md)

---

# Elágazás

## Elágazás létrehozása
Az elágazás a Git-ben a branch. A branch alparanccsal tudunk egy külön elágazás létrehozni. Amikor létrehozunk egy git projektet, a főágban dolgozunk, aminek a neve „master”. Az újabb elágazásnak, egy új nevet kell adnunk. Az elágazás létrehozása:
```bash
git branch <ujagneve>
```
Példa
```bash
git branch devel1
```
Ezek után egy külön ágon is fejleszhetünk: 

![elagazas-001.png](../pictures/git/elagazas-001.png)

A parancs, csak létrehozza a branch-et, de a HEAD nem áll át. Ha szeretnénk átállni a devel1 ágra, használjuk git checkout parancsot:
```bash
git checkout devel1
```
Egy másik példa kedvéért legyen egy projekt, amely három állományból áll, A1, B1 és C1. Lásd az ábrán: 

![elagazas-002.png](../pictures/git/elagazas-002.png)

A továbbfejlesztés eredményeként, létrejön a A2, B2 és C2, megint továbbfejlesztve A3, B3 és C3. Ha létrehozok egy branchet, akkor egy külön ágon másolat jön létre a három állományból. A képen az első commit után egy branchet is készítettünk, amely egy külön ágat alkot.

A létező branchek **listázásához** írjuk a parancssorba:
```bash
git branch
```
Ha létrehoztunk egy devel-1 branchet, akkor ehhez hasonlót kell lássunk a kimenetben:
```bash
  devel-1
* master
```
A * karakter mutatja az aktív branchet.

## Átállás másik elágazásra
Másik branch-re – elágazásra – átállás a checkout alparanccsal lehetséges:
```bash
git checkout <ujagneve>
```
A kiadott parancsok ez után a ujagneve nevű branch-on hajtódnak végre.

## Helyi és távoli branch
Alapértelmezetten csak a helyi brancheket láthatjuk. A helyi és távoli branchet a -a vagy --all kapcsolókkal tekinthetjük meg:
```bash
git branch -a
```

## Branch példa
Hozzunk létre egy devel-1 branchet:
```bash
git branch devel-1
```
Branch név általános példák:
```bash
    devel-1
    feature-1
    ficsor-1
    kiserlet-1
    fejlesztes-1
    sajatossag-1
    jokod
```
Álljunk át a devel-1 elágazásra:
```bash
git checkout devel-1
```
Álljunk vissza a főágra:
```bash
git checkout master
```
A -b azonnal létre hozza a devel-2 ágat, ha az nem létezik:
```bash
git checkout -b devel-2
```

## Branch példa ábrákkal
Tegyük fel, hogy van egy master águnk, ahol már volt 3 commit, vagyis van három pillanatképünk. Készítünk egy devel1 nevű ágat, a git branch devel1 paranccsal. A HEAD ettől nem áll át automatikusan. 

![elagazas-003.png](../pictures/git/elagazas-003.png)

Ha átállunk a git checkout devel1 utasítással a devel1 ágra, akkor a HEAD át áll, vagyis innentől kezdve a devel1 ágra mutat. 

![elagazas-004.png](../pictures/git/elagazas-004.png)

Fejlesztünk a devel1 ágon, majd a commit paranccsal elkészítjük a pillanatképet.

![elagazas-005.png](../pictures/git/elagazas-005.png)

Most visszaállunk a master ágra.

![elagazas-006.png](../pictures/git/elagazas-006.png)

A master ágon is fejlesztünk, majd a commit paranccsal elkészítjük a pillanatképet.

![elagazas-007.png](../pictures/git/elagazas-007.png)

## Branch törlése
Töröljük a branchet:
```bash
git branch -d devel-01
```
A nyomai megmaradnak.

Nyomtalanul törlés:
```bash
git checkout master
git branch -D devel-01
```
A -D esetén nem ellenőrzi, hogy volt-e merge, ezért óvatosan.

## Branch átnevezése
```bash
git branch -m devel-01 ficsor-01
```

## Branchek összefésülése
Adott a master és a fejlesztes branch. Szeretnénk a masterbe fésülni a fejlesztes branchet. Átváltok a master ágra, majd összefésülök:
```bash
git checkout master
git merge fejlesztes
gitk
```
A fast forward az jelenti problémamentesen össze lett fésülve. Ilyenkor a gitk-ban látszik hogy a két branch azonos.

Konfliktus esetén szerkesszük a fájlt és töröljük a >>>>, =====, >>>>> sorokat. Majd commit.

---

[Vissza](./main.md)

---
