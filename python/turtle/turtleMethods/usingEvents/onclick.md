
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

# turtle.**onclick**(fun, btn=1, add=None)
**Paraméterek**:
- fun – két argumentummal rendelkező függvény, amelyet a vásznon lévő kattintott pont koordinátáival hívunk meg
- btn – az egérgomb száma, alapértelmezés szerint 1 (bal gomb)
- add – True vagy False – ha True, új kötés kerül hozzáadásra, ellenkező esetben a korábbi kötés helyébe lép

Összeköti a függvényt (fun) az egérkattintásos eseményekkel ezen a teknősön. Ha a függvény nincs, a meglévő kötések eltávolításra kerülnek. Példa az anonim teknősre, azaz az eljárási módra:

```python
>>> def turn(x, y):
....   left(180)
....
>>> onclick(turn)  # Ha most rákattint a teknősre, az megfordítja.
>>> onclick(None)  # Az eseménykötés megszűnik
```

---

[Vissza](../../../main.md)

---
