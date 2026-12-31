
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

# Precedencia

A kasztoláshoz vagy a + operátor használatához már láttuk, hogy mindenképpen zárójeleznünk kell az egyértelműség érdekében, de mi a helyzet, ha szimpla műveleti sorrendet kell meghatározni?
Természetesen ez a típusú műveleti precedencia nem hiányozhat a nyelvből.

Műveleti precedencia szintjei (ezekben fentről lefelé halad az értelmező)

![java-008.png](../../pictures/java/java-008.png)

Mint látható, a konkatenálást nem külön szinten kezeli a Java az összeadástól és jelölésben sem tesz különbséget. Ennek az a magyarázata, hogy a nyelv szerint ez is csak egy összeadás.

Pl. PHP és Perl esetén a kasztolás is egyértelmű helyet kap a műveleti sorrendben. A konkatenálás mondjuk ott is egy szintre kerül az összeadással, de ott más jele van a két műveletnek. (Ott a konkatenálás jele egy pont, a pont tehát ezekben a nyelvekben nem a hozzárendelés jele, arra a -karakterek szolgálnak.)

```php
// PHP példa
$x = 4;
echo "x - 1 = " . $x - 1; // -1
echo ( "x - 1 = " . $x ) - 1; // -1
echo "x - 1 = " . ( $x - 1 ); // x - 1 = 3
```

```perl
# Perl példa
$x = 4;
print "x - 1 = " . $x - 1; # -1
print ( "x - 1 = " . $x ) - 1; # x – 1 = 4
print "x - 1 = " . ( $x - 1 ); # x - 1 = 3
print ( "x - 1 = " . $x – 1 ); # -1
print ( ( "x - 1 = " . $x ) – 1 ); # -1
print ( "x - 1 = " . ( $x - 1 ) ); # x - 1 = 3
```

```js
// ECMA Script (Javascript) példa
var x = 4;
document.writeln( "x - 1 = " + x - 1 ); // NaN
document.writeln( ( "x - 1 = " + x ) - 1 ); // NaN
document.writeln( "x - 1 = " + ( x - 1 ) ); // x - 1 = 3
```

```c
// C példa
int x = 4;
puts( "x - 1 = " + x - 1 ); // 1 = // warning-gal fordul le
puts( ( "x - 1 = " + x ) - 1 ); // 1 = // warning-gal fordul le
puts( "x - 1 = " + ( x - 1 ) ); // 1 = // warning-gal fordul le
```

```python
# Python példa
x = 4
print( "x - 1 = " + str( x - 1 ) ) # Itt muszáj konvertálni
```

A fenti példákban láttuk, hogy más nyelvben is fontos, hogy helyesen átgondoljuk a műveleti sorrendet és ezt jelezzük is a fordító felé, bizonyos nyelvek nem engedik meg az implicit konverziót az operátoros műveleteknél, ezeknél vagy figyelmeztetést kapunk, vagy le sem futnak/fordulnak.

Nézzük, Java esetén mi a helyzet!

Az alábbi példa egyetlen sora értékelődik ki jól, amelyik helyesen van zárójelezve:

```java
// Java példa – két sora nem fordul le! (Avagy miért muszáj a zárójel?)
int x = 4;
System.out.println( "x - 1 = " + x - 1 ); // hiba
System.out.println( ( "x - 1 = " + x ) - 1 ); // hiba
System.out.println( "x - 1 = " + ( x - 1 ) ); // x - 1 = 3
```

Az imént nem sikerült a Java fordítónak az implicit konverzió, de vajon direktben sikerül-e?

```java
// Lefordul, de nem tudja konvertálni a szöveget, mert nem szám jellegű!
System.out.println( Integer.parseInt( "x - 1 = " + x ) - 1 ); // hiba
System.out.println( Integer.valueOf( "x - 1 = " + x ) - 1 ); // hiba
```

Más programban okos megoldás lehet az alábbi, de itt csak azért érdekes, mert így saját
hibaüzenettel nyomhatjuk el a barátságtalan rendszerüzenetet…

```java
// Működő, de nem életszerű megoldás

import java.text.*;

public class pelda {
	public static void main( String[] args ) {
		int x = 4;
		DecimalFormat decimalFormat = new DecimalFormat( "#" );
		try {
			int number = decimalFormat.parse( "x - 1 = " + x ).intValue();
			System.out.println( number - 1 );
		} catch( ParseException e ) {
			System.out.println( "A konvertálás során hiba lépett fel." );
		}
	}
}
```

Az azonos szintű bináris operátorok műveletei (az értékadást leszámítva) balról jobbra értékelődnek ki. Az értékadásnál az értéket (jobb oldal) állítja előbb össze a nyelv, majd az összeállítást (számítást) követően rendeli a baloldalhoz. Az értékadás mindig az utolsó a műveleti sorrendben.

A program jobb áttekinthetősége érdekében a zárójelezés ezekben az esetekben is nagyon javasolt.

---

[Vissza](../main.md)

---
