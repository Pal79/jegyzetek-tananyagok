
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](../../../main.md)

---

# turtle.**setundobuffer**(size)
**Paraméterek**: size – egy egész szám vagy None

Az undobuffer beállítása vagy letiltása. Ha a méret egész szám, akkor egy adott méretű üres undobuffer kerül telepítésre. A méret megadja az [undo()](../moveAndDraw/undo.md) metódussal/függvénnyel visszavonható teknős műveletek maximális számát. Ha a mérete None, akkor az undobuffer le van tiltva.

```python
>>> turtle.setundobuffer(42)
```

---

[Vissza](../../../main.md)

---
