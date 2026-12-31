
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

# A csomagok használata
A Java nyelvben a csomagokat a package kulcsszóval hívjuk a programba. Ez a kulcsszó általában a fájl első kulcsszava.

```java
package java.awt.event;
```

A csomag osztályait az import segítségével nevezzük meg:

```java
import java.awt.event.*;
```

A fenti kód minden csomagot megnevez, az alábbi pedig az egyes csomagot nevezi meg.

```java
import java.awt.event.ActionEvent;
```

Innentől példányosítható az osztály:

```java
ActionEvent myEvent = new ActionEvent();
```

Az osztályok használhatóak importálás nélkül is, ha teljes hivatkozást alkalmazunk:

```java
java.awt.event.ActionEvent myEvent = new java.awt.event.ActionEvent();
```

---

[Vissza](../main.md)

---
