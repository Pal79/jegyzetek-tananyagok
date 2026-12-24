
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

# Create és start

google ping-elése

```bash
docker run busybox ping google.com
```

- futás ellenőrzése:
   - nyiss egy másik terminal-t és nézd meg a ```docker ps``` paranccsal az erdményt.

- kilépés:

```bash
Ctrl+C
```

## create:

```bash
docker create hello-world
```

a create után visszakapunk egy azonosítót:

```bash
1e9b9535289f6aa482dc60be474a873c881af6287c9a04fa5b6ec880c22bd9b5
```

## start

container elindítása:

```bash
docker start ID
```

ha szeretnénk, hogy jelezzen nekünk a container, hogy tényleg lefutott:

```bash
docker start -a ID
```

tehát a container futása így történik:

```bash
docker create hello-world
```

```bash
docker start -a ID
```

megegyezik ezzel:

```bash
docker run hello-world
```

---

[Vissza](./main.md)

---
