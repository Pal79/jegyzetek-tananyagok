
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

# A karakterláncokat megvalósító osztályok

Három osztályt használunk karakterláncok tárolására:
- String
- StringBuilder
- StringBuffer

A StringBuilder osztályt a Java 5.0-ban vezették be, a másik kettő már kezdetektől létezett.

Miért van ennyi osztály?

Mindegyik másban jó:

![java-022.png](../../pictures/java/java-022.png)

Ha a változó típusú osztályok példányosításánál megadjuk a hosszt, akkor a programunk gyorsabb lesz. A példaprogramok közt megtalálható StringsDemo.java is így példányosít:

```java
int len = palindrome.length();
StringBuilder dest = new StringBuilder(len);
```

## A String osztály példányosítása

A String osztály konstans karakterláncok tárolására szolgál. Konstruktorai:

```java
// tömbök deklarálása
byte[] byteArray = new byte[] {87, 79, 87, 46, 46, 46};
char[] charArray = new char[] {0x6b, 0xe9, 0x6b, 0x20, 0xe9, 0x67};
int[] intArray = new int[] {0x6b, 0xe9, 0x6b, 0x20, 0xe9, 0x67};

// paraméter nélkül
String a = new String(); // Üres karakterlánc

// byte típusú tömbből
String b = new String(byteArray); // simán
String c = new String(byteArray, StandardCharsets.UTF_8);// készletből
String d = new String(byteArray, 0, byteArray.lenght); // kezdet és hossz
String e = new String(byteArray, 0, byteArray.lenght, StandardCharsets.UTF_8); // készletből, kezdet és hossz

// char vagy int típusú tömbből
String f = new String(charArray); // simán
String g = new String(charArray, 0, charArray.lenght); // kezdet és hossz
String h = new String(intArray, 0, intArray.lenght); // csak így!

// létező karakterláncból
String i = new String(stringObj);
// stringObj lehet String, String Builder, StringBuffer
```

Létrehozható String típusú literál segítségével (akár a new kulcsszó nélkül) is:

```java
String j = new String("Hello");
String k = "Hello";
```

## A StringBuilder és a StringBuffer osztály példányosítása

Mindkét osztály változó karakterláncok tárolására szolgál. Konstruktoraik azonosak:

```java
// Üres karakterlánc
StringBuilder a = new StringBuilder(); // 16 karakter kapacitású
StringBuffer b = new StringBuffer(); // 16 karakter kapacitású

// Üres karakterlánc, a kapacitás meghatározásával
StringBuilder c = new StringBuilder(46); // 46 karakter kapacitású
StringBuffer d = new StringBuffer(46); // 46 karakter kapacitású
StringBuilder e = new StringBuilder(4); // 4 karakter kapacitású
StringBuffer f = new StringBuffer(4); // 4 karakter kapacitású
	// Ha a szám kisebb nullánál: NegativeArraySizeException

// CharSequence vagy String osztályú változó alapján
StringBuilder g = new StringBuilder("Hello"); // +16 karakter kapacitású
StringBuffer h = new StringBuffer("Hello"); // +16 karakter kapacitású
	// A "Hello" egy CharSequence inferfészt valósít meg,
	// ezt szoktuk String típusú literálnak is hívni.
	// A String osztály a CharSequence inferf. megvalósítása.
String hello = new String("Hello");
StringBuilder i = new StringBuilder(hello); // +16 karakter kapacitású
StringBuffer j = new StringBuffer(hello); // +16 karakter kapacitású
```

Ezeket csak a new operátor segítségével példányosíthatjuk. A kapacitás meghatározásával
optimalizálható a memória felhasználása, így a program sebessége, hatékonysága is lényegesen jobbá válhat.

Ha az objektumot a kapacitáson túl is növeljük, akkor a kapacitás megduplázódik, így a memóriából felhasznált méret is duplájára nő.

## A karakterláncok hossza, kapacitása

A karakterláncoknak egyszerre van kapacitása és hossza is. A kapacitás a lefoglalt memóriaterület méretét határozza meg, míg a hossz a tényleges karakterek számát. Mindkét tulajdonságot kiolvashatjuk az objektumból egy-egy olvasómetódussal (más néven hozzáférő metódussal).

Mindhárom karakterláncot megvalósító osztály rendelkezik length tagmetódussal és a String kivételével a másik kettő a capacity tagmetódussal is. Ezek az aktuális példány tulajdonságait adják vissza (int típusú értékkel). A String osztály esetén a capacity metódus nem is lenne értelmezhető (vagy felhasználható), mivel egy String osztályú objektum tartalma soha nem változhat meg.

---

[Vissza](../main.md)

---
