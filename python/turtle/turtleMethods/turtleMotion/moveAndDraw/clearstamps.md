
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

# turtle.**clearstamps**(n=None)

## **Paraméterek:** n – egész szám (vagy None)

Törölje az összes vagy az első/utolsó n teknősbélyeget. Ha n értéke Nincs, törölje az összes bélyeget, ha n > 0, törölje az első n bélyeget, ellenkező esetben, ha n < 0, törölje az utolsó n bélyeget.

```python
>>> for i in range(8):
....... turtle.stamp(); turtle.fd(30)
13
14
15
16
17
18
19
20
>>> turtle.clearstamps(2)
>>> turtle.clearstamps(-2)
>>> turtle.clearstamps()
```

---

[Vissza](../../../../main.md)

---
