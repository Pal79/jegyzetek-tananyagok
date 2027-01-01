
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

# turtle.**tiltangle**(angle=None)

## **Paraméterek**: angle – egy szám (opcionális)
Beállítja vagy vissza adja az aktuális dőlésszöget. Ha adott a szög, forgassa el a teknős alakot, hogy a szög által meghatározott irányba mutasson, függetlenül az aktuális dőlésszögétől. Ne változtassa meg a teknős fejét (mozgásirányát). Ha a szög nincs megadva: adja vissza az aktuális dőlésszöget, pl.: a teknős alakja tájolása és a teknős feje (mozgásiránya) közötti szög.

```python
>>> turtle.reset()
>>> turtle.shape("circle")
>>> turtle.shapesize(5,2)
>>> turtle.tilt(45)
>>> turtle.tiltangle()
45.0
```

---

[Vissza](../../../../main.md)

---
