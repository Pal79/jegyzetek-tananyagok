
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

# Archívum készítés
A munkakönyvtárról készíthetünk archívumot, adott formátumban. A hozzáférhető formátumok a -l vagy --list kapcsolóval kérdezhetők le.
```bash
git archive -l
```
LinuxMint rendszeren nálam a következő lehetőségeket kapom:
```bash
tar
tgz
tar.gz
zip
```
Tar csomag készítése
```bash
git archive HEAD > ../csomag.tar
```
Vagy tömörítve:
```bash
git archive HEAD | gzip > ../csomag.tar.gz
```
Esetleg adjuk meg a formátumot:
```bash
git archive HEAD --format=tar.gz > ../csomag.tar.gz
```

## Utolsó commit
Az utolsó előtti és az utolsó commit közötti keletkezett könyvtárak és fájlok archiválása:
```bash
git archive -o ../utolso.zip HEAD $(git diff --name-only --diff-filter=d HEAD^..HEAD)
```
- git diff --name-only --diff-filter=d HEAD^..HEAD
   - Az utasítás megadja az utolsó előtti és az utolsó commit könyvtárakat és fájlokat.
   - --name-only
      - a fájlokat tartalmak nélkül, mutatja.
   - --diff-filter=d
      - A törölt fájlokat nem szeretnénk.
   - HEAD^..HEAD
      - ez mondja meg mely fájlokról van szó
      - Az utolsó HEAD elhagyható: HEAD^..HEAD

Ha az utolsó előtti, előtti commit-tól szeretnénk:
```bash
HEAD-2..
```
Használhatjuk a tar parancsot is:
```bash
tar -czf utolso.tar.gz $(git diff --name-only --diff-filter=d HEAD^..HEAD
```

---

[Vissza](./main.md)

---
