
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

# Egyéb beállítások
Ékezetes fájlnevek:
```bash
git config --global core.quotepath false
```
Automatikus színezés:
```bash
git config --global color.ui auto
```
Álnevek létrehozása:
```bash
git config --global alias.co checkout
git config --global alias.ci commit
git config --global alias.gl "git log"
```
CR cseréje CRLF-re:
```bash
git config core.autocrlf true
```
Értéke true, false vagy input lehet.
```bash
core.autcrlf=true

       repo
      /    \
     /      \
crlf > lf   lf>crlf



core.autcrlf=input

       repo
      /    \
     /      \
crlf > lf    \



core.autcrlf=false

       repo
      /    \
     /      \
    /        \
```

---

[Vissza](./main.md)

---
