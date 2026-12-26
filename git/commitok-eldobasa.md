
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

# Commitok eldobása
Ha még nem volt commit, de a változásokat szeretném eldobni:
```bash
git reset --hard
```
Az utolsó commit óta eltelt minden változat eldobva.
```bash
git status
```
A fájlból is eltűnik.

A hash azonosítóra hivatkozva, a korábbi commitig is eldobhatók a változások.

Megnézem a naplót:
```bash
git log
```
Ha van lapozó program, kikapcoslható:
```bash
git --no-pager log
```
A --no-pager kapcsoló nélkül is megnézhetjük, de mivel lapozó program indul, a kilépés után eltűnik a képernyőről a kimenet.

Kikeresem az utolsó commitot amit még szeretnék megtartani.
```bash
git reset --hard 3483fg34
```
A HEAD ezentúl ide fog mutatni. A minimálisan 4 karaktert kell megadni az azonosítóból.
```bash
git reset --hard 3483
```

## Új fájlok
A git reset nem dobja el az új fájlokat. Ha ezeket szeretnénk törölni:
```bash
git clean -f
```
Ez tulajdonképpen a nem követett fájlokat törli.
- A -f nélkül és clean.requireForce git beállítás nélkül a git megtagadja a törlést.
- A -d hatására a nem követett könyvtárakat is bejárja.
- A -n hatására csak szimuláció történik.
- A -x hatására a .gitignore fájlban megadott fájlok és könyvtárakra is érvényes.
   - Szükséges a -d kapcsoló
- A -X hatására csak az „ignorált” fájlok kerülnek törlésre.

---

[Vissza](./main.md)

---
