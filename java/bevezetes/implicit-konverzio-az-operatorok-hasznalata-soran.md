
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

# Implicit konverzió az operátorok használata során

Az aritmetikai operátorok által végzett műveletek eredményének típusa függ az operandusok típusától, az alábbiakban látható ennek kifejtése. (Számokon végzett műveletek.)

- Ha két operandus közül bármelyik lebegőpontos, akkor az eredmény is lebegőpontos.
- Ha (legalább) az egyik double, akkor az eredmény is az.
- Ha egyik sem double és van float, akkor az eredmény float.
- Ha nincs lebegőpontos operátor, de (legalább) az egyik long, akkor az eredmény is az.
- Ha sem lebegőpontos, sem long operandus nincs, az eredmény int.

A kiértékelődés előtt mindkét operandus a céltípusra konvertálódik és a művelet csak ezt követően megy végbe.

A fentiek következménye, hogy: ha a + operátort unáris operátorként (az operandus előtt)
használjuk, akkor a byte, short vagy char típusú operandusok int típust vesznek fel.

A ++ operátor növeli, a -- pedig csökkenti eggyel az operandus értékét.
A prefix forma esetén először történik az érték beállítása, majd a kifejezésbe való behelyettesítés,míg postfix esetén első az eredeti érték kifejezésbeli használata, ezt követi az érték beállítása.

```java
int alma1 = 10;
int birs1 = 10;
int almak1 = ++alma1 + birs1; // 21
int alma2 = 10;
int birs2 = 10;
int almak2 = alma2++ + birs2; // 20
```

---

[Vissza](../main.md)

---
