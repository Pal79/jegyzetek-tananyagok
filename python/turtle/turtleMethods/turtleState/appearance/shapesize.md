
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

# turtle.**shapesize**(stretch_wid=None, stretch_len=None, outline=None)

# turtle.**turtlesize**(stretch_wid=None, stretch_len=None, outline=None)

## **Paraméterek**:
- stretch_wid – pozitív szám
- stretch_len – pozitív szám
- outline – pozitív szám

Visszaadja vagy beállítja a toll attribútumait x/y-stretchfactors és/vagy a körvonalat. Állítsa a resizemode-t "user"-re. Csak akkor, ha a resizemode "user"-re van állítva, akkor a teknős a nyújtási tényezőinek megfelelően kinyújtva jelenik meg: a stretch_wid az orientációjára merőleges nyújtási tényező, a stretch_len a tájolásának irányában lévő stretchfactor, a körvonal pedig az alakzat körvonalának szélességét határozza meg.

```python
>>> turtle.shapesize()
(1.0, 1.0, 1)
>>> turtle.resizemode("user")
>>> turtle.shapesize(5, 5, 12)
>>> turtle.shapesize()
(5, 5, 12)
>>> turtle.shapesize(outline=8)
>>> turtle.shapesize()
(5, 5, 8)
```

---

[Vissza](../../../../main.md)

---
