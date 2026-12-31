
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

# A Java programok fordítása

Bizonyítsuk be, hogy a Java nem platformfüggetlen!  
Az alábbi ábra bemutatja, hogy hogyan fordítjuk a Java programokat, és máris magyarázatot nyer, hogy miért hívjuk a Java-t platformnak.

![java fordítása](../../pictures/java/java-001.png)

Mint látható, a Java forrást egyszer kell lefordítani az JDK bin könyvtárában található javac program segítségével, és az minden operációs rendszeren (platform) működőképes lesz. A lefordított program lesz a class (bájtkód, bytecode, vagy tárgykód), amelyet a Java virtuális gép futtat (JVM). Mindegy melyik JVM, lehet Linuxos, FreeBSD-s, Windowsos, vagy macOS-es stb.

A Java Platform tehát nem platformfüggetlen, hanem egy olyan környezet, amelyben egy virtuális gép, egységes forrás és fordító használatát teszi lehetővé.

Belátható, hogy a Java nyelv platformfüggetlensége sem igaz, mivel egyetlen platformon képes futni a Java bájtkód (lefordított Java forráskód): a Java Platformon, amelyet számára a virtuális gép szolgáltat.
Természetesen a JVM minden támogatott rendszeren más, ez is bizonyítja, hogy a Java nem
platformfüggetlen szoftver.

A Java Platform egységes programozásra ad lehetőséget az általa támogatott platformokon.
Ez hatalmas előny például a C++-szal szemben, elég ezekre a rendszerekre egy programot írnunk, a JVM megoldja a kompatibilitást. Szóval a programunk használható az összes támogatott platformon. Ezt az előnyt szokták marketinges módon, tehát nem tudományos és egzakt meghatározásként (hanem az érzelmek világára hatást gyakorolva) platformfüggetlenségnek nevezni.

---

[Vissza](../main.md)

---
