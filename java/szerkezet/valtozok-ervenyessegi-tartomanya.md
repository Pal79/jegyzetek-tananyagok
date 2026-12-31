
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

# A változók érvényességi tartománya

Ahol a változót használhatjuk, addig terjed az érvényességi tartománya (ez határozza meg azt is, hogy a memóriában milyen az élettartama a változónak). A változó deklarációjának helye meghatározza az érvényességi tartományt is.

Négy ilyen tartomány van:

| név | deklarálás | láthatóság |
| **tagváltozó**<br/>(member variable) | osztályon belül, de a metódusokon, konstruktorokon és blokkokon kívül | az osztály/objektum egészében |
| **lokális változók**<br/>(local variable) | metódusokon, konstruktorokon és blokkokon belül | a deklaráció helyétől az őket közvetlenül körülvevő blokk végéig |
| **metódusok formális paraméterei**<br/>(method parameters) | paraméterként | az egész metóduson belül |
| **kivételkezelő paramterek**<br/>(exception handler parameters) | paraméterként | az egész kivételkezelő metóduson belül |

Példa:

```java
class PeldaOsztaly {
	int valtozo1 = 10; // member variable
	public static void main( String[] args ) { // method parameters
		int valtozo2 = 20;// local variable
		catch( IOException e ) {
			// exception handler p.
		}
	}
}
```

További hatókör-módosítást az alábbi kulcsszavak segítségével végzünk:
- public (mindenki számára látható)
- protected (csak az csomag és az osztályai)
- private (csak az osztály számára látható)

Módosító nélkül a csomag az alapértelmezett névtér.

---

[Vissza](../main.md)

---
