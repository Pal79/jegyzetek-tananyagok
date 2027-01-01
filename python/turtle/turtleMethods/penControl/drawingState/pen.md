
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

# turtle.**pen**(pen=None, **pendict)

## **Paraméterek:**
- pen – egy dictionary az alább felsorolt ​​kulcsok némelyikével vagy mindegyikével
- pendict – egy vagy több kulcsszó-argumentum kulcsszóként az alább felsorolt ​​kulcsokkal

Vissza adja vagy beállítja a toll attribútumait egy "pen-dictionary" a következő kulcs/érték párokkal:
- "shown": True/False
- "pendown": True/False
- "pencolor": color-string vagy color-tuple
- "fillcolor": color-string vagy color-tuple
- "pensize": pozitív szám
- "speed": szám in range 0..10
- "resizemode": "auto" vagy "user" or "noresize"
- "stretchfactor": (pozitív szám, pozitív szám)
- "outline": pozitív szám
- "tilt": szám

Ez a dictionary argumentumként használható a pen() későbbi meghívásához, hogy visszaállítsa a korábbi tollállapotot. Ezen túlmenően ezen attribútumok közül egy vagy több megadható kulcsszó-argumentumként. Ezzel több toll attribútumot is beállíthat egy utasításban.

```python
>>> turtle.pen(fillcolor="black", pencolor="red", pensize=10)
>>> sorted(turtle.pen().items())
[('fillcolor', 'black'), ('outline', 1), ('pencolor', 'red'),
 ('pendown', True), ('pensize', 10), ('resizemode', 'noresize'),
 ('shearfactor', 0.0), ('shown', True), ('speed', 9),
 ('stretchfactor', (1.0, 1.0)), ('tilt', 0.0)]
>>> penstate=turtle.pen()
>>> turtle.color("yellow", "")
>>> turtle.penup()
>>> sorted(turtle.pen().items())[:3]
[('fillcolor', ''), ('outline', 1), ('pencolor', 'yellow')]
>>> turtle.pen(penstate, fillcolor="green")
>>> sorted(turtle.pen().items())[:3]
[('fillcolor', 'green'), ('outline', 1), ('pencolor', 'red')]
```

---

[Vissza](../../../../main.md)

---
