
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

# turtle.**tilt**(angle)

## **Paraméterek**: angle – egy szám
Forgassa el a teknős alakját szögben a jelenlegi dőlésszögéhez képest, de ne változtassa meg a teknős irányát (mozgásirányát).

```python
>>> turtle.reset()
>>> turtle.shape("circle")
>>> turtle.shapesize(5,2)
>>> turtle.tilt(30)
>>> turtle.fd(50)
>>> turtle.tilt(30)
>>> turtle.fd(50)
```

---

[Vissza](../../../../main.md)

---
