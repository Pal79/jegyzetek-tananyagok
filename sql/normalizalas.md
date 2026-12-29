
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

# Normalizálás

## Normalizálás I.
Egy adatbázis megtervezésénél első lépés az adatigények összegyűjtése. Ezekből, és a műveleti igényekből kiindulva, az adatok „káoszából” meghatározott lépésekkel juthatunk el egyfajta rendet tükröző relációs modellhez. Az egyik ilyen, elméletileg is jól megalapozott módszer a normalizálás. A normalizálás eredményét általában három lépéssel érhetjük el. A normalizáció lényegében táblázatszétbontó relációs műveletek sorozata, amelyek eredményeként egymással kapcsolatban álló, az eredetinél kisebb tárolási igényű relációkat kapunk. A szétbontás (dekompozíció) haszna nagyjából eképpen foglalható össze:
- csökken a tárolási igény (bizonyos adatokat nem tárolunk feleslegesen többször is)
- megszűnnek a törlési, módosítási és beszúrási problémák (anomáliák)
- logikailag áttekinthetőbb lesz a táblázat

Anomáliák (problémák): A felesleges tárolás beírási, ill. módosítási anomáliákhoz vezethet.  
Törlési anomália lép fel, ha egy rekord törlésével eltűnik egy, a későbbiekben még lényeges információ is.

A mindennapi életben azonban nem minden táblázat van normál formában. A normalizáció
első lépése, hogy létrehozzuk az első normál formát (1NF). Ahhoz, hogy a táblázat első
normál formában legyen, a következő kritériumoknak kell megfelelni:
- Az oszlopok száma és sorrendje minden sorban azonos. Egy ellenpélda:

![sql-001.png](../pictures/sql/sql-001.png)

- Minden oszlop csak meghatározott értéket vehet fel az attribútum értéktartományából. Például valakinek a neve Kiss Béla lehet, de MZ/X nem. Egy egész szám nem lehet 7.5, stb.
- Minden attribútum csak egyetlen értéket vehet fel a megengedett tartományból. Egy ellenpélda többértékű tulajdonságokkal:

$$
\begin{array}{|l|l|l|}
\hline
\textbf{Név} & \textbf{Szakma} & \textbf{Hobbi} \\
\hline
\text{Kiss István} & \text{lakatos} & \text{számítógép, telefonálás} \\
\hline
\text{Nagy Gábor} & \text{kovács, asztalos, kőműves} & \text{angol nyelv, olvasás} \\
\hline
\end{array}
$$

- Minden sorhoz egy egyedi kulcs tartozik, amitől az összes többi attribútum funkcionálisan függ (nincs két egyforma sor). Egy ellenpélda:

$$
\begin{array}{|l|l|l|}
\hline
\text{Név} & \text{Város} & \text{Foglalkozás} \\
\hline
\text{Arany I.} & \text{Veszprém} & \text{nyelvtanár} \\
\hline
\text{Arany I.} & \text{Veszprém} & \text{nyelvtanár} \\
\hline
\text{Hálós T.} & \text{Veszprém} & \text{kémikus} \\
\hline
\end{array}
$$

Személyi számmal (kulcs) kiegészítve, a kritérium teljesül:
$$
\begin{array}{|l|l|l|l|}
\hline
\textbf{Személyiszám} & \text{Név} & \text{Város} & \text{Foglalkozás} \\
\hline
\text{17504084569} & \text{Arany I.} & \text{Veszprém} & \text{nyelvtanár} \\
\hline
\text{28111234567} & \text{Arany I.} & \text{Veszprém} & \text{nyelvtanár} \\
\hline
\text{27710241273} & \text{Hálós T.} & \text{Veszprém} & \text{kémikus} \\
\hline
\end{array}
$$


Ha egy táblázat megfelel a felsorolt feltételeknek, akkor már relációnak nevezhető, éspedig olyan relációnak, amelyik legalább első normál formában (1NF) van. Minden relációs adatbázis-kezelő rendszer előírja az 1NF kritériumot. A normalizálás első lépése (ha erre szükség van) 1NF táblázat(ok) létrehozása. Ezt követi a 2NF, majd a 3NF elérése. Esetleg szükség lehet negyedik normál formára (4NF) is.

A könnyebb érthetőség kedvéért egy példa segítségével nézzük végig a normalizálás folyamatát!

