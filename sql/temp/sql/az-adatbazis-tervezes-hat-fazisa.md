# Az adatbázis tervezés hat fázisa

> A jó adatbázis alapfeltétele a megfelelő tervezési munka. A tervezés lépéseit hat különböző fázisba sorolhatjuk. Ezek közül az első kettő jelenti a munka jelentősebb részét, erre kell igen nagy hangsúlyt fektetni. Az ezt követő fázisok már gördülékenyebben kezelhetők, hiszen ekkora már kiderült, hogy mi a feladat, így különböző ismert szabályok és utasítások alkalmazásával eljutunk a kész adatbázisig.

1. fázis: A tárolási igények összegyűjtése.<br/>&nbsp;&nbsp;&nbsp;Meg kell vizsgálnunk a konkrét feladatot, meg kell tudni, hogy mi az amit tárolni kell, a tárolandó adatok milyen csoportokba sorolhatók, a csoportok milyen kapcsolatban állnak egymással. Ez elsősorban a leendő felhasználókkal való kommunikációt jelenti, tőlük kell megtudni a feladat lehető legrészletesebb megfogalmazását. Ez a fázis a tervezés legfontosabb és legmunkaigényesebb eleme, igen nagy körültekintéssel kell eljárni, hogy az általunk készítendő modell jól fedje a valóságot.

2. fázis: A magas szintű modell (koncepcionális séma) elkészítése<br/>&nbsp;&nbsp;&nbsp;A tervezés első fázisában összegyűjtött információk alapján a tárolandó adatokat csoportosítjuk, feltárjuk a csoportok közötti kapcsolatokat és elkészítjük a feladat egyedkapcsolat (vagy kiterjesztett egyedkapcsolat) modelljét. A kész modellel visszatérünk a felhasználókhoz és még egyszer átbeszéljük a feladatot. A modell igen közérthető, így a szakmában nem járatos felhasználók is könnyen megértik, és az esetleges hibát vagy hiányosságot könnyen felfedezik. Ha kell a modellt módosítjuk, és csak akkor lépünk a következő fázisra, ha az már elérte végleges formáját.

3. fázis: Az adatbázis-kezelő rendszer típusának kiválasztása<br/>&nbsp;&nbsp;&nbsp;Eldöntjük, hogy milyen típusú adatbázis-kezelő rendszert választunk. Ez lehet hierarchikus, hálós vagy relációs. Napjainkban túlnyomó többségében relációs rendszereket használunk.

4. fázis: A magas szintű modell leképezése alacsony szintű (logikai) modellé<br/>&nbsp;&nbsp;&nbsp;Egyszerű leképezési szabályok alkalmazásával átalakítjuk a magas szintű modellt az előző fázisban kiválasztott alacsony szintű modellé.

5. fázis: Fizikai tervezés<br/>&nbsp;&nbsp;&nbsp;A konkrét adatbázis-kezelő rendszer ismeretében megtervezzük a tárolás és hozzáférés konkrét fizikai megoldásait. Mindez nagyban függ a használt rendszer lehetőségeitől. A tárolásnál általában beállítható a rekordok fizikai rendezettsége valamely mező (általában az elsődleges kulcs) szerint. A tárolási mód megválasztásánál arra törekszünk, hogy az adatbázissal kapcsolatos műveleteket minél kevesebb háttértár használattal meg tudjuk valósítani. Az adatokhoz való hozzáférés lehet egyszerű, vagy történhet valamilyen indexállomány segítségével. Az indexelés gyorsítja a lekérdezéseket, de lassítja az adatmanipulációs műveleteket, emiatt gondosan meg kell tervezni, hogy melyik mezők szerint érdemes indexelni.

6. fázis: Megvalósítás<br/>&nbsp;&nbsp;&nbsp;A konkrét adatbázis-kezelő rendszerben létrehozzuk az adatbázist.

| [EK modell menü](ek-modell.md) | [SQL menü](../sql.md) |
