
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

# További fontos tudnivalók

A JVM futtatja a lefordított objektumokat. Mindig a publikus (public) main metódusnál kezdődik a végrehajtás. Más metódus nem lehet publikus, csak a main. Egy fájlban csak egy osztálynak (class) lehet main metódusa. Javasolt egy fájlon belül egy osztályt használni, minden osztályból készül bájtkód.

Egy program több osztályból is állhat, de csak egynek lehet belépési pontja (main), ezt az osztályt tudjuk futtatni. A belépés metódusa kötött formájú:

```java
public static void main( String[] args ) {}
```

A bájtkódú program futtatásakor nem írjuk ki a .class kiterjesztést:

```bash
java HelloVilag
```

---

[Vissza](../main.md)

---
