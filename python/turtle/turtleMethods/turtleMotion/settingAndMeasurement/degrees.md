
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

# turtle.degrees(fullcircle=360.0)

## **Paraméterek:** fullcircle – egy szám
Állítsa be a szög mértékegységeit, azaz a „fok” számát a teljes körhöz. Az alapértelmezett érték 360 fok.

```python
>>> turtle.home()
>>> turtle.left(90)
>>> turtle.heading()
90.0

A szögmérés mértékegységének módosítása grad-ra (más néven gon,
fokozat vagy gradián, és egyenlő a derékszög 1/100-ával.)

Change angle measurement unit to grad (also known as gon,
grade, or gradian and equals 1/100-th of the right angle.)
>>> turtle.degrees(400.0)
>>> turtle.heading()
100.0
>>> turtle.degrees(360)
>>> turtle.heading()
90.0
```

---

[Vissza](../../../../main.md)

---