Egy kórházban a betegeknek kartonjuk van. Ezen a kartonon szerepel a nevük, címük, más személyi adataik, továbbá betegségeik. A betegségükből következik hogy melyik osztályon fekszenek, valamint az, hogy milyen gyógyszereket kapnak. Képzeljük el, hogy ezek a kartonok mind a kórház adminisztrációs irodájában vannak. Tegyük fel, hogy valakinek kimutatást kell készítenie arról, hogy egy bizonyos gyógyszert hány beteg szed. Az illetőnek az összes kartont végig kell lapoznia, a rengeteg adatból ki kell keresnie a gyógyszerek nevét. Ki kell választania a kartonok közül azoknak a kartonjait, akik az adott gyógyszert szedik. Akár több napot is el lehetne ezzel a munkával tölteni. De az sem lenne kisebb munka, ha főorvos váltás miatt az adott osztályon fekvő betegek kartonját kellene egyenként kijavítani. Az „elrettentő” példákat még hosszan lehetne sorolni, de nem ez a célunk. Én azt szeretném bemutatni, hogy a normalizáció eredményeként kapott relációs modell segítségével ez mennyivel egyszerűbb feladat lesz.

Tegyük fel, hogy a kartonon a következő adatok szerepelnek a betegekről:
- Beteg azonosító (B_azon)
- Beteg neve (B_név)
- Beteg címe (B_cím)
- Betegség
- Osztály azonosító (Oszt_az)
- Osztály név (Oszt_név)
- Főorvos
- Gyógyszer

Képzeljünk el néhány rekord előfordulást, ami segít az elsődleges kulcs kiválasztásában is (célszerű elképzelésünket táblázatba is foglalni, nehogy elkerülje figyelmünket valami lényeges összefüggés):

$$
\begin{array}{|l|l|l|l|l|l|l|l|}
\hline
\text{B_azon} & \text{B_név} & \text{B_cím} & \text{Betegség} & \text{Oszt_az} & \text{Oszt_név} & \text{Főorvos} & \text{Gyógyszer} \\
\hline
\text{444 & \text{Kiss Cili} & \text{Ajka} & \text{sérv} & \text{01} & \text{sebészet} & \text{Dr.Doktor} & \text{Algopyrin<br/>Semicillin} \\
\hline
\text{444} & \text{Kiss Cili} & \text{Ajka} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr.Joó} & \text{Semicillin} \\
\hline
\text{333} & \text{Nagy Pál} & \text{Veszprém} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr.Joó} & \text{Sumetrolim<br/>Demalgon} \\
\hline
\end{array}
$$


Ezzel a táblázattal még nem könnyítettünk sokat a munkánkon, mert az ismétlődések (tárolási redundancia) és az ebből származó anomáliák miatt nehéz karbantartani. Ráadásul első normál formában (1NF) sincs, hiszen vannak benne többértékű mezők (Betegség és Gyógyszer), amit a relációs modell nem visel el. Továbbá hiányzik még az elsődleges kulcs is! A normalizálás első lépése az 1NF kialakítása. Mindenekelőtt a többértékű mezőket kell megszüntetni. A sorok ismételt leírásával elérhetjük ezt a célt.

$$
\begin{array}{|l|l|l|l|l|l|l|l|}
\hline
\text{B_azon} & \text{B_név} & \text{B_cím} & \text{Betegség} & \text{Oszt_az} & \text{Oszt_név} & \text{Főorvos} & \text{Gyógyszer} \\
\hline
\text{444} & \text{Kiss Cili} & \text{Ajka} & \text{sérv} & \text{01} & \text{sebészet} & \text{Dr. Doktor} & \text{Algopyrin} \\
\hline
\text{444} & \text{Kiss Cili} & \text{Ajka} & \text{sérv} & \text{01} & \text{sebészet} & \text{Dr. Doktor} & \text{Semicillin} \\
\hline
\text{444} & \text{Kiss Cili} & \text{Ajka} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr. Joó} & \text{Semicillin} \\
\hline
\text{333} & \text{Nagy Pál} & \text{Veszprém} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr. Joó} & \text{Sumetrolim} \\
\hline
\text{333} & \text{Nagy Pál} & \text{Veszprém} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr. Joó} & \text{Demalgon} \\
\hline
\end{array}
$$


