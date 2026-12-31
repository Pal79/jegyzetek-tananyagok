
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

# Objektumok létrehozása

Nézzük meg a CreateObjectDemo nevű példaprogramot!

A példában három objektumot hozunk létre két osztály példányosításával. Az objektumok
tulajdonképpen az osztályok által meghatározott módon működő speciális (összetett és nem primitív) változók.

Nézzük, általában miből áll agy objektum létrehozása (inicializálása):

![java-013.png](../../pictures/java/java-013.png)

Az objektumok is hasonlóan deklarálhatók, mint a primitív változók, azonban érdemes erre kicsit kitérni részletesebben. Az objektumok változói referencia vagy hivatkozás típusúak.

## Objektumot azonosító változó deklarálása, az objektumtípus megadásával

```java
MyClass myObject;
```

Ha konstruktorhívás nélkül deklaráljuk a változót, akkor az értéke null lesz. Ezt az alapértelmezett értéket egészen a new operátor használatáig megtartja, addig tulajdonképpen valódi objektumról nem is beszélhetünk.

Ábrázolása:

![java-014.png](../../pictures/java/java-014.png)

## Objektumpéldányosítás

Egy osztály példányosítására az objektumlétrehozó-operátort (new) használjuk. Ez az osztály egy példányát hozza létre és egyben az új objektumnak lefoglalja a szükséges memóriaterületet.

A new után látható osztálymegnevezés mondja meg, hogy mely osztályból kell példányosítani és egyben meghatározza a konstruktorhívást is – az így létrehozott változót tehát a konstruktor inicializálja.

A változóhoz nem rendelt objektumok névtelen hivatkozásként jönnek létre, mert nincs a new operátor által visszaadott hivatkozás egy változóhoz rendelve – így elérni sem tudjuk az ilyen objektumokat. Ezek az objektumok gyakorta igen hasznosak is lehetnek.

## Elnevezett objektum létrehozása példányosítással

```java
MyClass myObject = new MyClass(); // típus és osztály megegyezik
MyParent myObject = new MyClass(); // a típus szülőosztálya
                                   // az objektum osztályának
MyInterface myObject = new MyClass(); // a típus egy interfész, amelyet
                                      // az objektum osztálya implementál
```

## Konstruktorok

Példánk Point osztálya egy (az osztállyal) azonos nevű konstruktort tartalmaz, amelynek nincs visszatérési értéke és két egész számot vár paraméterként.

```java
public class Point {
	public int x = 0;
	public int y = 0;
	public Point(int x, int y) {
		this.x = x;
		this.y = y;
	}
}
```

Ebből az osztályból a példaprogramunk az alábbiak szerint példányosít:

```java
Point originOne = new Point(23, 94);
```

egy Point objektum ábrázolása:

![java-015.png](../../pictures/java/java-015.png)

A példabeli Rectangle osztály négy azonos nevű konstruktort is meghatároz.

```java
public class Rectangle {
	public int width = 0;
	public int height = 0;
	public Point origin;
	public Rectangle() {
		origin = new Point(0, 0);
	}
	public Rectangle(Point p) {
		origin = p;
	}
	public Rectangle(int w, int h) {
		this(new Point(0, 0), w, h);
	}
	public Rectangle(Point p, int w, int h) {
		origin = p;
		width = w;
		height = h;
	}
	public void move(int x, int y) {
		origin.x = x;
		origin.y = y;
	}
	public int area() {
		return width * height;
	}
}
```

Ha egy osztálynak több konstruktora is van, azoknak azonos a nevük, csupán a paraméterek típusában vagy számában különböznek egymástól. A konstruktor megfelelően paraméterezett hívása egyben a kiválasztása is. Ha nem adunk az osztályhoz konstruktort, akkor a Java ad egyet, amely semmilyen feladatot más nem végez, csupán példányosít. Minden osztálynak van konstruktora.

Példánkban a téglalap osztály konstruktora négyféleképpen lett meghatározva, így a hívása négyféle lehet: rendre nulla, egy, kettő vagy három paraméterrel:
- semmi paraméter,
- a téglalap koordinátái (Point objektumként)
- a téglalap méretei (egész számként)
- az előző kettő kombinációja (egy Point objektum és két szám)

A fenti kódban arra is látunk egy példát, hogy egy konstruktor egy másik segítségével dolgozik…

Nézzünk példákat a Rectangle osztály példányosítására:

```java
Rectangle rectThree = new Rectangle();// paraméterek nélkül
Rectangle rectTwo = new Rectangle(50, 100);// két paraméterrel
Rectangle rectOne = new Rectangle(originOne, 100, 200); // három p.
```

Az utolsónál (mely a példaprogramból való sor) látszik, hogy egy objektumra hivatkozhat több dolog is. Ábrázolni csak ezt a komolyabb felépítésű formát fogjuk.

![java-016.png](../../pictures/java/java-016.png)

---

[Vissza](../main.md)

---
