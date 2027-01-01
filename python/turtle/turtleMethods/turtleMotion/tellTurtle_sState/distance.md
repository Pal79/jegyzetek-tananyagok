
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

# turtle.**distance**(x, y=None)

## **Paraméterek**:
- x – egy szám vagy egy számpár/vektor vagy egy teknős példány
- y – egy szám, ha x egy szám, különben None

Vissza adja a teknőstől mért távolságot (x,y), az adott vektorhoz vagy a másik teknőshöz, teknős lépés egységekben.

```python
>>> turtle.home()
>>> turtle.distance(30,40)
50.0
>>> turtle.distance((30,40))
50.0
>>> joe = Turtle()
>>> joe.forward(77)
>>> turtle.distance(joe)
77.0
```

---

[Vissza](../../../../main.md)

---
