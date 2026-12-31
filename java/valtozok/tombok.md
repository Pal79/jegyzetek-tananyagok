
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

# Tömbök

A Java tömbjei (tömbváltozói) – eltérően a C és más hasonló nyelvek gyakorlatától – nem valódi adattípusok, hanem objektumok. Ebből következik, hogy viselkedésükben is objektumok.

A tömbök elemekből (tagokból) épülnek fel, amelyeket indexszel azonosíthatunk. Az index itt is nulláról indul. Az elemek száma a tömb létrehozásakor véglegessé válik, tehát elemet törölni vagy hozzáadni nincs lehetőségünk (állandó méretű adatszerkezet). A tömbelemek száma a tömb hossza.

Egy tömb csak azonos típusú elemeket tartalmazhat.
A fenti szabályok bizonyos helyzetekben hátrányosak lehetnek, ilyenkor a tömbök helyett
gyűjteményeket használunk (pl. ArrayList).

## Tömbök létrehozása

Tömbök deklarálásakor más változók (vagy konstansok) létrehozásához hasonlóan járunk el, de használjuk a tömbmanipuláló operátort.

```java
byte[] anArrayOfBytes; // byte típusú adatok tömje
int[] anArrayOfInts; // int típusú adatok tömje
float[] anArrayOfFloats; // float típusú adatok tömje
boolean[] anArrayOfBooleans; // boolean típusú adatok tömje
Object[] anArrayOfObjects; // objektum (referencia) típusú adatok tömje
String[] anArrayOfStrings; // String típusú adatok tömje
…
```

Használható az alábbi forma is (a szögletes zárójelek helye más), de nem javasolt:

```java
byte anArrayOfBytes[]; // byte típusú adatok tömje
```

A deklarálással a változó nem jön még létre és memóriát sem foglal neki a Java.

Egy tömb a konkrét elemeinek meghatározása nélkül (explicit módon) is létrehozható. Ennek a módja a new operátor használata. Ilyenkor a new használata nem spórolható meg. A tömb típusa és mérete szükséges ilyenkor. (Lásd a példaprogramot is!)

```java
new típus[tömbméret];
```

Az inicializálás (kezdőértékek beállítása) tömbök esetén is járható út (implicit mód a létrehozásra).

Tömböket az értékek felsorolásával és blokkba foglalásával inicializálhatunk, ilyenkor a beírt tagok száma adja meg a tömb hosszát.

```java
boolean[] answers = {true, false, true, true, false};
```

## A tömbelemek elérése

A tömbelemek értékét kiolvashatjuk és meg is változtathatjuk (ha nem konstans). A tömbelem címzésére a tömbváltozót használhatjuk.

```java
answers[3] // (tömbnév és tömbindex) true
```

A Java 5.0 óta tömbök esetén használhatjuk a for ciklusnak a már megismert for-each szintaxisát is.

Ebben az esetben viszont az indexről le kell mondanunk.

```java
String[] anArray = {"String One", "String Two", "String Three"};
for(String s : anArray) {
	System.out.println(s.toLowerCase());
}
```

Ha referencia típusú tömböt hozunk létre, amelyben az elemek számát megadjuk, hivatkozni csak akkor tudunk egy elemre, ha maga az objektum is létrejött már, addig csupán a helye van deklarálva.

Létező referencia típusú tömbelem helyén tehát a referenciát is létre kell hoznunk, vagy a tömbváltozóra való hivatkozáskor a NullPointerException kivételt kapjuk.

## A tömb mérete

A tömb (mivel objektum) tudja, hogy mekkora, és milyen index használható az indexelés során, így például érvénytelen index esetén (a C nyelvvel szemben) a hiba futás közben egyértelműen kiderül (ArrayIndexOutOfBoundsExeption). A tömb mérete egy változóban található.

```java
answers.length;
```

A length után nem kell zárójel, mert nem metódus.

## Tömbök tömbje, avagy többdimenziós tömb

A Java többdimenziós tömbjénél egy elsődleges tömb elemei azonos típusú tömbök. Egy
többdimenziós tömböt nevezhetünk mátrixnak is. (Példák!)
A másodlagos tömbök hossza nem feltétlenül azonos. A többdimenziós tömbök létrehozásánál az elsődleges tömb elemeinek számát mindenképpen meg kell adni.

```java
int[][] aMatrix = new int[4][];
```

---

[Vissza](../main.md)

---