Mivel a relációban azonos sorok nem fordulhatnak elő, a sorismétlés összetett kulcsot fog eredményezni. Látható, hogy a B_azon önmagában nem elég a rekordok azonosítására. Szükség van a Betegség, sőt a Gyógyszer mezőre is. A három érték együttesen már egyértelműen azonosítja a táblázat sorait. Feltételezzük, hogy egy beteg egy bizonyos betegséget csak egyszer kap meg, valamint egy időben csak egy betegséggel kezelik.

$$
\begin{array}{|l|l|l|l|l|l|l|l|}
\hline
\textit{B_azon} & \text{B_név} & \text{B_cím} & \textit{Betegség} & \text{Oszt_az} & \text{Oszt_név} & \text{Főorvos} & \textit{Gyógyszer} \\
\hline
\text{444} & \text{Kiss Cili} & \text{Ajka} & \text{sérv} & \text{01} & \text{sebészet} & \text{Dr. Doktor} & \text{Algopyrin} \\
\hline
\text{444} & \text{Kiss Cili} & \text{Ajka} & \text{sérv} & \text{01} & \text{sebészet} & \text{Dr. Doktor} & \text{Semicillin} \\
\hline
\text{444} & \text{Kiss Cili} & \text{Ajka} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr. Joó} & \text{Semicillin} \\
\hline
\text{333} & \text{Nagy Pál} & \text{Veszprém} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr. Joó} & \text{Sumetrolim} \\
\hline
\text{333} & \text{Nagy Pál} & \text{Veszprém} & \text{tyúkszem} & \text{02} & \text{szemészet} & \text{Dr. Joó} & \text{Demalgon} \\
\hline
\end{array}
$$

Felületes szemlélődés után esetleg a B_azon és a Gyógyszer értékeket is alkalmasnak találnánk az azonosításra. A táblázat második és harmadik sorában azonban az elsődleges kulcs megegyezne (444, Semicillin), ami nem engedhető meg egy 1NF-ban lévő relációban. Ha a Betegséget komponensként bevonjuk a kulcsba, akkor az azonosítás már egyértelműnek látszik (ha az előfordulási adatok általánosíthatók).

Ez a táblázat már első normál formában (1NF) van, mert:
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

</details>

<details>
<summary>Normalizálás II.</summary>

---

> A normalizálás az adatbázis-tervezés egyik módszere. Célja, hogy az adatok kezdeti káoszából egy áttekinthető, és tárolási szempontból is megfelelő relációs modellt kapjunk. A módszer nem más, mint egy táblázatszétbontó eljárás. A kiinduló helyzet egyetlen táblázat, amelybe minden tárolni kívánt adat össze van zsúfolva. Az eljárás során általában három, esetenként négy lépésben a kezdeti táblát több egymással kapcsolatban lévő táblázattá bontjuk. Az eljárás végén kapott táblázatok anomáliamentesek, redundanciájuk pedig, jóval kisebb, mint a kiinduló táblázatnak.

#### A normalizálás lépései

> A normalizálás során feladatunk, hogy relációinkat úgy alakítsuk át, hogy azok megfeleljenek a normál formák kritériumainak. Először az első normál forma kritériumait kell teljesítenünk, majd a másodikét és a harmadikét. Általában a harmadik normál formánál megállhatunk, csak ritka esetben kell a negyedikig eljutni.

#### Az első normál forma létrehozása

> A tárolási igények összegyűjtése után már tisztában vagyunk azzal, hogy milyen adatokat akarunk tárolni. Első feladatunk, hogy megpróbáljuk az adatokat táblázatos formába rendezni, mégpedig úgy, hogy a táblázat megfeleljen a következő feltételeknek:
- az oszlopok száma és sorrendje minden sorban azonos legyen

![sql-005.png](../../.pictures/sql-005.png)

- ne legyen két egyforma sor

- ne legyen két egyforma oszlop

- ne legyen többértékű attribútum

> Ellenpélda (Az „oktatott tárgy” több értéket is felvehet):

| oktató neve | tanszék | oktatott tárgy |
| :---------- | :------ | :------------- |
| Gipsz Jakab | Informatika | Pascal<br/>C++ |


> A többértékű attribútum megszüntetése:

| oktató neve | tanszék | oktatott tárgy |
| :---------- | :------ | :------------- |
| Gipsz Jakab | Informatika | Pascal |
| Gipsz Jakab | Informatika | C++ |

