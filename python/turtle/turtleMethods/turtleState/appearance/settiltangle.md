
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

# turtle.**settiltangle**(angle)

## **Paraméterek**: angle – egy szám
Forgassa el a teknős alakot, hogy a szög által meghatározott irányba mutasson, függetlenül az aktuális dőlésszögétől. Ne változtassa meg a teknős fejét (mozgásirányát).

```python
>>> turtle.reset()
>>> turtle.shape("circle")
>>> turtle.shapesize(5,2)
>>> turtle.settiltangle(45)
>>> turtle.fd(50)
>>> turtle.settiltangle(-45)
>>> turtle.fd(50)
Deprecated since version 3.1.
```

---

[Vissza](../../../../main.md)

---
