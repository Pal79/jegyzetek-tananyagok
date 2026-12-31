
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](./main.md)

---

# Egyed-kapcsolat modell

## Az adatbázis tervezés hat fázisa
A jó adatbázis alapfeltétele a megfelelő tervezési munka. A tervezés lépéseit hat különböző fázisba sorolhatjuk. Ezek közül az első kettő jelenti a munka jelentősebb részét, erre kell igen nagy hangsúlyt fektetni. Az ezt követő fázisok már gördülékenyebben kezelhetők, hiszen ekkora már kiderült, hogy mi a feladat, így különböző ismert szabályok és utasítások alkalmazásával eljutunk a kész adatbázisig.

### 1. fázis:
A tárolási igények összegyűjtése.<br/>&nbsp;&nbsp;&nbsp;Meg kell vizsgálnunk a konkrét feladatot, meg kell tudni, hogy mi az amit tárolni kell, a tárolandó adatok milyen csoportokba sorolhatók, a csoportok milyen kapcsolatban állnak egymással. Ez elsősorban a leendő felhasználókkal való kommunikációt jelenti, tőlük kell megtudni a feladat lehető legrészletesebb megfogalmazását. Ez a fázis a tervezés legfontosabb és legmunkaigényesebb eleme, igen nagy körültekintéssel kell eljárni, hogy az általunk készítendő modell jól fedje a valóságot.

### 2. fázis:
A magas szintű modell (koncepcionális séma) elkészítése<br/>&nbsp;&nbsp;&nbsp;A tervezés első fázisában összegyűjtött információk alapján a tárolandó adatokat csoportosítjuk, feltárjuk a csoportok közötti kapcsolatokat és elkészítjük a feladat egyedkapcsolat (vagy kiterjesztett egyedkapcsolat) modelljét. A kész modellel visszatérünk a felhasználókhoz és még egyszer átbeszéljük a feladatot. A modell igen közérthető, így a szakmában nem járatos felhasználók is könnyen megértik, és az esetleges hibát vagy hiányosságot könnyen felfedezik. Ha kell a modellt módosítjuk, és csak akkor lépünk a következő fázisra, ha az már elérte végleges formáját.

### 3. fázis:
Az adatbázis-kezelő rendszer típusának kiválasztása<br/>&nbsp;&nbsp;&nbsp;Eldöntjük, hogy milyen típusú adatbázis-kezelő rendszert választunk. Ez lehet hierarchikus, hálós vagy relációs. Napjainkban túlnyomó többségében relációs rendszereket használunk.

### 4. fázis:
A magas szintű modell leképezése alacsony szintű (logikai) modellé<br/>&nbsp;&nbsp;&nbsp;Egyszerű leképezési szabályok alkalmazásával átalakítjuk a magas szintű modellt az előző fázisban kiválasztott alacsony szintű modellé.

### 5. fázis:
Fizikai tervezés<br/>&nbsp;&nbsp;&nbsp;A konkrét adatbázis-kezelő rendszer ismeretében megtervezzük a tárolás és hozzáférés konkrét fizikai megoldásait. Mindez nagyban függ a használt rendszer lehetőségeitől. A tárolásnál általában beállítható a rekordok fizikai rendezettsége valamely mező (általában az elsődleges kulcs) szerint. A tárolási mód megválasztásánál arra törekszünk, hogy az adatbázissal kapcsolatos műveleteket minél kevesebb háttértár használattal meg tudjuk valósítani. Az adatokhoz való hozzáférés lehet egyszerű, vagy történhet valamilyen indexállomány segítségével. Az indexelés gyorsítja a lekérdezéseket, de lassítja az adatmanipulációs műveleteket, emiatt gondosan meg kell tervezni, hogy melyik mezők szerint érdemes indexelni.

### 6. fázis:
Megvalósítás<br/>&nbsp;&nbsp;&nbsp;A konkrét adatbázis-kezelő rendszerben létrehozzuk az adatbázist.

## Az Egyed-Kapcsolat modell
Az adatbázis tervezés második fázisa általában a feladat Egyed-Kapcsolat modelljének (továbbiakban EK modell) elkészítését jelenti. Példákon keresztül ismerkedjünk meg a modell építőköveivel, jellemzőivel, elkészítésének menetével.

