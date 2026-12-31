# Normalizálás

> Egy adatbázis megtervezésénél első lépés az adatigények összegyűjtése. Ezekből, és a műveleti igényekből kiindulva, az adatok „káoszából” meghatározott lépésekkel juthatunk el egyfajta rendet tükröző relációs modellhez. Az egyik ilyen, elméletileg is jól megalapozott módszer a normalizálás. A normalizálás eredményét általában három lépéssel érhetjük el. A normalizáció lényegében táblázatszétbontó relációs műveletek sorozata, amelyek eredményeként egymással kapcsolatban álló, az eredetinél kisebb tárolási igényű relációkat kapunk. A szétbontás (dekompozíció) haszna nagyjából eképpen foglalható össze:
- csökken a tárolási igény (bizonyos adatokat nem tárolunk feleslegesen többször is)
- megszűnnek a törlési, módosítási és beszúrási problémák (anomáliák)
- logikailag áttekinthetőbb lesz a táblázat

> Anomáliák (problémák): A felesleges tárolás beírási, ill. módosítási anomáliákhoz vezethet.
> Törlési anomália lép fel, ha egy rekord törlésével eltűnik egy, a későbbiekben még lényeges információ is.

> A mindennapi életben azonban nem minden táblázat van normál formában. A normalizáció
első lépése, hogy létrehozzuk az első normál formát (1NF). Ahhoz, hogy a táblázat első
normál formában legyen, a következő kritériumoknak kell megfelelni:
- Az oszlopok száma és sorrendje minden sorban azonos. Egy ellenpélda:

![sql-001.png](../../.pictures/sql-001.png)

- Minden oszlop csak meghatározott értéket vehet fel az attribútum értéktartományából. Például valakinek a neve Kiss Béla lehet, de MZ/X nem. Egy egész szám nem lehet 7.5, stb.
- Minden attribútum csak egyetlen értéket vehet fel a megengedett tartományból. Egy ellenpélda többértékű tulajdonságokkal:

| Név | Szakma | Hobbi |
| :-- | :----- | :---- |
| Kiss István | lakatos | számítógép<br/>telefonálás |
| Nagy Gábor | kovács<br/>asztalos<br/>kőműves | angol nyelv<br/>olvasás |


- Minden sorhoz egy egyedi kulcs tartozik, amitől az összes többi attribútum funkcionálisan függ (nincs két egyforma sor). Egy ellenpélda:

| Név | Város | Foglalkozás |
| :-- | :---- | :---------- |
| Arany I. | Veszprém | nyelvtanár |
| Arany I. | Veszprém | nyelvtanár |
| Hálós T. | Veszprém | kémikus |


Személyi számmal (kulcs) kiegészítve, a kritérium teljesül:
| **Személyiszám** | Név | Város | Foglalkozás |
| :----------- | :-- | :---- | :---------- |
| 17504084569 | Arany I. | Veszprém | nyelvtanár |
| 28111234567 | Arany I. | Veszprém | nyelvtanár |
| 27710241273 | Hálós T. | Veszprém | kémikus |


> Ha egy táblázat megfelel a felsorolt feltételeknek, akkor már relációnak nevezhető, éspedig olyan relációnak, amelyik legalább első normál formában (1NF) van. Minden relációs adatbázis-kezelő rendszer előírja az 1NF kritériumot. A normalizálás első lépése (ha erre szükség van) 1NF táblázat(ok) létrehozása. Ezt követi a 2NF, majd a 3NF elérése. Esetleg szükség lehet negyedik normál formára (4NF) is.

> A könnyebb érthetőség kedvéért egy példa segítségével nézzük végig a normalizálás folyamatát!

