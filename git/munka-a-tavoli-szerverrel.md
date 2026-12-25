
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

# Munka a távoli szerverrel

![munka-tavoli-szerverrel.png](../pictures/git/munka-tavoli-szerverrel.png)

**TIPP**: Ha [https://github.com](https://github.com) szerverrel szeretnénk dolgozni, nézzük meg a következőt: [GitHub](github.md)

## Helyi változat létrehozása
A clone parancsot akkor használjuk, ha olyan tárolóval szeretnénk dolgozni, amelyik nem áll rendelkezésre a helyi gépünkön.

Ha szeretnénk dolgozni projekt1.git projekten, akkor a clone paranccsal töltsük le:
```bash
git clone 192.168.5.103:/home/git/projekt1.git
```
A javításokat visszatölthetjük, a push paranccsal.

A felhasználó a saját könyvtárára így is hivatkozhat:
```bash
git clone ssh://usernev@servernev/~/projekt1.git
```

```bash
git clone usernev@servernev:/~/projekt1.git
```

## Név URL összerendelés
Ahhoz, hogy a távoli gépre fel tudjunk tölteni létre kell hoznunk egy nevet és egy hozzátartozó URL-t.

Az elsődleges név szokásosan az **„origin”** szokott lenni.

Hogy milyen összerendelések vannak, a következő képen kérdezhetjük le:
```bash
git remote
```
Adjunk hozzá egy hozzárendelést:
```bash
git remote add origin ssh://usernev@servernev/~/repo/projekt1.git
```
Most megint nézzük meg, milyen összerendelések vannak:
```bash
git remote
```
Ha használjuk a -v kapcsolót is, akkor azt is kiírja milyen URL tartozik az adott névhez.

Ha szeretnénk megváltoztatni egy nevet akkor a „rename” alparancs segít:
```bash
git remote rename origin masiknev
```
Törlés:
```bash
git remote rm masiknev
```
URL javítása:
```bash
git remote set-url origin ssh://usernev@servernev/~/repo/projekt1.git
```
Másik példa:
```bash
git remote set-url origin git@192.168.5.103:/home/git/zold.git
```
Lekérdezés:
```bash
git remote get-url origin
```

## Tartalom frissítése
Szeretnénk egy távoli tárolóból frissíteni a munkakönyvtárunkat.

Lépjünk a munkakönyvtárba:
```bash
cd c:\tervek\zold
```
Feltételezzük, hogy be van állítva a távoli tároló:

Leszedjük a tároló tartalmát:
```bash
git pull origin master
```
A pull parancsot, akkor szoktuk használni, ha rendelkezésünkre áll egy .git könyvtár. Ha nincs .git könyvtárunk, vagyis nincs munkaanyagunk, akkor git clone parancsot használjuk. A git pull parancs felülírja a helyi állományokat.

## Tartalom letöltése megtekintésre
A git fetch paranccsal úgy tölthetjük le az állományokat, hogy nem írja felül a helyi állományokat. Egy külön branchként töltődik le.

Letöltés:
```bash
git fetch origin master
```

Ezek után lesz egy remote/origin/master branch-ünk, ha erre váltunk, megnézhetjük a szerverről letöltött frissítést. Váltás a letöltött branch-re:
```bash
git checkout remotes/origin/master
```
A git diff paranccsal megnézhetjük a különbséget:
```bash
git diff master..origin/master
```
Ha szerverről leszedett állományok megfelelnek, akkor összeolvaszthatjuk a helyi állományokkal:
```bash
git merge master origin/master
```

## Feltöltés
Feltöltés:
```bash
git push origin master
```
A --tags kapcsolóval, a címkék is feltöltésre kerülnek, ha vannak.
```bash
git push --tags origin master
```
Egyszerre két branch is feltölthető:
```bash
git push origin master devel
```
A git push után mindig meg kell adni az origin master (vagy amit használunk). Megadható, hogy legyen mindig ez az alapértelmezés:
```bash
git push --set-upstream origin master
```
Innentől kezdve elég ez:
```bash
git push
```
Ha git clone paranccsal szedtük le a munkaanyagot, akkor elég a git push parancs:
```bash
git push
```

## Távoli tárolóból szeretnénk dolgozni
Ha nincs példányunk a projektből:
```bash
git clone usernev@valahol.hu:projektnev
```

## Mit tartalmaz a távoli tároló?
A show parancs közbeiktatásával azt is megtudhatjuk mit tud rólunk a távoli szerver.
```bash
git remote show origin
```

## Távoli tároló utolsó commit
```bash
git rev-parse origin/master
```
Például:
```bash
$ git rev-parse origin/master
817c888d15575a0fedfa78280bdc42a18f956168
```

## gitk
A **gitk** egy git tároló böngésző.

Megmutatja a tárolóban történt változásokat, a kiválasztott commitokat. A gitk ezeket vizuálisan is megjeleníti, miközben megmutatja a commitok kapcsolatát.

Egyik gyakran használt kapcsolója a --all, amely az összes változat megmutatására utasít. Ha ezt nem használjuk, akkor csak az aktuális változat, például a master ágat mutatja.

## Távoli elágazások
```bash
git branch -a
```
Kezdőpont ez legyen:
```bash
git checkout -b fejlesztes remotes/origin/fejlesztes
```
Helyben is létrejön és aktív is lesz.

---

[Vissza](./main.md)

---
