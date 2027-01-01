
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

# turtle.**undo**()
Az utolsó teknős akció(k) visszavonása (ismételten). Az elérhető visszavonási műveletek számát az undobuffer mérete határozza meg.

```python
>>> for i in range(4):
....... turtle.fd(50); turtle.lt(80)
...
>>> for i in range(8):
....... turtle.undo()
```

---

[Vissza](../../../../main.md)

---
