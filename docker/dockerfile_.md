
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

# Dockerfile

> A Dockerfile fő részei:

| parancs | Leírás |
| :------ | :----- |
| FROM | fájlrendszer amit használni akarunk (Base image) |
| RUN | belső parancsok részlege (pl.: java, python, nodejs,...) |
| CMD | alapértelmezett parancsok a container futtatásánál |

> Egy egyszerű alpine-linux felépítése java-8-al

```
FROM alpine

RUN apk --update add openjdk8-jre

CMD [ "java", "version" ]
```

> képfájl készítése a Dockerfile-ból:

```
docker build .
```

- majd az image futtatása:

```
docker run ID
```

- végeredmény:

```
openjdk version "1.8.0_402"
OpenJDK Runtime Environment (IcedTea 3.30.0) (Alpine 8.402.06-r0)
OpenJDK 64-Bit Server VM (build 25.402-b06, mixed mode)
```

---

[Vissza](./main.md)

---
