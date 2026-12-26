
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

# Adatbáziskezelés - Alapok

## Mit nevezünk adatnak?
Az információ tárolására, leírására, feldolgozására szolgál (információ: számunkra új ismeret, pld. új hír)

## Mi az adatelem, atomi adat?
A legkisebb adategység, amire hivatkozni lehet: szám, logikai érték, dátum

## Mit nevezünk adatszerkezetnek, összetett adatnak?
Az adatelemek véges halmaza, melyben az adatelemek között szerkezeti összefüggések vannak.

## Mit nevezünk adatbázisnak?
- a. Az adatbázis azonos minőségű (jellemzőjű), többnyire strukturált adatok összessége, amelyet egy tárolására, lekérdezésére és szerkesztésére alkalmas szoftvereszköz kezel.
- b. Az adatbázis (DB: Database) számítógépen (általában háttértárakon) tárolt adatok összessége. Az adatbázist egy adatbázis kezelő rendszer (DBMS : Database Management System) segítségével használhatjuk. Nem minden (számítógépen tárolt) adathalmazt tekintünk adatbázisnak.
- c. logikailag összefüggő információ vagy adatgyűjtemény.

## Milyen elvárásaink vannak egy modern adatbázis-kezelő rendszerrel kapcsolatban?
- az adatok valamilyen rendszer szerint vannak tárolva
- a rendszer képes (nagyon) sok adat tárolására
- az adatfelvitel, adatmódosítás és adatlekérdezés gyorsan elvégezhető
- az adatok párhuzamosan (osztottan) is elérhetők
- az adatok kezelése biztonságos
   - szabályozhatók a hozzáférési jogosultságok
   - biztonságosak a tranzakciók osztott hozzáférés esetén
   - hatékonyan menthetők az adatok

## Mi az adatbázisok célja, miért hozzuk létre?
Az adatbázisok célja adatok megbízható, hosszú távon tartós (idegen szóval: perzisztens) tárolása, és viszonylag gyors visszakereshetőségének biztosítása.

## Soroljunk fel néhány példát adatbázisok használatára!
- bankok, folyószámlák, tőzsde, elektronikus kereskedelem
- menetrendek
- digitális térképek
- filmek
- alkalmazás boltok
- közösségi hálózatok

## Mire való az adatmodell?
Az adatmodell a logikai adatbázis szerkezeti leírását foglalja magába, nevezetesen azonos
jellemzőjű információk logikai modellezését a rajtuk végezhető logikai műveletek meghatározását tartalmazza. Az adatmodell tehát mindig szerkezeti és műveleti részből tevődik össze. Az adatmodell feladata, hogy a világban található dolgokról, individuumokról számítógéppel könnyen feldolgozható formálisan leírható adatok tárolásához megfelelő szerkezetet, keretet adjon, illetve ezek lekérdezhetőségét, visszakeresését is biztosítani tudja zárt matematikai alakban. Fontos megemlíteni, hogy az adatmodell műveletei kizárólag a logikai értelmű lekérdezésre koncentrálnak; a beszúrás, törlés, módosítás, illetve az információ háttértárról való betöltése, visszakeresése nem az adatmodell, hanem az adatbázis, ezen belül is a fizikai adatbázis feladata, illetve művelete.

## Melyek az adatmodell elemei?
- egyed: Az egyed az, amit le akarunk írni, amelynek az adatait tároljuk és gyűjtjük az adatbázisban. Az egyedet idegen szóval entitásnak nevezzük. Egyednek tekinthetünk például egy személyt.
- tulajdonság: Az attribútum vagyis tulajdonság az egyed valamely jellemzője. Az egyed az attribútumok összességével jellemezhető. Egy személy egy jellemzője lehet például a neve. Az egyedre vonatkozóan megadott tulajdonságok összességét egyedtípusnak nevezzük. Egy személy leírható például a nevével, életkorával, testmagasságával, a szeme és haja színével együttesen. Az egyedre vonatkozóan megadott konkrét tulajdonságokat egyed előfordulásnak nevezzük. Egy egyed-előfordulás például Kis Ede, aki 29 éves, 183 cm magas, kék szemű, barna hajú
- kapcsolat: az egyedek egymáshoz való viszonyát írja le, két vagy több egyed között határoz meg relációt

## Mit nevezünk elsődleges kulcsnak PK (Primary Key)?
A táblázat rekordjainak egyértelmű azonosítója, értéke egyedi. A relációs adatmodell szerint készült táblákban kell, hogy legyen olyan mező, amelynek értéke minden rekordban más és más, két rekordban sohasem egyforma, így alkalmas arra, hogy a rekordokat egyértelműen megkülönböztesse egymástól.

