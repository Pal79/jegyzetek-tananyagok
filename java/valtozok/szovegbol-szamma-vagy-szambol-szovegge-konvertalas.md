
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

# Szövegből számmá vagy számból szöveggé konvertálás

Szövegből számmá konvertálni a Number.valueOf és az Integer.parseInt, Float.parseFloat,
Double.parseDouble metódusokkal tudunk. Az elsőt bármelyik számcsomagoló-osztállyal
használhatjuk.

Az Object osztály tartalmazza a toString metódust, így minden osztály és objektum örökli azt, mindazonáltal a csomagoló osztályok ezt a metódust felülírják és okosan oldják meg a számok szöveggé konvertálását.

## Számból formázott szöveg

A sima szöveggé alakítás nem mindig elégíti ki az igényeket, ezért további lehetőségeket ajánl számunkra a Java. Néhány ilyen:

- A java.text csomagból
   - NumberFormat
   - DecimalFormat (a NumberFormat leszármazottja)
- A java.io.PrintStream osztályból
   - printf

Ezekkel az osztályokkal a helyi környezeti beállításoknak megfelelő formázásokat is előállíthatunk. Lehetséges pénznemben, százalékértékben vagy más formában megformázni a számot.

Lásd: példaprogramok!

## Pár szóban a DecimalFormat-ról

A DecimalFormat osztály lehetőséget ad a szám formázására egy minta segítségével. Itt hasonlóságot fedezhetünk fel a Microsoft Excel formázó-karakterláncaival.

Néhány szabály:
- A # egy lehetséges számjegyet jelöl.
- A 0 egy kötelező számjegyet jelöl.
- Ahol nincs számjegy a mintában, ott nem is jelenik meg, de kerekít.
- A vessző az ezres csoportosítást, a pont a tizedespontot jelöli általában.
- A szám előtt elhelyezhetünk valutaszimbólumot (például $ vagy ¥).
- Használhatunk Unicode karaktert szekvenciával is (például \u00A5 = ¥).

A már formázott szimbólumokat a DecimalFormatSymbols osztály használatával lehet
megváltoztatni.

---

[Vissza](../main.md)

---
