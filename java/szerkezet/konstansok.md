
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](../main.md)

---

# A konstansok

A Java nyelvben a konstansokat a final kulcsszóval hozzuk létre. A konstans is deklarálható inicializálás nélkül, de használni csak értékadás után lehet.

```java
final int afa = 27; // Konstans definiálása a kezdőérték megadásával
final int bfa;// Konstans definiálása a kezdőérték megadása nélkül
bfa = 18;// Értékadás később
```

---

[Vissza](../main.md)

---
