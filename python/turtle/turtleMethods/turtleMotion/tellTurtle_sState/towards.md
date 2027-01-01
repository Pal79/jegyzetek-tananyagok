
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

# turtle.**towards**(x, y=None)

## **Paraméterek:**
- x – egy szám vagy egy számpár/vektor vagy egy teknős példány
- y – egy szám, ha x egy szám, különben None

Állítsa vissza a vonal közötti szöget a teknős pozícióból az (x,y), a vektor vagy a másik teknős által meghatározott pozícióba. Ez a teknős indulási irányától függ, ami a módtól függ - „standard”/”world” vagy „logo”.

```python
>>> turtle.goto(10, 10)
>>> turtle.towards(0,0)
225.0
```

---

[Vissza](../../../../main.md)

---
