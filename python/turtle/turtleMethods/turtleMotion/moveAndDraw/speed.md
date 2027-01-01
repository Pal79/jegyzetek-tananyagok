
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](../../../../main.md)

---

# turtle.**speed**(speed=None)

## **Paraméterek:** speed – egy 0...10 tartományba eső egész szám vagy egy speedstring (lásd alább)
Állítsa be a teknős sebességét egy egész számra a 0...10 tartományban. Ha nem ad meg argumentumot, adja vissza az aktuális sebességet.

Ha a bevitt szám 10-nél nagyobb vagy 0,5-nél kisebb, akkor a sebesség 0-ra van állítva. A Speedstringek a következőképpen vannak leképezve a sebességértékekre:
- "fastest": 0
- "fast": 10
- "normal": 6
- "slow": 3
- "slowest": 1

Az 1-től 10-ig terjedő sebesség a vonalrajzolás és a teknős fordulatainak egyre gyorsabb animációját kényszeríti ki.

Figyelem: a speed = 0 azt jelenti, hogy nem történik animáció. előre/hátra készteti a teknős ugrását, és hasonlóképpen balra/jobbra készteti a teknős azonnali fordulását.

```python
>>> turtle.speed()
3
>>> turtle.speed('normal')
>>> turtle.speed()
6
>>> turtle.speed(9)
>>> turtle.speed()
9
```

---

[Vissza](../../../../main.md)

---
