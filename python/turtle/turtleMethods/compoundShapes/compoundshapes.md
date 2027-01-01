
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

# **Compound shapes** (Összetett formák)
Több különböző színű sokszögből álló összetett teknős alakzatok használatához kifejezetten az Shape segédosztályt kell használnia az alábbiak szerint:
1. Hozzon létre egy üres Shape objektumot "összetett" típusú.
1. Adjon hozzá annyi összetevőt ehhez az objektumhoz, amennyit kíván, az [addcomponent()](../publicClasses/shape.md) metódus használatával.

Példa:

```python
>>> s = Shape("compound")
>>> poly1 = ((0,0),(10,-5),(0,10),(-10,-5))
>>> s.addcomponent(poly1, "red", "blue")
>>> poly2 = ((0,0),(10,-5),(-10,-5))
>>> s.addcomponent(poly2, "blue", "red")
```

Most adja hozzá a Shape a képernyő alaklistájához, és használja:

```python
>>> register_shape("myshape", s)
>>> shape("myshape")
```

**Megjegyzés**: A Shape osztályt belsőleg a register_shape() metódus használja különböző módokon. Az alkalmazásprogramozónak csak a fent látható összetett alakzatok használatakor kell a Shape osztállyal foglalkoznia!

---

[Vissza](../../../main.md)

---