## Mit nevezünk idegen kulcsnak FK (Foreign Key)? Szemléltesd példával
Olyan azonosító, amelynek segítségével egy másik tábla elsődleges kulcsára hivatkozhatunk. Az adatbázisokban nem csupán az egyedtípusokat, hanem azok közti kapcsolatokat is el kell tárolnunk. A táblák közötti kapcsolatok tárolására használjuk az idegen kulcsokat. Idegen kulcsnak nevezzük egy tábla olyan mezőjét, amelynek értékei egy másik tábla rekordjait azonosítják.

## Mit nevezünk relációnak?
Az adatelemek megnevezett, összetartozó csoportjából kialakított olyan kétdimenziós táblázat, amelyik sorokból és oszlopokból áll, és az oszlopok egy-egy tulajdonságot írnak le Ahhoz, hogy egy táblázat reláció legyen: - nem lehet két egyforma sora - minden oszlopnak egyedi neve van - sorok és oszlopok sorrendje tetszőleges.

## Mit nevezünk táblának?
A táblák az adatbázis legfontosabb szerkezetei, minden tábla egyetlen, jól meghatározott tárgyat ír le. A rekordok és a mezők sorrendje lényegtelen, minden tábla tartalmaz legalább egy olyan mezőt, amely egyedi módon azonosítja a tábla rekordjait, ezt elsődleges kulcsnak nevezzük. Azokat a táblákat, amelyek a tárolt adatok alapján információt szolgáltatnak, adattábláknak nevezik. Az ilyen táblákban tárolt adatok általában dinamikusak, mivel módosíthatók és többféle módon feldolgozhatók.

## Mit nevezünk rekordnak?
Az adatbázis egy sora, amelyet rekordnak is neveznek, a tábla egy egyedi példányát írja le. A rekord a teljes mezőkészletet magában foglalja, függetlenül attól, hogy az adott mezők tartalmaznak-e értékeket. Az elsődleges kulcsként használt mező azonosítja a tábla sorait, vagyis a rekordokat.

## Mit nevezünk mezőnek?
Az adatbázis egy oszlopa, amelyben az egyedek tulajdonságértékeit tároljuk.

## Mit nevezünk sémának?
Az adatmodellnek és a leírásnak további számítógépes feldolgozásra is alkalmas tartalmi és formai megfogalmazása. Egy adatbázishoz egy séma tartozik, amely pontosan meghatározza az adatszerkezetet, a tárolási struktúrát, valamint az egyes adatelemek között fennálló logikai kapcsolatokat.

## Mi a redundancia?
Az ismétlődő adatot, amelynek értelmezésével már nem jutunk új információhoz redundáns adatnak nevezzük. Az adatok fölösleges ismétlését redundanciának hívjuk. Az adatbázis-kezelésben a redundancia jelensége káros, hiszen növeli az adatbázis méretét, ráadásul további kezelési nehézségeket, úgynevezett anomáliákat okoz. Az anomáliák lehetetlenné, vagy nehézzé tesznek valamilyen egyszerű rekordkezelő műveletet. Új rekord felvételét nehezíti meg a bővítési anomália. A rekordok törlését a törlési anomália, a rekordokban tárolt mezőértékek átírását a módosítási anomália nehezíti meg.

### Módosítási anomália
- Abban az esetben, ha egy relációban egy adat módosítása több helyen történő módosítást igényel, akkor módosítási anomáliáról beszélünk.

### Törlési anomália
- Amennyiben egy adat törlésével másik, hozzá logikailag nem kapcsolódó adatcsoportot is elveszítünk, törlési anomáliáról beszélünk.

### Beszúrási anomália
- Beszúrási anomáliáról beszélünk abban az esetben, amikor egy adatrekord beszúrása egy másik, hozzá logikailag nem kapcsolódó adatcsoport beszúrását kívánja meg.

## Mi a normalizálás?
A normalizálás folyamata során az adatbázisból kiküszöböljük a különféle anomáliákat, a redundanciát (adattöbbszörözést), így csökken az adatbázisfájl mérete, és az adatbázis tartalma logikailag áttekinthetőbb lesz.

A tervezés során olyan adatstruktúrákat alakítsunk ki, amelyek segítik a hatékony adatkezelést. Fontos hogy egy-egy táblába csak a valóban logikailag összetartozó adatok kerüljenek, és hogy minél kevesebb ismétlődés legyen az adatok között. A relációs modellben külön eljárást fejlesztettek ki arra vonatkozóan, hogy az adatok megfelelő strukturálását, a redundancia csökkentését elősegítsék. Ez a normalizálás folyamata.

