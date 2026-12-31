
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

# Az objektumok változói és metódusai

Az objektumok változóira, metódusaira az alábbi formában hivatkozunk:

```java
objektumReferencia.valtozoNeve // változó
objektumReferencia.metodusNeve() // metódus paraméterek nélkül
objektumReferencia.metodusNeve(parameterek) // metódus paraméterekkel
```

A pont a Java nyelvben a minősített hivatkozások operátora.

Ilyen elérésen keresztül a látható változók értékét lekérhetjük, vagy akár megváltoztathatjuk (bár erre inkább metódusokat szokás használni). A metódusok a változókhoz hasonló elven érhetők el.

A változó érvényességi körén belül egyszerű hivatkozást is használhatunk, ilyen az, amikor az osztálydefiníción belül dolgozunk számokkal.

A referencia nem csak változó lehet, hanem egy olyan kifejezés is, amely egy objektum-hivatkozással tér vissza. Ilyenkor az objektum maga (névtelen objektum) nem használható a továbbiakban, csak a belőle kinyert adat.

```java
int areaOfClassroom = new Rectangle(5, 4).area();
float perimeterOfWell = new Circle(2).perimeter();
```

Miután az eredményeket felhasználtuk, az így létrejött objektumokat már nem tudjuk elérni.

## A tagváltozók, tagmetódusok hozzáférhetősége

Konvenció szerint az objektumok tagváltozóit közvetlenül nem módosítjuk sem más osztály, sem más objektum segítségével, hanem maga az osztály biztosít metódusokat, amelyeken keresztül a kívánt eredmény elérhető. A metódusok validálják az adatokat, így például nem lehet negatív értéke a példában szereplő téglalapok oldalainak (az int típus miatt sem).

Nagy előnye a metódusokon keresztüli kommunikációnak, hogy a változók neve változhat a fejlesztés során, de ez nem befolyásolja a működést, mivel minden műveletet metódusokon keresztül intézünk.

Ha egy változót mégis hozzáférhetővé szeretnénk tenni közvetlenül, akkor a public kulcsszóval látjuk el. Ekkor módosítani és olvasni egyaránt lehetséges az értékét.

```java
public int width = 0;
```

Ha kifejezetten tiltani szeretnénk a hozzáférést, akkor a private kulcsszót használjuk!

```java
private int innerWidth = 0;
```

Ez metódusok esetében azonos elv szerint működik.

---

[Vissza](../main.md)

---
