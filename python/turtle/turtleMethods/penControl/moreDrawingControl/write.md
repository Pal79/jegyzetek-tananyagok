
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

# turtle.**write**(arg, move=False, align='left', font=('Arial', 8, 'normal'))

## **Paraméterek:**
- arg – objektum a TurtleScreen-re írandó
- move – True/False
- align – egyik string "left", "center" vagy "right"
- font – egy tripla (fontname, fontsize, fonttype)

Írjon szöveget - az arg karakterlánc-ábrázolását - az aktuális teknős pozícióba az igazításnak megfelelően ("left", "center" vagy "right") és a megadott betűtípussal. Ha az áthelyezés igaz, a toll a szöveg jobb alsó sarkába kerül. Alapértelmezés szerint az áthelyezés False.

```python
>>> turtle.write("Home = ", True, align="center")
>>> turtle.write((0,0), True)
```

---

[Vissza](../../../../main.md)

---
