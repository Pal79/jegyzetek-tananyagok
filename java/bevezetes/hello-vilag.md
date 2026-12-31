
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

# Helló Világ!
Létrehozunk egy Java forrásfájlt az alábbi tartalommal.

```java
public class HelloWorld {
	public static void main( String[] args ) {
		System.out.println( "Hello World!" );
	}
}
```

Fontos megkötések:
- A fájlnév az osztály neve legyen! (Később látni fogjuk, hogy az osztály, a konstruktor és a fájl neve is azonos.)
- Kis- és nagybetű számít!
- Javaslom az UTF-8 használatát.

Fordítsuk le!

```bash
javac HelloWorld.java
```

Futtassuk!

```bash
java HelloWorld
```

---

[Vissza](../main.md)

---
