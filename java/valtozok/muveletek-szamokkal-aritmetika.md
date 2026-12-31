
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

# Műveletek számokkal, aritmetika

Az aritmetikai operátorokat korábban már tárgyaltuk, ezek segítségével megvalósítható az összes matematikai alapművelet.

A komolyabb, magasabb rendű számításokhoz rendelkezésünkre áll a java.lang.Math osztály,
melynek osztályváltozói és osztálymetódusai közvetlenül az osztály nevével meghívhatóak.

Fontosabb metódusok
![java-027.png](../../pictures/java/java-027.png)

* A trigonometriai függvények radiánnal számolnak
** paraméter
*** 0.0 és 1.0 közé esik, 0.0 lehet, 1.0 már nem

Fontosabb konstansok
![java-028.png](../../pictures/java/java-028.png)

Egy a Javában végzett műveletek a nyelv által matematikailag nem definiálható eredményei értékül a NaN konstanst veszik fel.

```java
Float.NaN
Double.NaN
```

1 és 10 közötti véletlen szám létrehozása:

```java
int number = (int)(Math.random() * 10 + 1);
```

Egyedi véletlen számgenerálásra tökéletes megoldás, de számsorozatokra nem alkalmas, mert megjósolható az eredménye, arra a java.util.Random osztályt használjuk.

---

[Vissza](../main.md)

---
