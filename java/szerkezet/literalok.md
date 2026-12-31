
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

# A literálok

A forráskódban direktben megadott értékek az úgynevezett literálok (literal).

A literálok lehetnek például egész vagy lebegőpontos számok:

```java
int a = 26;// 26 – decimális formában
int b = 0x1a;// 26 – hexadecimális formában
int c = 032;// 26 – oktális formában
int d = 0b11010;// 26 – bináris formában
double d1 = 123.4;// Nem kell a d betűt a szám végére írni
double d2 = 1.234e2; // Az előzővel azonos, csak tudományos forma
float f1 = 123.4f; // Float esetében az f szükséges
```

A d, e és f betűk lehetnek verzálok is (D, E és F). A d betű használata nem tilos, de nem is szokás.
A szám literálok tartalmazhatnak _ karaktert is a könnyebb áttekintés érdekében.

```java
long bigNumber= 1_234_567_890_123_456L;
long creditCardNumber= 1234_5678_9012_3456L;
long socialSecurityNumber = 999_99_9999L;
int fiftyFour= 5_4;
float pi= 3.14_15F;
long hexBytes= 0xFF_EC_DE_5E;
long hexWords= 0xCAFE_BABE;
long maxLong= 0x7fff_ffff_ffff_ffffL;
byte nybbles= 0b0010_0101;
long bytes= 0b11010010_01101001_10010100_10010010;
```

Szabályok:
- Csak számjegyek közt lehet aláhúzás karakter (_).
- Ahol egy lehet, ott több is lehet.
- Nem lehet ezeken a helyeken: a szám elején vagy végén, a tizedespont mellett, a típust jelző betű mellett (D, F, L), vagy bármilyen szöveges pozíciónál (pl. e vagy x).

Néhány hiba:

```java
/* Az alábbi példák hibásak! Ne másoljuk őket Java forrásba! */
float pi1= 3_.1415F;// tizedespont
float pi2= 3._1415F;// tizedespont
long socialSecNum = 999_99_9999_L; // L típusjelző
int x2= 52_;// szám vége
int x4= 0_x52;// szöveges karakter
int x5= 0x_52;// szám eleje
```

A literálok lehetnek igaz/hamis állítások vagy null:

```java
boolean a = true; // igaz
boolean b = false; // hamis
Object b = null; // primitív típusú változóhoz nem rendelhető
```

A null gyakran egy elérhetetlen objektumot jelöl.
A literálok lehetnek karakterek vagy karakterláncok:

```java
char iAcute1= '\u00ED';
char iAcute2= 'í';
String yesSirES1 = "S\u00ED Se\u00F1or";
String yesSirES2 = "Sí Señor";
```

A karakterek (char) szimpla ('), a karakterláncok (String) dupla (") idézőjel közt szerepelnek. Használható az UTF-16 összes karaktere, de helyettesíthető is minden karakter a hozzárendelt escape szekvenciával (felsorolás a byte típus leírásánál).

Az osztályliterál (class literal) egy speciális fajtája a literáloknak (bővebben most nem fejtjük ki).

```java
Class c = java.lang.String.class;
```

---

[Vissza](../main.md)

---
