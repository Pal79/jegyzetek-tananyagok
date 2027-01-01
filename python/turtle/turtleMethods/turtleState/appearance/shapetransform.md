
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

# turtle.**shapetransform**(t11=None, t12=None, t21=None, t22=None)

## **Paraméterek**:
- t11 – a number (optional)
- t12 – a number (optional)
- t21 – a number (optional)
- t12 – a number (optional)

Beállítja vagy vissza adja a teknős alakzat aktuális transzformációs mátrixát.

Ha a mátrix egyik eleme sem adott, akkor a transzformációs mátrixot 4 elemből álló sorként adja vissza. Egyébként állítsa be a megadott elemeket, és alakítsa át a teknős alakot a t11, t12 első sorból és a t21, t22 második sorból álló mátrix szerint. A t11 * t22 - t12 * t21 determináns nem lehet nulla, különben hiba lép fel. Módosítsa a nyújtási tényezőt, a nyírási tényezőt és a dőlésszöget az adott mátrixnak megfelelően.

```python
>>> turtle = Turtle()
>>> turtle.shape("square")
>>> turtle.shapesize(4,2)
>>> turtle.shearfactor(-0.5)
>>> turtle.shapetransform()
(4.0, -1.0, -0.0, 2.0)
```

---

[Vissza](../../../../main.md)

---
