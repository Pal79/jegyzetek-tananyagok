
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

# turtle.end_fill()
Kitölti a begin_fill() utolsó hívása után rajzolt alakzatot.

Az operációs rendszer grafikájától, az átfedés típusától és az átfedések számától függ, hogy az önmetsző sokszögek vagy több alakzatok átfedő régiói ki vannak-e töltve. Például a fenti Teknős csillag vagy teljesen sárga lehet, vagy lehet néhány fehér régiója.

```python
>>> turtle.color("black", "red")
>>> turtle.begin_fill()
>>> turtle.circle(80)
>>> turtle.end_fill()
```

---

[Vissza](../../../../main.md)

---
