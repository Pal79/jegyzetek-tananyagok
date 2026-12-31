# Az Egyed-Kapcsolat modell

> Az adatbázis tervezés második fázisa általában a feladat Egyed-Kapcsolat modelljének (továbbiakban EK modell) elkészítését jelenti. Példákon keresztül ismerkedjünk meg a modell építőköveivel, jellemzőivel, elkészítésének menetével.

> Az EK modell egy jól áttekinthető szemléletes ábra, amely könnyen érthető formában ábrázolja a készítendő adatbázist, amellyel a valóság egy kis részét modellezzük. A séma teljesen független az adatbázis-kezelő rendszer típusától, bármelyik számára jó kiinduló alapot képez. Felépítését tekintve egyedtípusokból, a hozzájuk tartozó attribútumokból és az egyedtípusok közötti kapcsolatokból áll.

> **Példa**:
> Egy nagyon egyszerű személyi adatbázist kell terveznünk. Tárolni kell a személyi számot, a nevet, a lakcímet és a személy hobbijait. A lakcímet válasszuk szét összetevőire, mert a későbbiekben az egyes összetevők alapján fogunk az adatbázisban keresni.

> A tárolási igényeknek megfelelően elkészített EK modell:

![sql-009.png](../../.pictures/sql-009.png)

> Az ábrán jól látható az adatok rendszere, amit a feladat kiírása megad. Láthatjuk, hogy a tárolandó személyeknek különböző tulajdonságait tároljuk, sőt a „lakcím” tulajdonság még további tulajdonságokra bontható. A „hobbi” tulajdonság kettős keretet kapott, mivel egy személynek több hobbija is lehet. A többi tulajdonság személyenként csak egy értéket vehet fel, így azokat egyvonalas kerettel ábrázoljuk. A „szszám” meghatározó (kulcsfontosságú) tulajdonság, a személy egyértelműen beazonosítható vele, amit a tulajdonság aláhúzásával jelölünk. Az ábrán látható tulajdonságok mind-mind a személyt jellemzik amely ebben a modellben az egyetlen egyedtípus.

#### Az egyedtípus

> A modellezni kívánt világ közös tulajdonságokkal rendelkező elemeinek halmaza.

> Pl: EMBER, AUTÓ, KÖNYV, TANTÁRGY

> Jelölés az EK modellben: Téglalap alakú keretben tiszta nagybetűvel jelöljük.
> Pl:

![sql-010.png](../../.pictures/sql-010.png)

#### Az egyed

> Az egyedtípus egy konkrét eleme.
> Pl: A SZEMÉLY egyedtípus egy konkrét eleme Gipsz Jakab a személyi számával, lakcímével és hobbijával.

#### Az attribútum

> Az egyedtípusokat jellemző tulajdonság.
> Pl: név, születési dátum, rendszám, szín, testmagasság

> Különböző attribútumokat különböztetünk meg:
- kulcs attribútum: Az egyedeket egyértelműen azonosítja az egyedtípuson belül. Előfordul, hogy nem található azonosító attribútum, ilyenkor több attribútum kombinációjával kíséreljük meg a kulcsot létrehozni
- egyszerű attribútum: Nem bontható további attribútumokra. Pl: szín, típus, testsúly
- összetett attribútum: további attribútumokra bontható. Pl: A „név” bont- ható „vezetéknév”-re és „keresztnév”-re.
- egyértékű attribútum: Az egyes egyedeknél az értelmezési tartomány csak egy elemét veheti fel. Pl: testmagasság, hajszín, rendszám
- többértékű attribútum: Az egyes egyedeknél az értelmezési tartomány egyszerre több elemét is felveheti. Pl: hobbi, kedvenc_zene

> Az összetett attribútumot csak akkor bontjuk részeire, ha az a feladat miatt fontos, ha ez nem így van, akkor egyszerű attribútumként kezeljük. (Például, ha a személyek nevét mindig egyben kezeljük, akkor felesleges szétszedni vezeték és keresztnévre.)

> Jelölés az EK modellben: Ellipszis alakú keretben tiszta kisbetűvel jelöljük, az egyedtípushoz vonallal kapcsoljuk.

> Egyértékű attribútum:

![sql-011.png](../../.pictures/sql-011.png)


> A többértékű attribútumot kettős kerettel látjuk el:

![sql-012.png](../../.pictures/sql-012.png)


> A kulcs attribútumot aláhúzzuk:

![sql-013.png](../../.pictures/sql-013.png)

