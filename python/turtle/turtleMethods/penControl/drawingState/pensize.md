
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

# turtle.**pensize**(width=None)
# turtle.**width**(width=None)

## **Paraméterek:** width – pozitív egész szám
Beállítja a vonalvastagság szélességét. Ha a resizemode beállítása "auto", és a teknős alakja sokszög, akkor ez a sokszög azonos vonalvastagsággal kerül megrajzolásra. Ha nem ad meg argumentumot, akkor az aktuális pensize kerül visszaadásra.

```python
>>> turtle.pensize()
1
>>> turtle.pensize(10)   # innen 10 szélességű vonalak húzódnak
```

---

[Vissza](../../../../main.md)

---
