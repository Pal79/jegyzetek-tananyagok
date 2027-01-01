
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](../../../../main.md)

---

# turtle.**left**(angle)

# turtle.**lt**(angle)

## **Parameters:** szög – egy szám (egész vagy lebegőpontos)
Fordítsa el a teknőst balra szögegységekkel. (A mértékegységek alapértelmezés szerint fokok, de beállíthatók a fok() és radians() függvényekkel.) A szög tájolása a teknős módtól függ, lásd mode().

```python
>>> turtle.heading()
22.0
>>> turtle.left(45)
>>> turtle.heading()
67.0
```

---

[Vissza](../../../../main.md)

---
