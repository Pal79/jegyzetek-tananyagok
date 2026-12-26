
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

# Címkézés
Az egyes commitok azonosítói elég barátságtalanok egy átlagember számára. Lehetőségünk van az egyes commitokhoz egy címkét rendelni, így az azonosító szám helyett, használhatjuk ezt a címként. Címkét a már végrehajtott commithoz rendelhetünk. A commit után csak írjuk be:
```bash
git tag cimke01
```
Ellenőrizzük a gitk paranccsal:
```bash
gitk
```
A használatban lévő címkéket lekérdezhetjük ha a tag alparancsnak nem adok meg paramétert:
```bash
git tag
```
Újabb commit után a címke az előző commithoz fog tartozni. Például:
```bash
echo "új sor" >> vmi.txt
git add vmi.txt
git commit
gitk
```
A címkék lehetővé teszik a könnyebb állapotváltást. Például:
```bash
git checkout cimke01
gitk
```
Itt még visszaválthatok az előző commitra:
```bash
git checkout master
```
Az újabb commithoz adjunk egy újabb címkét.
```bash
git tag cimke02
gitk
```
A diff parancs is könnyebben használható címkékkel:
```bash
git diff cimk01..cimke02
```
A címke a törölhető a következő módon:
```bash
git tag -d cimke02
```

---

[Vissza](./main.md)

---