> Egy kórházban a betegeknek kartonjuk van. Ezen a kartonon szerepel a nevük, címük, más személyi adataik, továbbá betegségeik. A betegségükből következik hogy melyik osztályon fekszenek, valamint az, hogy milyen gyógyszereket kapnak. Képzeljük el, hogy ezek a kartonok mind a kórház adminisztrációs irodájában vannak. Tegyük fel, hogy valakinek kimutatást kell készítenie arról, hogy egy bizonyos gyógyszert hány beteg szed. Az illetőnek az összes kartont végig kell lapoznia, a rengeteg adatból ki kell keresnie a gyógyszerek nevét. Ki kell választania a kartonok közül azoknak a kartonjait, akik az adott gyógyszert szedik. Akár több napot is el lehetne ezzel a munkával tölteni. De az sem lenne kisebb munka, ha főorvos váltás miatt az adott osztályon fekvő betegek kartonját kellene egyenként kijavítani. Az „elrettentő” példákat még hosszan lehetne sorolni, de nem ez a célunk. Én azt szeretném bemutatni, hogy a normalizáció eredményeként kapott relációs modell segítségével ez mennyivel egyszerűbb feladat lesz.

> Tegyük fel, hogy a kartonon a következő adatok szerepelnek a betegekről:
- Beteg azonosító (B_azon)
- Beteg neve (B_név)
- Beteg címe (B_cím)
- Betegség
- Osztály azonosító (Oszt_az)
- Osztály név (Oszt_név)
- Főorvos
- Gyógyszer

> Képzeljünk el néhány rekord előfordulást, ami segít az elsődleges kulcs kiválasztásában is (célszerű elképzelésünket táblázatba is foglalni, nehogy elkerülje figyelmünket valami lényeges összefüggés):

| B_azon | B_név | B_cím | Betegség | Oszt_az | Oszt_név | Főorvos | Gyógyszer |
| :----- | :---- | :---- | :------- | :------ | :------- | :------ | :-------- |
| 444 | Kiss Cili | Ajka | sérv | 01 | sebészet | Dr.Doktor | Algopyrin<br/>Semicillin |
| 444 | Kiss Cili | Ajka | tyúkszem | 02 | szemészet | Dr.Joó | Semicillin |
| 333 | Nagy Pál | Veszprém | tyúkszem | 02 | szemészet | Dr.Joó | Sumetrolim<br/>Demalgon |


> Ezzel a táblázattal még nem könnyítettünk sokat a munkánkon, mert az ismétlődések (tárolási redundancia) és az ebből származó anomáliák miatt nehéz karbantartani. Ráadásul első normál formában (1NF) sincs, hiszen vannak benne többértékű mezők (Betegség és Gyógyszer), amit a relációs modell nem visel el. Továbbá hiányzik még az elsődleges kulcs is! A normalizálás első lépése az 1NF kialakítása. Mindenekelőtt a többértékű mezőket kell megszüntetni. A sorok ismételt leírásával elérhetjük ezt a célt.

| B_azon | B_név | B_cím | Betegség | Oszt_az | Oszt_név | Főorvos | Gyógyszer |
| :----- | :---- | :---- | :------- | :------ | :------- | :------ | :-------- |
| 444 | Kiss Cili | Ajka | sérv | 01 | sebészet | Dr. Doktor | Algopyrin |
| 444 | Kiss Cili | Ajka | sérv | 01 | sebészet | Dr. Doktor | Semicillin |
| 444 | Kiss Cili | Ajka | tyúkszem | 02 | szemészet | Dr. Joó | Semicillin |
| 333 | Nagy Pál | Veszprém | tyúkszem | 02 | szemészet | Dr. Joó | Sumetrolim |
| 333 | Nagy Pál | Veszprém | tyúkszem | 02 | szemészet | Dr. Joó | Demalgon |


> Mivel a relációban azonos sorok nem fordulhatnak elő, a sorismétlés összetett kulcsot fog eredményezni. Látható, hogy a B_azon önmagában nem elég a rekordok azonosítására. Szükség van a Betegség, sőt a Gyógyszer mezőre is. A három érték együttesen már egyértelműen azonosítja a táblázat sorait. Feltételezzük, hogy egy beteg egy bizonyos betegséget csak egyszer kap meg, valamint egy időben csak egy betegséggel kezelik.

