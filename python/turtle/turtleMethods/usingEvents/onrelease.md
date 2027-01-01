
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

# turtle.**onrelease**(fun, btn=1, add=None)
**Paraméterek**:
- fun – két argumentummal rendelkező függvény, amelyet a vásznon lévő kattintott pont koordinátáival hívunk meg
- btn – az egérgomb száma, alapértelmezés szerint 1 (bal gomb)
- add – True vagy False – ha True, új kötés kerül hozzáadásra, ellenkező esetben a korábbi kötés helyébe lép

Összeköti a függvényt az egérgombos felengedés eseményével ezen a teknősön. Ha a függvény nincs, a meglévő kötések eltávolításra kerülnek.

```python
>>> class MyTurtle(Turtle):
....   def glow(self,x,y):
....      self.fillcolor("red")
....   def unglow(self,x,y):
....      self.fillcolor("")
....
>>> turtle = MyTurtle()
>>> turtle.onclick(turtle.glow)      # a teknősre kattintva fillcolor piros lesz,
>>> turtle.onrelease(turtle.unglow)  # elengedve átlátszóvá válik.
```

---

[Vissza](../../../main.md)

---
