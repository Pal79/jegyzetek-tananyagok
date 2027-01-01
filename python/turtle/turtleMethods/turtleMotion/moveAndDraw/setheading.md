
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

# turtle.setheading(to_angle)

# turtle.seth(to_angle)

## **Paraméterek:** to_angle – egy szám (egész vagy lebegőpontos)
Állítsa be a teknős tájolását to_angle értékre. Íme néhány gyakori irány fokban:

| standard mode | logo mode |
| :------------ | :-------- |
| 0 - east | 0 - north |
| 90 - north | 90 - east |
| 180 - west | 180 - south
| 270 - south | 270 - west |

```python
>>> turtle.setheading(90)
>>> turtle.heading()
90.0
```

---

[Vissza](../../../../main.md)

---