> **Példa**: Dolgozókat és autóikat tartalmazó adatbázist kell tervezni. Tárolandó a dolgozó igazolványszáma, neve, címe, az autó rendszáma, típusa, színe. Minden dolgozót tárolunk, tehát azt is, akinek nincsen autója. Csak olyan autót tárolunk, amely valamely dolgozó tulajdona. Egy dolgozónak több autója is lehet, de minden autónak csak egy gazdája van.

> Az EK modell:

![sql-014.png](../../.pictures/sql-014.png)

> A példa két egyedtípust tartalmaz, hiszen a tárolandó tulajdonságok egy csoportja a dolgozót, másik csoportja az autót jellemzi. A két egyedtípus között a tulajdonjog viszonya teremt kapcsolatot.

#### A kapcsolat

> Két vagy több egyedtípus kapcsolatban van egymással, ha van olyan, a feladat szempontjából fontos rendezőelv, amely az egyedtípusok egyedeit egymáshoz rendeli.

> A kapcsolat jellemzői:
- A kapcsolat fokszáma: Egy pozitív egész szám, amely megadja, hogy a kapcsolatban hány egyedtípus vesz részt.
- A kapcsolattípus: Azt mutatja, hogy az egyik egyedtípushoz tartozó egyed, hány másik egyedtípushoz tartozó egyeddel van kapcsolatban. (1-1, 1-N, M-N)
- A kapcsolatban való részvétel:
   - Teljes, ha az egyedtípus minden egyede kapcsolatban van a másik egyedtípus legalább egy egyedével.
   - Részleges, ha van legalább egy egyed, amely nincs kapcsolatban egyetlen másik egyeddel sem.

> Jelölés az EK modellben: A kapcsolatnak rövid elnevezést adunk, amely utal a kapcsolatra, és rombusz alakú kerettel látjuk el. Ezen kívül a kapcsolatban résztvevő egyedtípusokhoz kötjük. A kötő vonal egyszerű az egyedtípus részleges részvétele esetén, dupla (egyes szakirodalmakban ezt vastag vonal jelzi) teljes részvétel esetén. A kapcsolat típusát a vonalak fölé írjuk. Példánkban a kapcsolat 1 oldala a dolgozó, mert minden autó 1 dolgozóhoz köthető, az autó az N oldal, mert egy dolgozóhoz több autó is köthető. A dolgozó részvétele részleges, mert nem mindenkinek van autója, az autóé viszont teljes, mert minden autónak van tulajdonosa.

> Léteznek rekurzív kapcsolatok is, amikor egy egyedtípus egyede ugyanazon egyedtípus más egyedeivel van kapcsolatban.
> Ábrázoljuk egy vállalat dolgozóinak és a főnöküknek kapcsolatát. Dolgozó és főnök ugyanazon egyedtípus egyedei.

> Az EK modell:

![sql-015.png](../../.pictures/sql-015.png)

#### A gyenge egyedtípus

> Olyan egyedtípus, amelynek nincs olyan attribútuma (és attribútum kombinációja sem), amelyet kulcsként használhatnánk. A vele kapcsolatban lévő egyedtípusok közül van legalább egy, amely segítségével a gyenge egyedtípus egyedei azonosíthatók. Az azonosító egyedtípust szülő egyednek nevezzük, a kapcsolatot pedig
azonosító kapcsolatnak.

> **Példa**: Kutyákat és gazdáikat tartalmazó adatbázisról van szó. Tárolandó a gazdi igazolványszáma, neve, címe, a kutya neve és fajtája. Minden kutyának van gazdája és pontosan egy. Minden gazdának van kutyája és lehet neki több is.

> Az EK modell:

![sql-016.png](../../.pictures/sql-016.png)

> Belátható, hogy a kutya egyedtípusnak nincs kulcs attribútuma. A kutya azonosítása a gazdájával lehetséges. Azonban a gazdi igazolványszáma segítségével a kutya csak abban az esetben azonosítható egyértelműen, ha a gazdinak csak egy kutyája van. A több kutyás gazdák esetében további azonosítás szükséges, vagyis a gazda kutyáit meg kell tudni különböztetni egymástól. Ehhez keresünk egy olyan attribútumot a kutya jellemzői közül, amely erre alkalmas. Ilyen esetünkben a kutya neve, amely a gazdán belül már egyértelműen azonosít. A kutya nevét parciális kulcsnak nevezzük.

> A parciális kulcs a szülő egyeden belül azonosítja a gyenge egyedet.

> A gyenge egyedtípus azonosítása a szülő egyedtípus elsődleges kulcsával és a gyenge egyedtípus parciális kulcsával (ha van neki) együttesen lehetséges.

> Jelölés az EK modellben: A gyenge egyedtípust és az azonosító kapcsolatot szaggatott kerettel látjuk el.

| [EK modell menü](ek-modell.md) | [SQL menü](../sql.md) |
