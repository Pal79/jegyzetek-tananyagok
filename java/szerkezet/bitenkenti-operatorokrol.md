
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

# A bitenkénti operátorokról…

Ha a bitenkénti operátor mindkét operandusa logikai (boolean), akkor az operátor logikai
operátorként üzemel.

![java-006.png](../../pictures/java/java-006.png)

Ha nem boolean az egyik kifejezés, akkor bitenkénti műveletet hajt végre az értelmező.

![java-007.png](../../pictures/java/java-007.png)

Példák:

```java
int a = 24;//11000
int b = 25;//11001
int c = a & b; //24 = 11000
int c = a | b; //25 = 11001
int c = a ^ b; //1 = 00001
int c = ~a; // -25 = 00111 (itt még szükséges egy kis magyarázat)
```

---

[Vissza](../main.md)

---