### Első normálforma 1NF:
Egy R relációról azt mondjuk, hogy első normálformában (1NF-ben) van, ha minden sorában pontosan egy tulajdonság áll.

Ha kiinduláskor a tárolandó adatok között szerepel többértékű mező az egyes rekordokban, pl. egy tantárgyhoz több oktató, akkor az első lépés, hogy annyi rekordot vegyünk fel, ahány lehetséges értéksorozat előállhat. Ez már 1NF-ben lesz.

Azt mondjuk, hogy egy reláció első normálformában (1NF) van, ha a relációban minden érték elemi, vagyis a reláció nem tartalmaz adatcsoportot.

### Funkcionális függés
Adatok között akkor áll fenn funkcionális függőség, ha egy vagy több adat konkrét értékéből más adatok egyértelműen következnek.

### Második normál forma
Egy relációt második normálformájúnak (2NF) szokás nevezni, ha első normálformájú, és egyetlen másodlagos attribútuma sem függ egyetlen kulcsának valódi részhalmazától. Ha tehát a reláció kulcsa egyetlen mező (vagyis attribútum), a reláció automatikusan 2NF-ben is van. Ha a kulcs összetett, akkor a kulcs semmilyen része nem képes a reláció nem-kulcs mezőinek értékét egyértelműen meghatározni.

### Tranzitív függés
Egy A – C funkcionális függést tranzitív függésnek nevezünk, ha létezik olyan B attribútum halmaz, hogy A - B továbbá B - C.

### Harmadik normál forma
Egy R reláció harmadik normálformában van, ha második normálformájú és egyetlen másodlagos (nem-kulcs) attribútuma sem függ tranzitíven a kulcstól.

### Harmadik normál forma másképpen
Egy R reláció harmadik normálformában van, ha második normálformájú és a másodlagos (nem-kulcs) attribútumok között nincsen funkcionális függés. Boyce/Codd normál forma (BCNF) A normál formákat olyan relációkra is lehet alkalmazni, ahol több kulcs van. A normál formák definíciója alkalmazható a több kulccsal rendelkező relációkra is. Ebben az esetben minden attribútum, amely valamely kulcsnak a része, elsődleges attribútum, de ez az attribútum függhet egy másik, ezt nem tartalmazó kulcs részétől. Ha ez a helyzet fennáll, redundanciát tartalmaz a reláció. Ennek a felismerése vezetett a harmadik normál forma egy szigorúbb meghatározásához, az úgynevezett Boyce/Codd normál formához. Minden elsődleges attribútum teljes funkcionális függőségben van azokkal a kulcsokkal, amelyeknek nem része.

(Megjegyzés: 4NF és 5NF-t csak speciális esetekben szükséges alkalmazni, általában elég a 3NF)

## Milyen adattípusok vannak MySQL-ben?

### Szöveges és bináris adattípusok
$$
\begin{array}{|l|l|}
\hline
\textbf{Típus} & \textbf{Leírás} \\
\hline
\textbf{CHAR(size)} & \text{Fix hosszúságú karakterlánc. 0-255 karaktert tartalmazhat. Minden karaktersorozatot a megadott hosszúságon tárol. Ha kevesebb karaktert írunk bele, akkor jobbról a megadott szélességhez szükséges számú szóközzel töltődik fel.Gyors keresést tesz lehetővé, de nem igazán helytakarékos.} \\
\hline
\textbf{VARCHAR(size)} & \text{Változó hosszúságú karakterlánc.0-255 karaktert tartalmazhat. Csak a maximális hosszt kell megadni. Ha a tárolt karakterlánc, akkor nem lesz kiegészítve, így kevesebb helyet foglal. Keresésnél viszont a változó hosszúság miatt idő és erőforrás- igényesebb mint a CHAR.} \\
\hline
\textbf{TINYTEXT} & \text{Max 255 karakter hosszúságú szöveg.} \\
\hline
\textbf{TEXT} & \text{Max. 65,535 karakter hosszúságú szöveg.} \\
\hline
\textbf{BLOB} & \text{Max. 65,535 bájt méretű bináris adat.} \\
\hline
\textbf{MEDIUMTEXT} & \text{Max.16,777,215 karakter hosszúságú szöveg.} \\
\hline
\textbf{MEDIUMBLOB} & \text{Max. 16,777,215 bájt méretű bináris adat.} \\
\hline
\textbf{LONGTEXT} & \text{Max. 4,294,967,295 karakter hosszúságú szöveg.} \\
\hline
\textbf{LONGBLOB} & \text{Max. 4,294,967,295 bájt méretű bináris adat.} \\
\hline
\textbf{ENUM(x,y,z,stb.)} & \text{Felsorolás. Az oszlopértékek csupán az adott halmaz egy-egy értékét vehetik fel. A halmaz elemeinek max. száma 65,535.} \\
\hline
\textbf{SET} & \text{Felsorolás. Az oszlopértékek csupán az adott halmaz egy vagy több értékét vehetik fel. A halmaz elemeinek max. száma 64.} \\
\hline
\end{array}
$$

