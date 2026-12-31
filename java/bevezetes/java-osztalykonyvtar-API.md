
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

# A Java osztálykönyvtár (API)
A bájtkódok nem képesek futni a futtatási környezeten (JRE) kívül, mert az biztosítja a programok számára a platformhoz való illesztést a Java osztálykönyvtárak (API) segítségével.

A JRE és benne az API nélkül a Java Platform nem működik tehát, mert a programok által használható virtuális hardver- és szoftverkörnyezet osztályhierarchiáját a JRE biztosítja az API-n keresztül.

A nyelven belül használható összetartozó osztályok logikus csomagokba és alcsomagokba vannak rendezve (package). Két csomag adja a keretet a hierarchiához: java és javax. A csomagok az osztályokat több szintű névterekbe (namespace) helyezik.

Néhány jellemző csomag:
- java.lang
- java.io
- java.util
- java.awt
- java.awt.event
- javax.sound
- javax.swing

A csomagokon belül találjuk az osztályokat. Néhány példa:
- java.lang.String
- java.lang.Math
- java.lang.System
- java.awt.event.ActionEvent

Az osztályok metódushívásait pedig az alábbi példa szemlélteti:

```java
java.lang.System.out.println( "Hello world!" );
```

Bizonyos osztályok elérése egyszerűsíthető:

```java
System.out.println( "Hello world!" );
```

Általánosságban jellemző, hogy a nevek kisbetűsek, kivéve a nagybetűvel kezdődő osztályneveket. Fontos szempont volt a tervezésnél, hogy a nyelv átlátható és egyszerű legyen.

Természetesen törekedtek a hibalehetőségek minimalizálására is.

A Java SDK a Java Platform szerves része, de alternatív eszközökkel is előállítható a Java bájtkód. Előfordulhat, hogy teljesen más nyelvű forrásokat is lefordíthatunk bájtkódra, például ada nyelvű kódot.

---

[Vissza](../main.md)

---
