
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

# turtle.fillcolor(*args)
Vissza állítja vagy beállítja a kitöltési színt.

Négy beviteli formátum engedélyezett:

*fillcolor*()
- Az aktuális kitöltési színt adja vissza színspecifikációs karakterláncként, esetleg sor formátumban (lásd a példát). Más color/pencolor/fillcolor hívás bemeneteként használható.

*fillcolor*(colorstring)
- Állítsa be a fillcolort colorstring-re, amely egy Tk színspecifikációs karakterlánc, például "red", "yellow" vagy "#33cc8c".

*fillcolor*((r, g, b))
- Állítsa be a kitöltési színt az RGB színre, amelyet az r, g és b sora képvisel. Az r, g és b mindegyikének a 0..colormode tartományban kell lennie, ahol a colormode értéke 1,0 vagy 255 (lásd colormode()).

*fillcolor*(r, g, b)
- Állítsa be a kitöltési színt az r, g és b által képviselt RGB színre. r, g és b mindegyikének a 0..colormode tartományban kell lennie.

Ha a teknős alakja sokszög, a sokszög belsejét az újonnan beállított kitöltőszínnel rajzolja meg.

```python
>>> turtle.fillcolor("violet")
>>> turtle.fillcolor()
'violet'
>>> turtle.pencolor()
(50.0, 193.0, 143.0)
>>> turtle.fillcolor((50, 193, 143))  # Integers, not floats
>>> turtle.fillcolor()
(50.0, 193.0, 143.0)
>>> turtle.fillcolor('#ffffff')
>>> turtle.fillcolor()
(255.0, 255.0, 255.0)
```

---

[Vissza](../../../../main.md)

---
