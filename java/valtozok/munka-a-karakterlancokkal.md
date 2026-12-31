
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

# Munka a karakterláncokkal

Egy karakterlánc valamelyik karakterét megkaphatjuk, a charAt metódus használatával. Ez a metódus egy int típusú paramétert vár, amely a visszaadandó karakter pozícióját határozza meg. A karakterek számozása nulláról indul, így az utolsó karakter sorszáma length()-1. A visszatérés char típusú.

```java
String hello= "Hello World!";
char firstChar= hello.charAt(0); // H
char lastChar= hello.charAt(hello.length()-1); // !
char thirdChar= hello.charAt(2); // l
char middleChar = hello.charAt(hello.length()/2); // W
```

A karakter indexe tehát nem azt jelenti, hogy hányadik karakter, hanem azt, hogy melyik pozíción helyezkedik el.

Ha egy karakterláncot szeretnénk kapni, akkor a substring metódusra van szükségünk. Ennek kétféle paraméterezése lehetséges. Ha egy paramétert adunk meg, akkor a kívánt karakterlánc első indexét kell beírnunk, két paraméternél a második paraméter a már nem kívánt karakter indexe.

```java
String hello= "Hello World!";
String allString= hello.substring(0); // Hello World!
String lastChar= hello.substring(hello.length()-1); // !
String secondWord = hello.substring(6, 11); // World
```

A második szám nem lehet kisebb, mint az első. Az új karakterlánc hossza a két szám különbsége.

Lehetőségünk van keresni is egy karakterláncban. Erre szolgál a String osztály indexOf és lastIndexOf metódusa. Előbbi az elejétől a vége felé keres, utóbbi fordítva. Mindkét metódus használható egy vagy két paraméterrel is. A második paraméter megadása esetén a keresés a megadott indextől indul. A StringBuilder vagy StringBuffer referenciatípusú karakterláncokat String-gé kell konvertálni (toString metódus)!

Az első paraméter lehet egy karakter vagy egy karakterlánc is. A karaktert megadhatjuk bármelyik egész típus használatával (byte, char, short, int), de 65536-nál kisebb természetes számot kell használnunk. A karakterlánc esetében pedig az első karakter indexét kapjuk vissza.

```java
String hello= "Hello World!";
int eLetter= hello.indexOf(101); // 1
int aLetter= hello.indexOf(97); // -1
int lLetter= hello.indexOf('l'); // 2
int wordWorld= hello.indexOf("World"); // 6
int lLetter2= hello.indexOf('l', 4); // 9
int lLetter2= hello.lastIndexOf('l'); // 9
int lLetterLast = hello.lastIndexOf("Hello"); // 0
```

Ha a fenti függvényeknél nincs találat, akkor a válasz -1 lesz (indexOf, lastIndexOf), míg az ezek előtt ismertetett függvények (charAt, substring) a StringIndexOutOfBoundsException hibát dobják, ha a hosszuknál nagyobb számot adunk nekik paraméterül, vagy a substring második értéke kisebb, mint
az első.

A fenti metódusok visszatérési értékei:

![java-023.png](../../pictures/java/java-023.png)

---

[Vissza](../main.md)

---
