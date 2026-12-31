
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

# Csomagoló osztályok

Az alábbi csomagoló osztályokat tartalmazza a nyelv, melyek a Java egyszerű típusaival
párhuzamosan biztosítanak objektumos megoldásokat az adatok tárolására:

- Number
   - java.lang alatti osztályok
      - Byte Short
      - Integer
      - Long
      - Float
      - Double
   - java.math alatti osztályok
      - BigInteger
      - BigDecimal
- Boolean
- Void
- Character

Milyen előnyei vannak az egyszerű (primitív) változókkal szemben az objektumoknak?
- Használhatunk csak objektumokat fogadó eljárásokat, tároló osztályokat (pl. ArrayList)
- Vegyes típusokat tárolhatunk közös tárolóban (pl. ArrayList)
- Az objektumok örökölnek az osztályoktól metódusokat (például konvertáló metódusokat) és
változókat (például MIN_VALUE vagy MAX_VALUE), amelyek hasznunkra lehetnek.
- A BigInteger és BigDecimal kiterjeszti a hagyományos adattípusokat, és tetszőleges
pontosság alkalmazását engedi meg.

A Number osztály példánymetódusai

![java-026.png](../../pictures/java/java-026.png)

* Nullánál kisebb, nulla, vagy nullánál nagyobb értékkel tér vissza attól függően, hogy az objektum értéke kisebb, egyenlő vagy nagyobb a paraméterben szereplő objektumnál.

** Különböző típusú szám objektumok – a matematikai értéküktől függetlenül – sosem egyenlők.

A számcsomagoló-osztályok néhány fontosabb konstansa
- Integer.MIN_VALUE → A típus minimum értéke. Mindnek van ilyen.
- Integer.MAX_VALUE → A típus maximum értéke. Mindnek van ilyen.
- Float.NaN és Double.NaN → Nem szám. Ez az alapértelmezett, ha egy kifejezés értéke
matematikailag nem értelmezhető.
- Float.NEGATIVE_INFINITY és Double.NEGATIVE_INFINITY → Negatív végtelen érték
- Float.POSITIVE_INFINITY és Double.POSITIVE_INFINITY → Pozitív végtelen érték

---

[Vissza](../main.md)

---
