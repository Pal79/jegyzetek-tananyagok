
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

# Takarítás
Ellenőrizzük, hogy sérültek-e az adatok:
```bash
git fsck
Checking object directories: 100% (256/256), done.
```
Ellenőrizzük le, mennyi adatot foglal egy .git könyvtárunk:
```bash
du -sb .git
```
Ekkor bájtban megadva láthatjuk az eredményt. Például:
```bash
81706	.git
```
Ha Kibibájtban szeretnénk:
```bash
du -sh .git
```
Az eredmény ehhez hasonló:
```bash
160K
```
Ha felesleges objektumok vannak, egy egyszerűen tömöríteni kellene, akkor használjuk a git gc parancsot:
```bash
git gc
```
A futás után egy lehetséges kimenet:
```bash
git gc
Counting objects: 3, done.
Writing objects: 100% (3/3), done.
Total 3 (delta 0), reused 0 (delta 0)
```
Ezek után ellenőrizzük újra a könyvtár méretét:
```bash
du -sb .git
70834	.git
```

```bash
du -sh .git
148K	.git
```

---

[Vissza](./main.md)

---