Az EK modell egy jól áttekinthető szemléletes ábra, amely könnyen érthető formában ábrázolja a készítendő adatbázist, amellyel a valóság egy kis részét modellezzük. A séma teljesen független az adatbázis-kezelő rendszer típusától, bármelyik számára jó kiinduló alapot képez. Felépítését tekintve egyedtípusokból, a hozzájuk tartozó attribútumokból és az egyedtípusok közötti kapcsolatokból áll.

**Példa**:  
Egy nagyon egyszerű személyi adatbázist kell terveznünk. Tárolni kell a személyi számot, a nevet, a lakcímet és a személy hobbijait. A lakcímet válasszuk szét összetevőire, mert a későbbiekben az egyes összetevők alapján fogunk az adatbázisban keresni.

A tárolási igényeknek megfelelően elkészített EK modell:

![sql-009.png](../pictures/sql/sql-009.png)

Az ábrán jól látható az adatok rendszere, amit a feladat kiírása megad. Láthatjuk, hogy a tárolandó személyeknek különböző tulajdonságait tároljuk, sőt a „lakcím” tulajdonság még további tulajdonságokra bontható. A „hobbi” tulajdonság kettős keretet kapott, mivel egy személynek több hobbija is lehet. A többi tulajdonság személyenként csak egy értéket vehet fel, így azokat egyvonalas kerettel ábrázoljuk. A „szszám” meghatározó (kulcsfontosságú) tulajdonság, a személy egyértelműen beazonosítható vele, amit a tulajdonság aláhúzásával jelölünk. Az ábrán látható tulajdonságok mind-mind a személyt jellemzik amely ebben a modellben az egyetlen egyedtípus.

### Az egyedtípus

A modellezni kívánt világ közös tulajdonságokkal rendelkező elemeinek halmaza.

Pl: EMBER, AUTÓ, KÖNYV, TANTÁRGY

Jelölés az EK modellben: Téglalap alakú keretben tiszta nagybetűvel jelöljük.
Pl:

![sql-010.png](../pictures/sql/sql-010.png)

### Az egyed
Az egyedtípus egy konkrét eleme.  
Pl: A SZEMÉLY egyedtípus egy konkrét eleme Gipsz Jakab a személyi számával, lakcímével és hobbijával.

### Az attribútum
Az egyedtípusokat jellemző tulajdonság.  
Pl: név, születési dátum, rendszám, szín, testmagasság

Különböző attribútumokat különböztetünk meg:
- kulcs attribútum: Az egyedeket egyértelműen azonosítja az egyedtípuson belül. Előfordul, hogy nem található azonosító attribútum, ilyenkor több attribútum kombinációjával kíséreljük meg a kulcsot létrehozni
- egyszerű attribútum: Nem bontható további attribútumokra. Pl: szín, típus, testsúly
- összetett attribútum: további attribútumokra bontható. Pl: A „név” bont- ható „vezetéknév”-re és „keresztnév”-re.
- egyértékű attribútum: Az egyes egyedeknél az értelmezési tartomány csak egy elemét veheti fel. Pl: testmagasság, hajszín, rendszám
- többértékű attribútum: Az egyes egyedeknél az értelmezési tartomány egyszerre több elemét is felveheti. Pl: hobbi, kedvenc_zene

Az összetett attribútumot csak akkor bontjuk részeire, ha az a feladat miatt fontos, ha ez nem így van, akkor egyszerű attribútumként kezeljük. (Például, ha a személyek nevét mindig egyben kezeljük, akkor felesleges szétszedni vezeték és keresztnévre.)

Jelölés az EK modellben: Ellipszis alakú keretben tiszta kisbetűvel jelöljük, az egyedtípushoz vonallal kapcsoljuk.

Egyértékű attribútum:

![sql-011.png](../pictures/sql/sql-011.png)

A többértékű attribútumot kettős kerettel látjuk el:

![sql-012.png](../pictures/sql/sql-012.png)

A kulcs attribútumot aláhúzzuk:

