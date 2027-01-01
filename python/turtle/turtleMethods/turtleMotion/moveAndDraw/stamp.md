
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

# turtle.**stamp**()
Bélyegezze a teknős alakjának másolatát a vászonra az aktuális teknős pozícióban. Adja vissza a bélyegzőhöz tartozó stamp_id értéket, amely a clearstamp(stamp_id) meghívásával törölhető.

```python
>>> turtle.color("blue")
>>> turtle.stamp()
11
>>> turtle.fd(50)
```

---

[Vissza](../../../../main.md)

---
