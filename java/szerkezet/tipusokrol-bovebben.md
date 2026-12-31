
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

# A típusokról bővebben

## byte, short, int, long

Alapértelmezett értéke: 0. A long esetén: 0L.

Megadható számmal és egy ASCII karakterrel is (ilyenkor a karakter ASCII számértéke lesz a byte típusú szám értéke).

```java
byte a = 23;// értéke 23 lesz
byte b = 'D';// értéke 68 lesz – ASCII (figyelem, szimpla '-jel!)
byte b = '\n'; // értéke 10 lesz – ASCII escape
byte c = 023; // értéke 19 lesz - 8-as számrendszer használata
byte d = 0x23; // értéke 35 lesz - 16-os számrendszer használata
```

A fenti példákban a byte kulcsszó helyett a short, int vagy long is használható.

Az escape karakterek közül az alábbiak használhatóak:

| escape szekvencia | érték | karakter neve |
| :---------------- | :---- | :------------ |
| \0 | 0 | null karakter |
| \b | 8 | backspace |
| \f | 12 | formfeed |
| \n | 10 | új sor |
| \r | 13 | kocsi vissza |
| \t | 9 | vízszintes tabulátor |
| \\ | 92 | backslash \ |
| \' | 39 | láb, perc |
| \" | 34 | col (inch), másodperc |
| \000 |  | a három számjegyen beírt oktális számok tízes számrendszerbe konvertálódnak |
| \u0000 |  | a beírt számok 16-os számrendszerűek |

A más nyelvben használható escape szekvenciák közül nem használható a „\a”, a „\v” és a „\?” sem!

A „\x00” formájú karakterek sem használhatók! A táblázat két utolsó sorában látható kódokban a nullák helyére számokat írhatunk. Ha a konvertált szám nagyobb a beírható maximális értéknél, akkor hibaüzenetet kapunk.

A long típus literálánál célszerű a nagy L betűt használni, mert a kicsi könnyen keveredhet az 1-es számjeggyel.

## float, double

A float alapértelmezett értéke: 0.0f, a double-é pedig: 0.0d.

A fenti megadások ezeknél a típusoknál is működnek, de kiíráskor egész szám esetén is
megjelenítenek egy tizedes jegyet a szám végén (pl.: 128.0). Ha törtet akarunk bevinni, akkor a tizedeseket ponttal kell elválasztani.

```java
float e1 = 23.45f;
double e2 = 23.45;
double e3 = 23.45d;
```

A két típus az IEEE lebegőpontos számformátum (IEEE 754) 32 és 64 bites (egyszeres és dupla pontosságú) megvalósítása. (Nem pontosak, helyettük használható a BigDecimal osztály.) (IEEE = Institute of Electrical and Electronics Engineers)

## char

Alapértelmezett értéke: '\u0000'.

Egy ASCII vagy 16-bites Unicode karaktert tartalmazó változó. Értékét számként is megadhatjuk.

```java
char f = 'A'; // Normális karakterként beírva
char g = '\u0041'; // Unicode 16-os számrendszerben
char h = '\101';// Oktálisan (három jegyen kötelező)
char i = 65;// Számként (decimális)
char j = 0101;// Oktális számként
char k = 0x41;// Hexadecimális számként
```

Nem adható meg float vagy double típusú számmal. Ha az ASCII-n túli karaktert használunk, akkor erre figyelni kell a fordító paraméterezésénél is.

A Java sztenderd karakterkészletei:
- ISO-8859-1
- US-ASCII
- UTF-16
- UTF-16BE
- UTF-16LE
- UTF-8

Kiterjesztésként a Java több karakterkódolást is támogat. Lásd 1. és 2. melléklet.

Figyelem! A String objektumok nem konvertálódnak char típusra, tehát az alábbi helytelen!

```java
char l = "A"; // Nem fordítható le!
```

## boolean

Alapértelmezett értéke: false.

Értéke csak true vagy false lehet. Nem lehet számmal, vagy karakterrel értéket adni ilyen változónak.

---

[Vissza](../main.md)

---