- minden sort egyértelműen lehessen azonosítani egy egyedi kulcs segítségével

> Példa: A statisztikai hivatal felmérést kíván készíteni a TV-nézők és az általuk nézett filmek közötti viszonyról. Feladatunk a felmérés adatainak tárolásához szükséges adatbázis megtervezése.
> Tárolni kell a nézők igazolványszámát, nevét, lakhelyét (csak a település nevét), azt, hogy egy bizonyos filmet hány alkalommal láttak, a filmek címét, hosszát, gyártási évét, műfaját, a gyártó nevét és címét. Feltételezzük, hogy azonos című filmeket nem tárolunk.

> Az első normál forma (néhány rekorddal):

##### FILMNÉZŐK
| *igsz* | név | lakhely | alkalom | *f_cím* | hossz | gy_év | műfaj | gy_név | gy_cím |
| :----- | :-- | :------ | :------ | :------ | :---- | :---- | :---- | :----- | :----- |
| ad12345678 | Gipsz Jakab | Eger | 4 | Star Wars | 100 | 1977 | sci-fi | Lucasfilm | Hollywood,<br/>USA |
| ad12345678 | Gipsz Jakab | Eger | 1 | Gyűrűk ura | 180 | 2001 | kaland | New Line Cinema | New Zeland |
| ad98765432 | Kukor Ica | Győr | 2 | Star Wars | 100 | 1977 | sci-fi | Lucasfilm | Hollywood,<br/>USA |

> Az elsődleges kulcsot az **igsz** és az **f_cím** mezők kombinációjából képezzük.

> A nem kulcs attribútumokat az elsődleges kulcs egyértelműen meghatározza, vagyis funkcio- nálisan függenek az elsődleges kulcstól.

> A **funkcionális függés** azt jelenti, hogy egy attribútum (vagy attribútumhalmaz) egyértelműen meghatároz más attribútumokat, vagyis azok függenek tőle.

> A kapott reláció első normál formában van, mert megfelel az első normál forma követelményeinek.

#### A második normál forma létrehozása

> Ha vannak olyan attribútumok, amelyeket az összetett elsődleges kulcs egy része is egyértelműen meghatároz, akkor ezeknek az attribútumoknak a kulcs részével együtt egy külön relációt hozunk létre. Ennek megfelelően több táblázatra bontjuk az első normál formában lévő táblázatunkat. Az így kapott táblázatok nem kulcs attribútumait a kulcs egésze határozza meg, vagyis a kulcs nem bontható úgy részekre, hogy valamely rész meghatározna akár egy attribútumot is. Ebben az esetben a nem kulcs attribútumok teljesen függenek az elsődleges kulcstól.

> A szétbontással létrejött táblázatok között kapcsolatot kell létrehozni, annak érdekében, hogy az eredetileg összetartozó adatokat, melyek most már nem egy, hanem több táblázatban vannak, össze lehessen párosítani. A kapcsolatot egyszerűbb esetben létrehozhatjuk úgy, hogy az egyik tábla elsődleges kulcsát a másik táblában is szerepeltetjük, mint idegen kulcsot. Ennek feltétele, hogy az így létrehozott idegen kulcs minden egyes rekordnál kitöltött legyen, illetve egyértékű attribútum legyen. Ha ezek a feltételek nem teljesülnek (még úgy sem, hogy a két táblázatot felcseréljük), akkor kizárólag kapcsoló táblázattal lehet a kapcsolatot megvalósítani. A kapcsoló tábla a kapcsolni kívánt táblák elsődleges kulcsait tartalmazza, amelyek egyenként idegen kulcsok.

##### A példánk:

> Az összetett kulcs **igsz** része egyértelműen meghatározza a néző nevét és lakcímét, így ezekkel az attribútumokkal új relációt hozunk létre.
> A kulcs **f_cím** része a hossz, gy_év, műfaj, gy_név, gy_cím attribútumokat határozza meg, ezekkel is új relációt hozunk létre.
> Az alkalom attribútum az egyetlen, amelyet az összetett kulcs határoz meg.

