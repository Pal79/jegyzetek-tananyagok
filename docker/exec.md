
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

# Exec, -i, -t

## a már futó container parancs hozzáadás
container létrehozás:
```bash
docker create busybox ping google.com
```
container indítás:
```bash
docker start ID
```

## Exec
ugyanezen docker-en másik parancs hozzáadás:
```bash
docker exec ID echo hello $USER
```

### -i, -t
- -i
   - rácsatlakoztat a futó programra
- -t
   - a kommunikáció szintaktikailag formázottságáért felel (szép lesz)

## az adott programhoz csatlakozás:
```bash
docker exec -it ID echo hello $USER
```
ha a futó programnak vannak input-jai, akkor rá tudunk csatalakozni a további interakciókhoz.  
rácsatlakozás a rendszerre az sh segítségével
```bash
docker exec -it ID sh
```
lecsatlakozás a container-ről:
```bash
exit
```
vagy 
```bash
Ctrl+D
```

## exec parancs nélküli indítás:
```bash
docker run -it busybox
```

---

[Vissza](./main.md)

---
