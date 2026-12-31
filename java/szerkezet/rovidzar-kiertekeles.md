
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

# Rövidzár kiértékelés

Vannak olyan esetek, amelyekben az operátor második operandusa már nem értékelődik ki, ilyen lehet, ha egy logikai „és” első fele false, mert akkor már egyértelmű a kimenetel. Stb.

Mikor nem értékelődik ki a második operandus? Példák:

![java-005.png](../../pictures/java/java-005.png)

Ha a jobb oldal nem értékelődik ki, az nem várt mellékhatásokkal járhat. Például a ++ operátor nem értékelődik ki, vagy egy objektum metódusa nem hívódik meg stb. Erre figyelnünk kell ilyen jellegű operátorok használata során.

```java
if( false && a++ < Obj.fv( c ) ) {
	// „a” értéke nem növekedett, az Obj objektum fv metódusa nem futott
}
```

---

[Vissza](../main.md)

---
