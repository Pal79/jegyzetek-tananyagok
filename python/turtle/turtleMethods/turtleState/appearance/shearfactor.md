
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

# turtle.**shearfactor**(shear=None)

## **Paraméterek**: shear – szám (opcionális)
Beállítja vagy visszaadja az aktuális nyírási tényezőt. Nyírja a teknős alakot az adott nyírási nyírási tényező szerint, amely a nyírási szög érintője. Ne változtassa meg a teknős fejét (mozgásirányát). Ha a nyírás nincs megadva: adja vissza az aktuális nyírási tényezőt, pl.: a nyírási szög érintője, amellyel a teknős fejével párhuzamos vonalakat nyírják.

```python
>>> turtle.shape("circle")
>>> turtle.shapesize(5,2)
>>> turtle.shearfactor(0.5)
>>> turtle.shearfactor()
0.5
```

---

[Vissza](../../../../main.md)

---
