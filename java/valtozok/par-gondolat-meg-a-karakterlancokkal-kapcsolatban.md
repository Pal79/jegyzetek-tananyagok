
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

# Pár gondolat még a karakterláncokkal kapcsolatban

Amikor egy Java nyelven írt programban String-literált használunk, a Java ezeket a String osztály felhasználásával kezeli. Ezeket normál String objektumként is kezelhetjük (mivel valójában is String példányok), így (a String osztályhoz tartozó) metódusokat is rendelhetünk hozzájuk, vagy olyan helyen megadhatunk String-literált, ahol egy metódus String-et vár.

```java
"Hello World!" // String-literál
System.out.println("Hello World!"); // Paraméterként
int len = "Hello World!".length(); // Metódushívással
```

String objektum létrehozására a String-literál használata ajánlott a konstruktorhívással szemben, mivel a konstruktoros megoldás a változót duplán hozza létre.

```java
String s = "¡Hola Mundo!"; // Ajánlott - String-literállal
String s = new String("¡Hola Mundo!"); // Nem ajánlott - konstruktorral
```

## String-ek összefűzése

```java
String cat = "cat";
System.out.println("con" + cat + "enation"); // Operátorral
System.out.println( // StringBuffer append-del
	new StringBuffer().append("con").append(cat).append("enation").toString()
);
```

```java
System.out.println("You’re number " + 1); // A nem String konvertálodik
```

## String-ek darabolása

Az előzetesen bemutatott módszereken túl egy hasznos segédeszköz lehet az a StringTokenizer osztály, amely a szóelválasztó karakterek mentén feldarabolja a String-et.

```java
import java.util.StringTokenizer;

StringTokenizer st = new StringTokenizer("this is a test");

while(st.hasMoreTokens()) {
	System.out.println(st.nextToken());
}
```

A fenti kód a String-et szavanként írja ki.

A StringTokenizer objektum nyilvántartja, hogy a feldolgozás a String melyik pontján jár. A konstruktornak megadhatunk a szövegen kívül egy elválasztó-karaktereket tartalmazó String-et is, ekkor az alapértelmezett ("\t\n\r\f") elválasztók helyett ezt fogja az objektum figyelembe venni.

---

[Vissza](../main.md)

---
