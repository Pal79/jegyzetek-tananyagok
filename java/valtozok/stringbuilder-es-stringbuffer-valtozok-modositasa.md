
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

# StringBuilder és StringBuffer változók módosítása

Mindkét osztálynál használhatjuk egy meglévő (és megfelelő) objektumhoz való hozzáfűzéshez az append metódust. Használhatunk egyszerű típusokat vagy objektumokat is a függvény paramétereként. Bármit is fűzünk egy StringBuilder vagy StringBuffer objektumhoz, az először String objektummá konvertálódik majd a karakterlánc végéhez fűződik.

```java
StringBuilder append(boolean)
StringBuilder append(char)
StringBuilder append(char[])
StringBuilder append(char[], int, int)
StringBuilder append(double)
StringBuilder append(float)
StringBuilder append(int)
StringBuilder append(long)
StringBuilder append(Object)
StringBuilder append(String)
```

Törléshez a delete metódust használhatjuk.

```java
StringBuilder delete(int, int)
StringBuilder deleteCharAt(int)
```

Nem csak a szöveg végére illeszthetünk valamit, hanem bármely indextől kezdődően be is szúrhatunk egy vagy több karakternyi új szöveget az insert segítségével.

```java
StringBuilder insert(int, boolean)
StringBuilder insert(int, char)
StringBuilder insert(int, char[])
StringBuilder insert(int, char[], int, int)
StringBuilder insert(int, double)
StringBuilder insert(int, float)
StringBuilder insert(int, int)
StringBuilder insert(int, long)
StringBuilder insert(int, Object)
StringBuilder insert(int, String)
```

Egyéb:

```java
StringBuilder replace(int, int, String) // Egy szakaszt cserél a String-re
void setCharAt(int, char) // Cseréli a megadott karaktert
StringBuilder reverse() // Fordítja a karakterek sorrendjét
```

---

[Vissza](../main.md)

---
