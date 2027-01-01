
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

# turtle.color(*args)
A tollszín és a kitöltő szín visszaküldése vagy beállítása.

Számos beviteli formátum engedélyezett. 0 és 3 közötti argumentumot használnak a következők szerint:

*color*()
- Visszaadja az aktuális tollszínt és az aktuális kitöltőszínt színmeghatározási karakterláncok vagy sorok párjaként, ahogyan a pencolor() és fillcolor() adja vissza.

color(colorstring), color((r,g,b)), color(r,g,b)
- Bemenetek, mint a pencolor(), állítsa be mindkettőt, a fillcolort és a pencolort is a megadott értékre.

color(colorstring1, colorstring2), color((r1,g1,b1), (r2,g2,b2))
- Egyenértékű a pencolor(colorstring1) és a fillcolor(colorstring2)-vel, és hasonlóképpen, ha a másik bemeneti formátumot használjuk.

Ha a teknős alakja egy sokszög, akkor a sokszög körvonala és belseje az újonnan beállított színekkel rajzolódik ki.

```python
>>> turtle.color("red", "green")
>>> turtle.color()
('red', 'green')
>>> color("#285078", "#a0c8f0")
>>> color()
((40.0, 80.0, 120.0), (160.0, 200.0, 240.0))
```

---

[Vissza](../../../../main.md)

---
