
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

# turtle.pencolor(*args)
Vissza állítja vagy beállítja a tollszínt.

Négy beviteli formátum engedélyezett:

*pencolor*()
- Az aktuális tollszínt adja vissza színspecifikációs karakterláncként vagy sorként (lásd a példát). color/pencolor/fillcolor hívás bemeneteként használható.

*pencolor*(colorstring)
- Állítsa a tollszínt colorstring-re, amely egy Tk színspecifikációs karakterlánc, például "red", "yellow" vagy "#33cc8c".

*pencolor*((r, g, b))
- Állítsa a tollszínt az RGB színre, amelyet az r, g és b sora képvisel. Az r, g és b mindegyikének a 0..colormode tartományban kell lennie, ahol a colormode értéke 1,0 vagy 255 (lásd colormode()).

*pencolor*(r, g, b)
- Állítsa a tollszínt az r, g és b által képviselt RGB színre. r, g és b mindegyikének a 0..colormode tartományban kell lennie.

Ha a teknős alakja sokszög, a sokszög körvonala az újonnan beállított tollszínnel rajzolódik meg.

```python
>>> colormode()
1.0
>>> turtle.pencolor()
'red'
>>> turtle.pencolor("brown")
>>> turtle.pencolor()
'brown'
>>> tup = (0.2, 0.8, 0.55)
>>> turtle.pencolor(tup)
>>> turtle.pencolor()
(0.2, 0.8, 0.5490196078431373)
>>> colormode(255)
>>> turtle.pencolor()
(51.0, 204.0, 140.0)
>>> turtle.pencolor('#32c18f')
>>> turtle.pencolor()
(50.0, 193.0, 143.0)
```

---

[Vissza](../../../../main.md)

---
