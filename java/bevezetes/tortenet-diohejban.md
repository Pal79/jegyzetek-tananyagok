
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

# Történet dióhéjban

Az 1990-es évek elején a Sun Microsystems egy olyan nyelv létrehozásán fáradozott, amely nem függ az architektúrától, de gyors, kis erőforrásigénye van és mindent tud. :-D

Az alapötlet az volt, hogy ha egy elképzelt (hipotetikus) gépre készül a fordítás, amely gépet minden eszközön egy virtuális gép képvisel, akkor minden olyan platformon futtatható a lefordított program, amelyen a virtuális gép létezik. Ez a virtuális gép lett a JVM. A Java nyelvi alapja a C++ nyelv volt. Ebből egyszerűsítették le. A cél egy tisztán objektumorientált, jó hibatűrő és gyors hibakereséssel rendelkező nyelv megalkotása volt.

Az elterjedést nagyban segítette, hogy 1993-tól a World Wide Web szabadon használható
platformként jelent meg az informatikai piacon, és a web-alkalmazások létrehozására is felkészítették a nyelvet. A böngészőkben is működhettek JVM-ek (HotJava Browser, Netscape stb.), amelyek komoly funkcionalitással egészítették ki az akkor még puritán oldalakat (zene, videó, interakció…).

---

[Vissza](../main.md)

---
