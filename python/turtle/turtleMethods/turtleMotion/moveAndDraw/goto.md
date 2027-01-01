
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

# turtle.**goto**(x, y=None)

# turtle.**setpos**(x, y=None)

# turtle.**setposition**(x, y=None)

## **Paraméterek:**
 - x – szám vagy számpár/vektor
- y – egy szám vagy None

Ha y értéke Nincs, akkor x-nek egy koordinátapárnak vagy egy Vec2D-nek kell lennie (pl. a pos() függvény visszaadja).

Mozgassa a teknőst abszolút helyzetbe. Ha a toll lefelé van, húzzon vonalat. Ne változtassa meg a teknős tájolását.

```python
>>> tp = turtle.pos()
>>> tp
(0.00,0.00)
>>> turtle.setpos(60,30)
>>> turtle.pos()
(60.00,30.00)
>>> turtle.setpos((20,80))
>>> turtle.pos()
(20.00,80.00)
>>> turtle.setpos(tp)
>>> turtle.pos()
(0.00,0.00)
```

---

[Vissza](../../../../main.md)

---
