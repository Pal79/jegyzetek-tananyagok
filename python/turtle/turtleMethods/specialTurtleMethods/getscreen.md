
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](../../../main.md)

---

# turtle.**getscreen**()
Adja vissza a [TurtleScreen](../publicClasses/turtlescreen.md) objektumot, amelyre a teknős rajzol. Ezután a TurtleScreen metódusok meghívhatók az objektumhoz.

```python
>>> ts = turtle.getscreen()
>>> ts
<turtle._Screen object at 0x...>
>>> ts.bgcolor("pink")
```

---

[Vissza](../../../main.md)

---
