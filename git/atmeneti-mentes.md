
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

# Átmeneti mentés
```bash
git status
touch ujfajl.txt
git add ujfal.txt
git commit
```
Módosítom a fájlt:
```bash
echo körte > ujfajl.txt
git status
```
Ezt a fájlt szeretnénk ideiglenesen eltenni:
```bash
git stash save "változat egy"
git status
```
Újra a régivel folytatom.
```bash
echo szilva > ujfajl.txt
git stash save "változat kettő"
git status
```
Két fájl átmeneti tárolóba került. Listázzuk ezeket a fájlokat:
```bash
git stash list
```
A kimenet ehhez hasonló lesz:
```bash
stash@{0}: On master: változat egy
stash@{1}: On master: változat kettő
```
Részletesebb információ:
```bash
git stash show
```
Esetleg a -p paraméterrel a különbségek is megjelennek.
```bash
git stash show -p stash@\{0}
```
A másik fájl:
```bash
git stash show -p stash@\{1}
```
Módosítás alkalmazása:
```bash
git stash apply
```
A legutoljára elmentett commitot alkalmazza.
```bash
git stash list
```
Fájl tartalmának ürítése:
```bash
git reset --hard
git stash list
```
Utoljára elmentett commitot törli és alkalmazza:
```bash
git stash pop
```
Megadhatjuk melyik commit legyen:
```bash
git stash pop stash@\{0}
git stash list
git status
```
Nézzünk bele a fájlba. Ott van.

Átmeneti tárolóból törlés:
```bash
git stash drop
```
Így, paraméter nélkül, az utolsót törli.

---

[Vissza](./main.md)

---
