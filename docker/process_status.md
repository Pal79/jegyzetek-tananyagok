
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

# process status

```bash
docker ps
```
jelenleg futó container-ek listázására szolgál.

## az összes futó vagy épp már nem futó container-ek kilistázása

```bash
docker ps -a
```

| Megnevezés | Leírás |
| :--------- | :----- |
| CONTAINER_ID | a container egyedi azonosítója |
| IMAGE | az image neve, melyből az adott container lefutott |
| COMMAND | a parancs, amivel lefutott a container |
| CREATED | mikor lett létrehozva |
| STATUS | fut e, vagy mikor állt le a futása a container-nek |
| PORTS | mely porton fut vagy futott |
| NAMES | egyedi automatikusan létrehozott név |

container törlés:

```bash
docker rm CONTAINER_ID
```

összes container törlése:

```bash
docker container prune
```

image törlése:

```bash
docker system prune
```

összes image törlése:

```bash
docker system prune -a
```

---

[Vissza](./main.md)

---