| *B_azon* | B_név | B_cím | *Betegség* | Oszt_az | Oszt_név | Főorvos | *Gyógyszer* |
| :----- | :---- | :---- | :------- | :------ | :------- | :------ | :-------- |
| 444 | Kiss Cili | Ajka | sérv | 01 | sebészet | Dr. Doktor | Algopyrin |
| 444 | Kiss Cili | Ajka | sérv | 01 | sebészet | Dr. Doktor | Semicillin |
| 444 | Kiss Cili | Ajka | tyúkszem | 02 | szemészet | Dr. Joó | Semicillin |
| 333 | Nagy Pál | Veszprém | tyúkszem | 02 | szemészet | Dr. Joó | Sumetrolim |
| 333 | Nagy Pál | Veszprém | tyúkszem | 02 | szemészet | Dr. Joó | Demalgon |


> Felületes szemlélődés után esetleg a B_azon és a Gyógyszer értékeket is alkalmasnak találnánk az azonosításra. A táblázat második és harmadik sorában azonban az elsődleges kulcs megegyezne (444, Semicillin), ami nem engedhető meg egy 1NF-ban lévő relációban. Ha a Betegséget komponensként bevonjuk a kulcsba, akkor az azonosítás már egyértelműnek látszik (ha az előfordulási adatok általánosíthatók).

> Ez a táblázat már első normál formában (1NF) van, mert:
- minden sora különböző
- az oszlopok száma és sorrendje minden sorban azonos
- minden oszlop csak egy attribútum értéket vesz fel
- minden sorhoz egy egyedi kulcs tartozik, amitől az összes többi attribútum funkcionálisan függ

# NORMALIZÁLÁS FOLYTATÁSA

> A második normalizálási lépéshez meg kell vizsgálni, melyek azok az attribútumok, amelyeknek az egyes összetevőktől egyértelműen függenek és melyek azok, amelyeket az összetett kulcs határoz meg. Ezt követően hozzunk létre olyan táblázatokat, amelyekben az összes nem kulcs attribútum teljesen függ az elsődleges kulcstól. A teljesen azt jelenti, hogy az összetevők száma nem csökkenthető, vagyis a kulcs minimális. Ha a kulcs egyszerű, akkor a teljes függés ugyanazt jelenti, mint a funkcionális függés.
- a beteg azonosítójától teljesen függ a beteg neve és címe
- a betegségtől függ az osztály azonosítója és neve, valamint a főorvos
- a harmadik összetevőtől (gyógyszer) nem függ semmi más adat, de szükséges a sorok megkülönböztethetősége céljából.

> A leírt összefüggéseket rajzzal is ábrázolhatjuk:

![sql-002.png](../../.pictures/sql-002.png)

> A rajz alapján a józan ész azt diktálja, hogy három táblázatra célszerű bontani 1NF táblázatunkat.

#### Beteg

| B_azon | B_név | B_cím |
| :----- | :---- | :---- |
| 444 | Kiss Cili | Ajka |
| 333 | Nagy Pál | Veszprém |


#### Ki_Mire_Mit_Szed

| B_azon | Betegség | Gyógyszer |
| :----- | :---- | :---- |
| 444 | sérv | Algopyrin |
| 444 | sérv | Semicillin |
| 444 | tyúkszem | Semicillin |
| 333 | tyúkszem | Sumetrolim |
| 333 | tyúkszem | Demalgon |


#### Osztály

| Betegség | Oszt_az | Oszt_név | Főorvos |
|:-------- | :------ | :------- | :------ |
| sérv | 01 | sebészet | Dr. Doktor |
| tyúkszem | 02 | szemészet | Dr Joó |

> A három táblázat (reláció) már második normál formában van, mert
- 1NF-ben van (előfeltétel) és
- a nem kulcs attribútumok funkcionálisan teljesen függnek az elsődleges kulcstól

