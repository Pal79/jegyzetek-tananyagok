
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

# Cache

> ha újra építkezünk a már meglévő Dockerfile-ból, akkor a már meglévő elemeket, melyeket telepített a rendszer előzőleg, akkor azokat már a Cache-ből fogja építeni.

- redis hozzáfűzése a Dockerfile-ba

```
FROM alpine

RUN apk --update add openjdk8-jre
RUN apk --update add redis

CMD [ "java", "version" ]
```

- érdemes a már meglévő Dockerfile-ba a telepítendő részeket a már meglévő után beírni, kivéve ha egy függőség miatt hamarabb van rá szükség a felépítési folyamatban.

## Taggelés

- -t kapcsoló:
   - tagging

> image nevének megadása:

```
docker build -t username/imagename:latest .
```

- felépítése:
   - felhasználónév, mellyel regisztrálva vagyunk
   - az image elnevezése
   - verziószám megadása, vagy latest

> image elindítása:

```
docker run username/imagename
```

---

[Vissza](./main.md)

---
