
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

# Character osztály

Ebből az osztályból a primitív char típusnak megfelelő adat (tehát egyetlen karakter) tárolására hozhatunk létre példányosítással egy objektumot (és persze referenciaváltozót, ha szükséges).

Ha például egy metódus csak objektumot fogad el, akkor elvileg nem adhatunk át neki char típusú változót, ilyenkor ez az osztály felhasználható.

A Character osztály egyetlen konstruktorral rendelkezik.

```java
Character a = new Character( 'a' );
```

Érdekessége az osztálynak, hogy a létrejött objektum értéke nem változhat, tehát konstans (az osztály meghatározásában a final kulcsszó szerepel).

Ha egy helyen Character osztályú referenciaváltozót vár a program, de mi char típusú primitív változót használunk, akkor a fordító átkonvertálja a primitív típust referenciává. És fordítva.

Ez az autoboxing és az unboxing.

```java
Character b = 'b'; // Autoboxing
char b = new Character( 'b' ); // Unboxing
```

Amikor egy egyszerű típusú változó válik objektummá, az az autoboxing, amikor az összetett egyszerűvé, az az unboxing.

A Java minden primitív típusának van csomagoló párja.

![java-017.png](../../pictures/java/java-017.png)

A karakterláncokhoz nem tartozik primitív típus, így nincs is értelme esetükben a fenti két kifejezésnek (autoboxing, unboxing).

A fenti változókban (char és Character típusok) tárolt karaktert a Unicode szabvány alapján határozhatjuk meg, de nem árt tudni, hogy verziónként eltér a támogatott készlet.

![java-018.png](../../pictures/java/java-018.png)

## Függvények a Character osztályban

A Character osztálynak egyaránt vannak osztálymetódusai és tagmetódusai. Az osztálymetódusok legtöbb esetben a kapott paraméter vagy paraméterek alapján térnek vissza egy értékkel. A tagmetódusok az adott objektumpéldányhoz tartoznak és vagy annak módosított értékével térnek vissza, vagy valamilyen vizsgálatot végeznek és egy logikai változót adnak.

**Fontosabb függvények**
![java-019.png](../../pictures/java/java-019.png)

Számok a Unicode szabvány szerint
![java-020.png](../../pictures/java/java-020.png)

![java-021.png](../../pictures/java/java-021.png)

A nem törhető szóközök nem whitespace karakterek: \u00A0, \u2007, \u202F.

További whitespace karakterek: `\t` (`U+0009`, `HORIZONTAL TABULATION`), `\n` (`U+000A`, `LINE FEED`), `\u000B` (`U+000B`, `VERTICAL TABULATION`), `\f` (`U+000C`, `FORM FEED`), `\r` (`U+000D`, `CARRIAGE RETURN`), `\u001C` (`U+001C`, `FILE SEPARATOR`), `\u001D` (`U+001D`, `GROUP SEPARATOR`), `\u001E` (`U+001E`, `RECORD SEPARATOR`), `\u001F` (`U+001F`, `UNIT SEPARATOR`).

---

[Vissza](../main.md)

---