> Ebben a lépésben már megjelennek az idegen kulcsok is. A Beteg relációban a B_azon az elsődleges kulcs, mert ez határozza meg a többi tulajdonságot. A Ki_Mire_Mit_Szed relációban elsődleges kulcs a B_azon, a Betegség és a Gyógyszer attribútumok kombinációja, mert ez határozza meg az adott sort. Idegen kulcsok a B_azon és a Betegség mezők, mert a másik két táblázatra ezekkel a kulcsokkal hivatkozhatunk. Az Osztály relációban az elsődleges kulcs a Betegség.

> A három reláció kapcsolatát a tanult módon ábrázolhatjuk is:

![sql-003.png](../../.pictures/sql-003.png)

> Figyelemre méltó azonban az adatok számának csökkenése. Az 1NF táblázat összesen 40
adatot tartalmazott, míg itt a 2NF három relációja összesen 29 adatot tartalmaz csupán! Itt azonban még nem kell megállnunk. Ha az Osztály táblázatot jól megnézzük, észre lehet venni, hogy vannak mezők, amik közvetve is függenek az elsődleges kulcstól: A Betegség meghatározza az Oszt_az osztályazonosítót és az osztály azonosítója meghatározza az
> Osz_név osztálynevet és a főorvost. Emiatt még mindig maradtak rendellenességek. Tegyük fel, hogy megjelenik egy új betegség. Ekkor nemcsak a betegség nevét és az osztály azonosítóját kell bevinni, hanem az osztály nevét és főorvosát is. Lássuk, mi történik, ha megjelenik a vakbél(gyulladás), mint új betegség:

#### Osztály

| Betegség | Oszt_az | Oszt_név | Főorvos |
| sérv | 01 | sebészet | Dr. Doktor |
| tyúkszem | 02 | szemészet | Dr Joó |
| vakbél | 01 | sebészet | Dr. Doktor |

> Az első és a harmadik sorban sok a közös adat. Ahhoz, hogy tudjuk, milyen betegséggel melyik osztályon fekszik a beteg, szükségünk van az osztály azonosítójára, de teljesen felesleges újra tárolni az osztály és a főorvos nevét. Ez sok, ugyanazon osztályra tartozó betegség esetén fölösleges tárolást jelentene. Pl. ha 5 új betegség jelenne ugyanazon az osztályon, az 10 db feleslegesen felvitt adatot jelent!
> Emiatt a táblázatot érdemes két további táblázatra bontani, megszüntetve ezzel a közvetett összefüggéseket:

#### Betegség

| Betegség | Oszt_az |
| :------- | :------ |
| sérv | 01 |
| tyúkszem | 02 |
| vakbél | 01 |

#### Osztály

| Oszt_az | Oszt_név | Főorvos |
| :------ | :------- | :------ |
01 | sebészet | Dr. Doktor |
02 | szemészet | Dr. Joó |

> A Betegség reláció elsődleges kulcsa a Betegség, idegen kulcsa az Oszt_az. Ezzel hivatkozhatunk az Osztály reláció megfelelő rekordjára. Az Oszt_az az Osztály elsődleges kulcsa.
> Ábrázolva a relációk közötti összefüggéseket:

![sql-004.png](../../.pictures/sql-004.png)

> Az így kapott reláció mindegyike harmadik normál formában van, mert
- 2NF-ben van
- funkcionális függés csak az elsődleges kulcsból indul ki; vagyis megszüntettük a közvetett (tranzitív) függéseket.

> Ha most tesszük fel a korábbi kérdéseket, látható mennyivel egyszerűbben és gyorsabban kapható rájuk válasz. A gyógyszerszámláláshoz elegendő egy kisebb táblázatot végignézni, egy esetleges főorvos váltás pedig az Osztály táblázat egyetlen rekordjának módosítását jelenti.

| [Normalizálás menü](normalizalas.md) | [SQL menü](../sql.md) |