> Esetünkben három reláció jön létre. Valójában a NÉZŐ táblát kell a FILM táblával összekapcsolni. A néző igazolványszámát nem hozhatjuk létre a FILM relációban is, mert az ott többértékű attribútum lenne (egy filmet többen is látnak). A dolog fordítva sem működik, mert a film címe sem szerepelhet a NÉZŐ relációban, hiszen ott többértékű attribútum lenne (egy néző több filmet is láthat). Nem marad más választás, mint a kapcsolótábla. Olyan szerencsénk van, hogy az alkalom attribútumnak köszönhetően a kapcsolótábla már létre is jött, illetve megmaradt az eredeti relációból.
> A kapcsolótábla tartalmazza a két tábla elsődleges kulcsát, amelyek együtt képzik a kapcsolótábla összetett elsődleges kulcsát, illetve egyenként idegen kulcsok is, melyek visszamutatnak a NÉZŐ és a FILM tábla elsődleges kulcsára. Ezen kívül tartalmazza azokat az attribútumokat, amelyeket az összetett kulcs határozott meg (az alkalom volt egyedül ilyen).

![sql-006.png](../../.pictures/sql-006.png)

> Az így kapott relációk második normál formában vannak, mert első normál formában vannak és a nem kulcs attribútumok teljesen függenek az elsődleges kulcstól.

> A **teljes függés** azt jelenti, hogy egy attribútumhalmaz úgy határoz meg egyértelműen más attribútumokat, hogy a meghatározó attribútumhalmaz minimális, vagyis nem bontható úgy részekre, hogy valamely rész az eredetileg meghatározott attribútumokból akár egyet is egyértelműen meghatározzon, így a meghatározott attribútumok teljesen függenek az őket meghatározó attribútumhalmaztól.

#### A harmadik normál forma létrehozása

> Azt az esetet, amikor egy nem kulcs attribútum egyértelműen meghatároz egy másik attribútumot **tranzitív függésnek** nevezzük. Ha ilyen függést találunk valamelyik relációban, akkor ezekkel az attribútumokkal új relációt hozunk létre, melynek elsődleges kulcsa lesz az az attribútum, amelyből a tranzitív függés kiindult. Az eredeti relációval pedig kapcsolatot kell létesíteni a második normál formánál ismertetett módon.

> A FILM relációban láthatunk tranzitív függést, hiszen a gyártó neve egyértelműen meghatározza a gyártó címét.

![sql-007.png](../../.pictures/sql-007.png)

> Az így kapott relációk mindegyike harmadik normál formában van, mert második normál formában vannak, és nem tartalmaznak tranzitív függést.


---

### Feladatok

> Normalizálás segítségével tervezzük meg az adatbázisokat.

1. Egy borszaküzlet nyilvántartó rendszerének adatbázisát kell megterveznünk. Tárolni kell a bor azonosítóját, nevét, színét, árát, aktuális raktárkészletét, a termelő adószámát, nevét, székhelyét, és telefonszámát. Egy termelő többféle bort is termel, viszont egy konkrét azonosítóval ellátott bort csak egy termelő termel.

2. Országos autós túraverseny adatbázisát kell megterveznünk. Tárolni kell a versenyzők nevét, lakcímét, rajtszámát, autóik rendszámát, típusát, színét, hengerűrtartalmát, gyártási évét. Egy versenyző egy autóval indul, minden versenyző, és minden autó részt vesz a versenyen.

3. Egy vállalat dolgozóit különféle tanfolyamokra küldi. Egy nyilvántartó rendszer segítségével követhető nyomon, hogy ki milyen tanfolyamot, milyen eredménnyel végzett el. A tárolási igények: az alkalmazottak igazolványszáma, neve, születési dátuma, lakcíme, a tanfolyam kódja, neve, összóraszáma, a vizsga típusa (szóbeli, írásbeli) és a vizsga eredménye. Egy ember több tanfolyamon is részt vehet, egy tanfolyamra pedig több ember is beiratkozhat.

4. Egy vállalat szolgálati autóit szeretné nyilvántartani. Tárolni kell az autók rendszámát, motor- és alvázszámát, típusát, gyártási évét, fajtakódját, fajtáját (teher, személy, pótkocsi, ...), a fajta maximális össztömegét, a járművet használó dolgozó igazolványszámát, nevét, címét és telefonszámát. Egy ember több autót is használhat, de egy autónak csak egy gazdája van. Az adatbázisban minden dolgozót tárolunk függetlenül attól, hogy van e szolgálati autója vagy sem.

---

[Vissza](./main.md)

---