![sql-013.png](../pictures/sql/sql-013.png)

**Példa**: Dolgozókat és autóikat tartalmazó adatbázist kell tervezni. Tárolandó a dolgozó igazolványszáma, neve, címe, az autó rendszáma, típusa, színe. Minden dolgozót tárolunk, tehát azt is, akinek nincsen autója. Csak olyan autót tárolunk, amely valamely dolgozó tulajdona. Egy dolgozónak több autója is lehet, de minden autónak csak egy gazdája van.

Az EK modell:

![sql-014.png](../pictures/sql/sql-014.png)

A példa két egyedtípust tartalmaz, hiszen a tárolandó tulajdonságok egy csoportja a dolgozót, másik csoportja az autót jellemzi. A két egyedtípus között a tulajdonjog viszonya teremt kapcsolatot.

### A kapcsolat

Két vagy több egyedtípus kapcsolatban van egymással, ha van olyan, a feladat szempontjából fontos rendezőelv, amely az egyedtípusok egyedeit egymáshoz rendeli.

A kapcsolat jellemzői:
- A kapcsolat fokszáma: Egy pozitív egész szám, amely megadja, hogy a kapcsolatban hány egyedtípus vesz részt.
- A kapcsolattípus: Azt mutatja, hogy az egyik egyedtípushoz tartozó egyed, hány másik egyedtípushoz tartozó egyeddel van kapcsolatban. (1-1, 1-N, M-N)
- A kapcsolatban való részvétel:
   - Teljes, ha az egyedtípus minden egyede kapcsolatban van a másik egyedtípus legalább egy egyedével.
   - Részleges, ha van legalább egy egyed, amely nincs kapcsolatban egyetlen másik egyeddel sem.

Jelölés az EK modellben: A kapcsolatnak rövid elnevezést adunk, amely utal a kapcsolatra, és rombusz alakú kerettel látjuk el. Ezen kívül a kapcsolatban résztvevő egyedtípusokhoz kötjük. A kötő vonal egyszerű az egyedtípus részleges részvétele esetén, dupla (egyes szakirodalmakban ezt vastag vonal jelzi) teljes részvétel esetén. A kapcsolat típusát a vonalak fölé írjuk. Példánkban a kapcsolat 1 oldala a dolgozó, mert minden autó 1 dolgozóhoz köthető, az autó az N oldal, mert egy dolgozóhoz több autó is köthető. A dolgozó részvétele részleges, mert nem mindenkinek van autója, az autóé viszont teljes, mert minden autónak van tulajdonosa.

Léteznek rekurzív kapcsolatok is, amikor egy egyedtípus egyede ugyanazon egyedtípus más egyedeivel van kapcsolatban.
Ábrázoljuk egy vállalat dolgozóinak és a főnöküknek kapcsolatát. Dolgozó és főnök ugyanazon egyedtípus egyedei.

Az EK modell:

![sql-015.png](../pictures/sql/sql-015.png)

### A gyenge egyedtípus

Olyan egyedtípus, amelynek nincs olyan attribútuma (és attribútum kombinációja sem), amelyet kulcsként használhatnánk. A vele kapcsolatban lévő egyedtípusok közül van legalább egy, amely segítségével a gyenge egyedtípus egyedei azonosíthatók. Az azonosító egyedtípust szülő egyednek nevezzük, a kapcsolatot pedig
azonosító kapcsolatnak.

**Példa**: Kutyákat és gazdáikat tartalmazó adatbázisról van szó. Tárolandó a gazdi igazolványszáma, neve, címe, a kutya neve és fajtája. Minden kutyának van gazdája és pontosan egy. Minden gazdának van kutyája és lehet neki több is.

Az EK modell:

![sql-016.png](../pictures/sql/sql-016.png)

Belátható, hogy a kutya egyedtípusnak nincs kulcs attribútuma. A kutya azonosítása a gazdájával lehetséges. Azonban a gazdi igazolványszáma segítségével a kutya csak abban az esetben azonosítható egyértelműen, ha a gazdinak csak egy kutyája van. A több kutyás gazdák esetében további azonosítás szükséges, vagyis a gazda kutyáit meg kell tudni különböztetni egymástól. Ehhez keresünk egy olyan attribútumot a kutya jellemzői közül, amely erre alkalmas. Ilyen esetünkben a kutya neve, amely a gazdán belül már egyértelműen azonosít. A kutya nevét parciális kulcsnak nevezzük.

