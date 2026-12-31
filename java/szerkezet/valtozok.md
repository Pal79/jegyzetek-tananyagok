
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

# Változók

A változók olyan elnevezett adatelemek, amelyek a Java nyelvben típussal és értékkel rendelkeznek.
A változó neve egyértelmű és felhasználási helyén egyedi, a változó típusát kötelező megadni.

A változók elnevezési szabályai:
- Az első karakter csak betű lehet (angol ábécé).
- A névben használhatjuk a Unicode karaktereket, akár kínai karaktereket is.
- A név tetszőleges hosszúságú.
- Nem lehet foglalt szó, például kulcsszó (3. melléklet), logikai literál (true, false) vagy null.

Szokás szerint az objektumok neve nagy- a változók neve kisbetűvel kezdődik, de ettől eltérhetünk.
Szokás az elnevezésekben az angol ábécé betűinek használata a számokkal kiegészítve. Gyakori a CamelCase használata. Viszont az _ karakter használata nem jellemző. Ez azonban nem kötelező gyakorlat, csupán konvenció.

A típusok:
- primitív (primitive)
   - szám (numeric)
      - előjeles egész vagy pozitív valós szám (integral)
         - egész szám (integer)
            - byte
            - short
            - int
            - long
         - valós szám (floating-point)
            - float
            - double
      - karakter (character)
         - char
   - boolean
- referencia (reference)
   - tömb (array)
   - osztály (class)
   - interfész (interface)

A String nem primitív adattípus, hanem a java.lang.String osztály valósítja meg a karakterláncokat.

*Típusok méret szerint*:
| Név | Méret (bit) | minimum | maximum | Megjegyzés |
| :-- | :---------- | :------ | :------ | :--------: |
| void | - | - | - |  |
| boolean | 1 | false | true |  |
| byte | 8 | -128 | 127 |  |
| char | 16 | 0 | 2^16-1 | Unicode karakterek |
| short | 16 | -2^15 | 2^15-1 | -32 768 - 23 767 |
| int | 32 | -2^31 | 2^31-1 | -2 147 483 648 – 2 147 483 647 |
| float | 32 | 2^-149 | (2-2^-23) * 2^127 | 1,4 E-45 – 3,402 823 5 E+38 |
| long | 64 | -2^63 | 2^63-1 | -9 223 372 036 854 775 808 – 9 223 372 036 854 775 807 |
| double | 64 | 2^-1074 | (2-2^-52) * 2^1023 | 4,9 E-324 – 1,797 693 134 862 315 7 E+308 |

Deklaráció: a változó típusát és nevét tartalmazó utasítás. Pl.:

```java
int szám;
```

A deklarációval egy műveletben értéket is adhatunk a változónak (változónál inicializáció, konstansnál definíció):

```java
int szám = 25;
final float szám2 = 3.14159f;
```

Inicializálatlan lokális változót nem használhatunk a Java nyelv szabályai szerint. A tagváltozók kapnak kezdeti értéket (alább részletezve), de ilyenkor is inkább inicializáljuk őket.

A metódusok és konstruktorok formális paramétereinek, valamint a kivételkezelő paramétereknek nem lehet kezdőértéket adni, az értéküket a függvény hívásakor kapják meg.

Ez tehát nem működik:

```java
void move( int x = 1, int y = 1 ) {
	/* Ez egy hibás kód a Java nyelvben. */
}
```

Változók inicializálásához azonos típusú literált kell megadni a változóval.

Az adatvesztéssel járó implicit konverzió nem megengedett, tehát a következő két sor hibás kód:

```java
int i
= 3.2; // Egész típusú változónak nem adható törtszám
float i = 3.2; // A 3.2 double típusú
```

Helyesen a fenti két sor:

```java
int i = 3;
float i = 3.2f;
```

---

[Vissza](../main.md)

---
