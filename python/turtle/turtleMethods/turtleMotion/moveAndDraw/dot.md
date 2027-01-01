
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

# turtle.**dot**(méret=None, *szín)

## **Paraméterek:**
- **méret**(size) – egész szám >= 1 (ha adott)
- **szín**(color) – egy színsor vagy egy numerikus színsor (tuple)

Rajzolj egy kör alakú pontot átmérővel, szín használatával. Ha a méret nincs megadva, akkor a maximális pensize+4 és 2*pensize használható.

```python
>>> turtle.home()
>>> turtle.dot()
>>> turtle.fd(50); turtle.dot(20, "blue"); turtle.fd(50)
>>> turtle.position()
(100.00,-0.00)
>>> turtle.heading()
0.0
```

---

[Vissza](../../../../main.md)

---