A parciális kulcs a szülő egyeden belül azonosítja a gyenge egyedet.

A gyenge egyedtípus azonosítása a szülő egyedtípus elsődleges kulcsával és a gyenge egyedtípus parciális kulcsával (ha van neki) együttesen lehetséges.

Jelölés az EK modellben: A gyenge egyedtípust és az azonosító kapcsolatot szaggatott kerettel látjuk el.

## Egyedkapcsolat modell leképezése relációs modellé
A tervezés negyedik fázisában a kész EK modellt leképezzük az általunk kiválasztott logikai modellé. A leképezés egyszerű szabályok alkalmazásával megoldható.
Mivel napjainkban túlnyomó részt relációs adatbázis-kezelő rendszereket használunk a továbbiakban a relációs modell leképzési szabályait ismerjük meg.

### Egyedtípus leképezése

![sql-017.png](../pictures/sql/sql-017.png)

&nbsp;&nbsp;&nbsp;Relációs modell:  
&nbsp;&nbsp;&nbsp;HALLGATÓ(neptunkód, név, település, utca_hsz, évfolyam)

**A szabály**: Minden egyes egyedtípusnak (a gyenge egyed kivételével) relációt feleltetünk meg, amelynek mezői az egyes egyedek attribútumai lesznek. A kulcsattribútum alkotja a reláció elsődleges kulcsát. Az összetett attribútumot részeire kell bontani.

### A gyenge egyedtípus leképezése

EK modell:

![sql-018.png](../pictures/sql/sql-018.png)

Relációs modell:

![sql-019.png](../pictures/sql/sql-019.png)

**A szabály**: A gyenge egyedtípusnak olyan relációt feleltetünk meg, amelynek elsődleges kulcsa az azonosító (szülő) egyedből képzett reláció elsődleges kulcsából és a gyenge egyed parciális kulcsából (ha van) áll.

### 1-1 kapcsolat leképzése ha mindkét egyedtípus részvétele teljes

EK modell:

![sql-020.png](../pictures/sql/sql-020.png)

Relációs modell:

```bash
HÁZASTÁRSAK(férj_igsz, férj_név, férj_szülidő, fel_igsz, fel_név, fel_szülidő)
```

A szabály: 1-1 kapcsolat és mindkét oldal teljes részvétele esetén a két egyedtípusnak egy közös relációt feleltetünk meg, amelyben mindkét egyedtípus attribútumai szerepelnek. A reláció elsődleges kulcsa tetszőlegesen választva az egyik egyedtípus kulcsattribútuma lesz.

### 1-1 kapcsolat leképzése ha az egyik egyedtípus részvétele teljes, a másiké részleges

EK modell:

![sql-021.png](../pictures/sql/sql-021.png)

Relációs modell:

![sql-022.png](../pictures/sql/sql-022.png)

A szabály: 1-1 kapcsolat és az egyik oldal teljes, a másik részleges részvétele esetén mindkét egyedtípusnak egy-egy relációt feleltetünk meg, amelyek egyenként tartalmazzák az egyedtípusok attribútumait, illetve a teljes oldali relációt kiegészítjük a részleges oldal elsődleges kulcsával, mint idegen kulccsal. A relációk elsődleges kulcsa a megfelelő egyedtípus kulcsattribútuma lesz.

### 1-1 kapcsolat leképzése mindkét egyedtípus részleges részvétele esetén

EK modell:

![sql-023.png](../pictures/sql/sql-023.png)

Relációs modell:

![sql-024.png](../pictures/sql/sql-024.png)

A szabály: 1-1 kapcsolat és mindkét oldal részleges részvétele esetén mindkét egyedtípusnak egy-egy relációt feleltetünk meg, amelyek egyenként tartalmazzák az egyedtípusok attribútumait. A relációk elsődleges kulcsa a megfelelő egyedtípus kulcsattribútuma lesz.