### Numerikus adattípusok
$$
\begin{array}{|l|l|}
\hline
\textbf{Típus} & \textbf{Leírás} \\
\hline
\textbf{TINYINT(size)} & \text{"Egész típus. Értéktartomány: -128 tól 127-ig. Előjel nélkül (UNSIGNED): 0-tól 255-ig. "} \\
\hline
\textbf{SMALLINT(size)} & \text{"Egész típus. Értéktartomány: -32768 tól 32767-ig. Előjel nélkül (UNSIGNED): 0-tól 65535 -ig. "} \\
\hline
\textbf{MEDIUMINT(size)} & \text{"Egész típus. Értéktartomány: -8388608-tól 8388607-ig. Előjel nélkül (UNSIGNED): 0-tól 16777215-ig. "} \\
\hline
\textbf{INT(size)} & "\text{Egész típus. Értéktartomány: -2147483648-tól 2147483647-ig. Előjel nélkül (UNSIGNED): 0-tól 4294967295. "} \\
\hline
\textbf{BIGINT(size)} & \text{"Egész típus. Értéktartomány: -9223372036854775808-tól - 9223372036854775807-ig. Előjel nélkül (UNSIGNED): 0 -tól 18446744073709551615-ig. "} \\
\hline
\textbf{FLOAT(size,d)} & \text{"Előjeles lebegőpontos szám. A size az ábrázolási hosszúság, A d a tizedes jegyek száma, amely megadása kötelező. Pontossága 24 tizedes jegy."} \\
\hline
\textbf{DOUBLE(size,d)} & "\text{Előjeles lebegőpontos szám. A size az ábrázolási hosszúság, A d a tizedes jegyek száma, amely megadása kötelező. Pontossága 53 tizedes jegy."} \\
\hline
\textbf{DECIMAL(size,d)} & \text{"Előjeles tömörítetlen lebegőpontos szám. A size az ábrázolási hosszúság, A d a tizedes jegyek száma. Mindkét érték megadása kötelező. Pontossága 53 tizedes jegy."} \\
\hline
\end{array}
$$

### Dátum és idő típusok
$$
\begin{array}{|l|l|}
\hline
\textbf{Típus} & \textbf{Leírás} \\
\hline
\textbf{DATE()} & \text{"Dátum Formátuma: YYYY-MM-DD Értéktartomány: '1000-01-01'-től '9999-12-31'-ig"} \\
\hline
\textbf{DATETIME()} & \text{"Dátum és idó Formátuma:YYYY-MM-DD HH:MM:SS Értéktartomány: '1000-01-01 00:00:00'-tól '9999-12-31 23:59:59'-ig"} \\
\hline
\textbf{TIMESTAMP()} & \text{"Időbélyeg Formátuma: YYYY-MM-DD HH:MM:SS Értéktartomány: '1970-01-01 00:00:01' UTC től '2038-01-09 03:14:07' UTC-ig."} \\
\hline
\textbf{TIME()} & \text{"Idő: Formátuma: HH:MM:SS Értéktartomány: '-838:59:59' -től '838:59:59'-ig"} \\
\hline
\textbf{YEAR()} & \text{"Év Formátuma: YYYY Értéktartomány: 1901 től 2155-ig. Értéktartomány : 70 től 69-ig, (1970 - 2069)"} \\
\hline
\end{array}
$$

## Írjuk fel a SELECT általános alakját!
```sql
SELECT mezőnév, function(), function(), ...
	FROM tabla1
		INNER JOIN tabla2
		...
		ON tabla1.mezo1 = tabla2.mezo2
		...
	WHERE feltétel
	[AND criteria for row selection]
	[OR criteria for row selection]

GROUP BY mezőnév
	HAVING feltétel a csoportosításra
	
	ORDER BY mezőnév
```

## Milyen DDL utasításokat ismersz?
- CREATE
- DROP
- ALTER
- TRUNCATE

## Milyen DM utasításokat ismersz?
- INSERT
- UPDATE
- DELETE

## Milyen DQL utasításokat ismersz?
lsd. 20. megoldás

## Milyen DCL utasításokat ismersz?
- GRANT
- REVOKE

---

[Vissza](./main.md)

---
