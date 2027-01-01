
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

# turtle.**forward**(távolság)

# turtle.**fd**(távolság)

## **Paraméterek:** távolság – egy szám (egész vagy lebegőpontos)
Mozgasd előre a teknőst a megadott távolsággal, abba az irányba, amerre a teknős feje néz.

```python
>>> turtle.position()
(0.00,0.00)
>>> turtle.forward(25)
>>> turtle.position()
(25.00,0.00)
>>> turtle.forward(-75)
>>> turtle.position()
(-50.00,0.00)
```

---

[Vissza](../../../../main.md)

---