A kapcsolatból egy külön relációt hozunk létre, amely a két egyedreláció elsődleges kulcsát tartalmazza, amelyek egyenként idegen kulcsok, közülük az egyiket tetszőlegesen kiválasztjuk a reláció elsődleges kulcsának. Ha a kapcsolatnak vannak attribútumai, akkor azok is a kapcsoló relációba kerülnek.

### 1-N kapcsolat leképzése teljes részvételű N oldal esetén
Az EK modell:

![sql-025.png](../pictures/sql/sql-025.png)

Relációs modell:

![sql-026.png](../pictures/sql/sql-026.png)

A szabály: Mindkét egyedtípusnak külön relációt hozunk létre, melyek kulcsai a kulcsattríbutumok lesznek. Az N-oldali relációt kiegészítjük az 1-oldal elsődleges kulcsával, mint idegen kulccsal. Ha a kapcsolatnak vannak attribútumai, azok az N-oldali relációba kerülnek.

### 1-N kapcsolat leképzése részleges részvételű N oldal esetén
Az EK modell:

![sql-027.png](../pictures/sql/sql-027.png)

Relációs modell:

![sql-028.png](../pictures/sql/sql-028.png)

**A szabály**: Mindkét egyedtípusnak külön relációt hozunk létre, melyek kulcsai a kulcsattríbutumok lesznek. A kapcsolatnak külön relációt hozunk létre, amely tartalmazza a kapcsolat attribútumait és a két egyedreláció elsődleges kulcsát, mint idegen kulcsokat. A kapcsolóreláció kulcsa az N-oldal elsődleges kulcsa lesz.

### M-N kapcsolat leképzése

Az EK modell:

![sql-029.png](../pictures/sql/sql-029.png)

Relációs modell:

![sql-030.png](../pictures/sql/sql-030.png)

A **szabály**: Az egyedek számára külön-külön relációt feleltetünk meg az egyedtípusok attribútumaival. A kapcsolatnak külön relációt hozunk létre, amely a kapcsolat attribútumait és az egyedrelációk elsődleges kulcsait tartalmazza, melyek a reláció összetett elsődleges kulcsát képezik, illetve egyenként idegen kulcsok is, amelyek segítségével hivatkozhatunk az egyedrelációk rekordjaira.

### Többágú M-N kapcsolat leképzése
Az EK modell:

![sql-031.png](../pictures/sql/sql-031.png)

Relációs modell:

![sql-032.png](../pictures/sql/sql-032.png)

A **szabály**: Megegyezik a kétágú M-N kapcsolat leképzésével.

### Többértékű attribútum leképzése
Az EK modell:

![sql-033.png](../pictures/sql/sql-033.png)

Relációs modell:

![sql-034.png](../pictures/sql/sql-034.png)

A **szabály**: A többértékű attribútumot kihagyjuk az egyedrelációból és új relációt hozunk létre a számára, amely tartalmazza az egyedreláció elsődleges kulcsát és a többértékű attribútumot, mint a reláció összetett elsődleges kulcsát, ahol az egyedreláció elsődleges kulcsa egyben idegen kulcs is.

### Rekurzív 1-N kapcsolat leképzése
Az EK modell:

![sql-035.png](../pictures/sql/sql-035.png)

Relációs modell:

![sql-036.png](../pictures/sql/sql-036.png)

A **szabály**: Az egyedtípusból kapott relációt kiegészítjük a reláció elsődleges kulcsának megfelelő, de attól eltérő nevű idegen kulccsal, ami a reláció elsődleges kulcsára mutat.

### Rekurzív M-N kapcsolat leképzése
Az EK modell:

![sql-037.png](../pictures/sql/sql-037.png)

Relációs modell:

![sql-038.png](../pictures/sql/sql-038.png)

A **szabály**: A kapcsolatból is relációt hozunk létre a kapcsolat attribútumaival, illetve a résztvevő relációból származó elsődleges kulcsokból összerakott összetett kulccsal. A kulcs összetevői idegen kulcsok is, melyek a résztvevő reláció elsődleges kulcsára mutatnak.

---

[Vissza](./main.md)

---
