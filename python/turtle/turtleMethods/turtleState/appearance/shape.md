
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

# turtle.**shape**(name=None)

## **Paraméterek**: name – egy karakterlánc, amely érvényes alaknév
A teknős alakjának beállítása megadott névvel, vagy ha nincs megadva a név, akkor adja vissza az aktuális alakzat nevét. A névvel rendelkező alakzatnak szerepelnie kell a TurtleScreen alakzatszótárában. Kezdetben a következő sokszög alakzatok léteznek: "arrow", "turtle", "circle", "square", "triangle", "classic".

```python
>>> turtle.shape()
'classic'
>>> turtle.shape("turtle")
>>> turtle.shape()
'turtle'
```

---

[Vissza](../../../../main.md)

---
