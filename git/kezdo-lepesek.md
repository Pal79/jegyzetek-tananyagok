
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

# Kezdő lépések

## Bemutatkozás a Git számára
A git számára meg kell adni egy teljes nevet, és egy e-mail címet. Ez a név és cím fog megjelenni, minden commitban.
```bash
git config --global user.name "Keresztnév Vezetéknév"
git config --global user.email "joska@zold.and"
```
Ezek az adatok a ~/.gitconfig nevű fájlban kerülnek tárolásra, vagyis az adott felhasználónak globális lesz, vagyis minden projekthez ezt fogja használni.

Állítsuk be a kedvenc szövegszerkesztőnket. Linuxon, például ha telepítve van az mc:
```bash
git config --global core.editor mcedit
```

Windowson:
```bash
git config --global core.editor notepad
```

Sortörések automatikus cseréjének kikapcsolása:
```bash
git config --global core.autocrlf false
```

Állítsuk be színes kiíratás is:
```bash
git config --global color.ui true
```

Lekérdezés:
```bash
git config user.name
```

Beállítások lekérdezése:
```bash
git config --list
```

A lehetséges kimenete:
```bash
user.name=Pál Dániel
user.email=pal.daniel.79@gmail.com
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
remote.origin.url=git@github.com:Pal79/leirasok.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
branch.main.merge=refs/heads/main

```

Kérdezzük le, hol tárolja a git ezeket az adatokat:
```bash
git config --list --show-origin
```

---

[Vissza](./main.md)

---
