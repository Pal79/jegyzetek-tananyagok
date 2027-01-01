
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

# turtle.filling()
Visszaadja a fillstate értéket (True, ha kitölt, egyébként False).

```python
>>> turtle.begin_fill()
>>> if turtle.filling():
       turtle.pensize(5)
>>> else:
       turtle.pensize(3)
```

---

[Vissza](../../../../main.md)

---
