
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

# turtle.**resizemode**(rmode=None)

## **Paraméterek**: rmode – az egyik opció: "auto", "user", "noresize"
Állítsa a resizemode-t a következő értékek egyikére: "auto", "user", "noresize". Ha az rmode nincs megadva, térjen vissza az aktuális resizemode-ra. A különböző átméretezési módoknak a következő hatásai vannak:
- "auto": a teknős megjelenését a pensize értékéhez igazítja.
- "user": adaptálja a teknős megjelenését a stretchfactor és az outlinewidth (outline) értékeinek megfelelően, amelyeket a [shapesize()](./shapesize.md) állít be.
- "noresize": nem kerül sor a teknős megjelenésének adaptációjára.

resizemode("user") argumentumokkal együtt használva a [shapesize()](./shapesize.md) hívja meg.

```python
>>> turtle.resizemode()
'noresize'
>>> turtle.resizemode("auto")
>>> turtle.resizemode()
'auto'
```

---

[Vissza](../../../../main.md)

---
