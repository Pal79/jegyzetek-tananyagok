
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

# turtle.**ondrag**(fun, btn=1, add=None)
**Paraméterek**:
- fun – két argumentummal rendelkező függvény, amelyet a vásznon lévő kattintott pont koordinátáiv
- btn – az egérgomb száma, alapértelmezés szerint 1 (bal gomb)
- add – True or False – ha True, új kötés kerül hozzáadásra, ellenkező esetben a korábbi kötés helyébe lép

Összeköti a függvényt az egérmozgatás eseményeivel ezen a teknősön. Ha a függvény nincs, a meglévő kötések eltávolításra kerülnek.

Megjegyzés: Minden egérmozgatás eseménysorozatot egy teknősön megelőz egy egérkattintás az adott teknősön.

```python
>>> turtle.ondrag(turtle.goto)
```

Ezt követően a teknős kattintása és húzása a képernyőn keresztül mozgatja, így kézi rajzok jönnek létre (ha a toll lefelé van (pendown)).

---

[Vissza](../../../main.md)

---
