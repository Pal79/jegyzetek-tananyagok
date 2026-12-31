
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

# Operátorok

A Java nyelv operátorait több szempont szerint is kategorizálhatjuk.

## Operandusok száma szerint

- egy operandusú (unáris)
- két operandusú (bináris)
- három operandusú (ternáris, egy ilyen van a ?: – feltételes operátor)

A Java nem használ operandus nélküli operátorokat (nulláris).

## Az operátor helye szerint

- az operátor megelőzi az operandust (prefix, csak unáris)
- az operandus megelőzi az operátort (postfix, csak unáris)
- az operátor az operandusok között található (infix)

## Az operátor komponenseinek száma szerint

- egykomponensű (unáris és bináris)
- kétkomponensű (ternáris)

## Felhasználás szerint

- Aritmetikai operátorok
- Relációs operátorok
- Logikai operátorok
- Bitléptető és bitenkénti logikai operátorok
- Értékadó operátorok
- Egyéb operátorok

A Java nyelvben az operandusok balról jobbra értékelődnek ki. Példánkban nincs elsőbbségi műveleti sorrend (precedencia), mert most csak egy szintű műveleteket végzünk. A kasztoláshoz pedig fontos, hogy használjuk a zárójeleket, mert nem lesz egyértelmű a kifejezésünk nélküle. Ha kiértékelődnek. (Lásd még: rövidzár kiértékelés!)

Az aritmetikai operátorok egy műveletet végeznek az operandusokon és azok eredményével térnek vissza, a relációs operátorok egy értékvizsgálatot hajtanak végre és igaz/hamis állítással térnek vissza, a logikai operátorok a művelet vagy vizsgálat után szintén igaz/hamis állítással térnek vissza.

A relációs operátorok segítségével kiválóan lehet logikai feladatokat megoldani, ebben tökéletes kiegészítőik a logikai operátorok.

A bitenkénti operátorok működése kettős, ha logikai értéket vizsgálnak (boolean), akkor a logikai operátoroknak megfelelő szerepet vesznek fel, ha számokkal dolgoznak, akkor bitenkénti (megfelelő) művelettel vonják össze az értékeket.

A bitléptető operátorok bitműveletként az első operátor bitjeit tolják el a megfelelő irányba a második operátorban meghatározott lépéssel. A bitléptetés lehet aritmetikai vagy logikai jellegű.

Az értékadó operátorok az első operandusnak új értékül adják a második operandust, vagy a második operandust felhasználva egy művelet segítségével megváltoztatják az első operandus értékét.

Ha biteken végzünk műveleteket, akkor a változót először bináris formátumra váltjuk, majd végrehajtjuk a műveletet és végül a szükséges formátumba visszaváltjuk az értéket.

A bitműveletek megértéséhez szükséges a kettes számrendszer minimális ismerete.

Operátorok a java nyelvben

![java-004.png](../../pictures/java/java-004.png)

---

[Vissza](../main.md)

---
