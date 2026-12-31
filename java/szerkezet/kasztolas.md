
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

# Kasztolás (casting)

A Java nyelv hasonlóan a C-hez és sok más nyelvhez, lehetővé teszi a típuskonverziót úgynevezett kasztolás segítségével (más néven adatkonverzió / data conversion). A boolean típusú változók nem kasztolhatók, és boolean típusúvá sem tudunk más típusú változót a módszer segítségével alakítani.

A kasztolásnak implicit és explicit módját különböztetjük meg, előbbinél nem szükséges operátor használata, utóbbihoz pedig igen.

Mit konvertálhatunk mivé:

![java-002.png](../../pictures/java/java-002.png)

Ha egészet konvertálunk lebegőpontos számmá, akkor a pontosság romolhat.

Implicit példák:

```java
int a = 10;
float f = a; // f = 10.0f – bővítés (widening)
long l = a; // l = 10L – bővítés (widening)
```

Explicit megvalósítás példák:

```java
float f = 10.5f;
int a= (int) f; // a = 10 – csökkentés (narrowing, typecasting)
int b= 130;
byte c= (byte) b; // c = -126 (overflow)
byte b1 = 10;
byte b2 = 10;
byte c2 = (byte) ( a + b ); // c2 = 20 (adding lower type)
```

Hibás példák:

```java
float f = 10.5f;
int a = f; // Compile time error – f float
byte b1 = 10;
byte b2 = 10;
byte c = b1 + b2; // Compile time error – a+b=20 >int lesz
```

A kasztolást nem primitív adattípusokon is értelmezhetjük:

![java-003.png](../../pictures/java/java-003.png)

---

[Vissza](../main.md)

---
