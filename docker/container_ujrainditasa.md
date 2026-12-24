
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

# container újraindítása

## Logs
futás indítás visszajelzés nélkül:
```bash
docker create busybox ping google.com
```
indítás:
```bash
docker start ID
```
a háttérben futó container futásának ellenőrzése:
```bash
docker logs ID
```
megkapjuk az összes output-ot az indulásától kezdve mostanáig.

## Stop
```bash
docker stop ID
```

- 10 másodpercig vár a leállásig
- ha nem áll le a futó container
- akkor hívódik meg a kill

## Kill
```bash
docker kill ID
```
azonnali hatállyal leállítja a futó container-t

---

[Vissza](./main.md)

---
