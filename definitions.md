
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](./index.md)

---

# Definíciók

## Interface-ek
Az interface nem osztály, hanem egy típus, mely nem tartalmaz semmilyen kódot, csak tulajdonságok és metódusok szignatúráját, definícióját. Az osztálynak, mely implementálja az adott interface-t, kötelezően tartalmaznia kell a tulajdonságokat és meg kell valósítani az interface-ben levő metódusokat. Ezért, ha egy osztály implemetál egy interface-t, biztosak lehetünk benne, hogy tartalmazza azokat a metódusokat és tulajdonságokat, melyet az interface-ben előírtunk.

Egy osztály több interface-t is implementálhat, ezáltal közel hasonlóan viselkedhet, mintha több szülője lenne.

Az absztrakt osztály és az interface viselkedésének összehasonlítása, amiből eldönthetjük, hogy éppen melyik használatára van szükségünk:

| Interface | Absztrakt osztály |
| :-------- | :---------------- |
| nem tartalmazhat elérési szint módosító operátort (public, private), minden tulajdonsága és metódusa alapértelmezetten publikus (jelölés nélkül) | publikus és nem publikus tagokat is tartalmazhat |
| nem tartalmazhat adattagot | adattagok és konstansok is definiálhatók |
| nem példányosítható | nem példányosítható |
| nem lehet implementált metódusa | lehet implementált metódusa is |
| nem lehet konstuktora | lehet konstruktora |
| az osztályok megvalósíthatnak több interface-t, ugyanazt az interface-t megvalósíthatja több osztály. | egy osztály csak egy absztrakt osztályból származhat, ugyanaz az absztrakt osztály több osztálynak is az őse lehet |
| az interface-t megvalósító osztálynak az összes metódust meg kell valósítania. | az absztrakt osztályból származó osztály lehet szintén absztrakt, akkor nem kell minden ősosztálybeli metódust implementálnia. Ha a leszármaztatott osztály nem absztrakt, akkor kötelező az összes absztrakt metódust megvalósítania |
| Interface csak interface leszármazottja lehet. | Absztarkt osztályból származhat absztrakt vagy nem absztrakt osztály is |
| Az interface-ek egy osztály perifériás képességeit határozzák meg. Például egy ember és egy jármű is megvalósíthatja az IMozoghat interface-t. | Egy absztrakt osztály az osztály alapvető identitását definálja, a leszármaztatott objektumok azonos típusúak. |
| Ha a különböző implemetációk csak a metódusok szignatúrájában egyeznek, a megvalósításban lényegesen különböznek, inkább interface-t használjunk | Ha a különböző implementációk hasonlóan viselkednek, inkább az absztrakt osztály használatos. |
| Lassabb | Gyorsabb |
| Ha egy új metódust adunk az interface-hez, annak implementálását az összes megvalósító osztályon végig kell görgetni | Ha egy új metódust adunk az absztrakt osztályhoz, annak alapértelmezett viselkedését már az absztrakt osztályban megvalósíthatjuk, így az összes leszármaztatott osztály helyesen fog működni |

---

[Vissza](./index.md)

---
