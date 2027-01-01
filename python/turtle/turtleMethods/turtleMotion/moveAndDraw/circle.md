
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

# turtle.**circle**(sugár, terjedelem=None, lépések=None)

## **Paraméterek:**
- **sugár**(radius) – egy szám
- **terjedelem**(extent) – egy szám (vagy None)
- **lépések**(steps) – egy egész szám (vagy None)

Rajzolj egy kört adott sugarú körrel. A középpont a teknőstől balra lévő sugáregység; kiterjedés – egy szög – határozza meg, hogy a kör melyik részét húzzuk meg. Ha nincs megadva a terjedelem, rajzold meg a teljes kört. Ha a kiterjedés nem egy teljes kör, az ív egyik végpontja az aktuális tollpozíció. Rajzolja meg az ívet az óramutató járásával ellentétes irányba, ha a sugár pozitív, ellenkező esetben az óramutató járásával megegyező irányba. Végül a teknős iránya a kiterjedés mértékével változik.

Mivel a kört egy beírt szabályos sokszög közelíti, a lépések határozzák meg a használandó lépések számát. Ha nincs megadva, a rendszer automatikusan kiszámolja. Szabályos sokszögek rajzolására használható.

```python
>>> turtle.home()
>>> turtle.position()
(0.00,0.00)
>>> turtle.heading()
0.0
>>> turtle.circle(50)
>>> turtle.position()
(-0.00,0.00)
>>> turtle.heading()
0.0
>>> turtle.circle(120, 180)  # draw a semicircle
>>> turtle.position()
(0.00,240.00)
>>> turtle.heading()
180.0
```

---

[Vissza](../../../../main.md)

---
