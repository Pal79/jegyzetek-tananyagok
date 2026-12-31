## Mi a normalizálás?

> A normalizálás folyamata során az adatbázisból kiküszöböljük a különféle anomáliákat, a redundanciát (adattöbbszörözést), így csökken az adatbázisfájl mérete, és az adatbázis tartalma logikailag áttekinthetőbb lesz.
> A tervezés során olyan adatstruktúrákat alakítsunk ki, amelyek segítik a hatékony adatkezelést. Fontos hogy egy-egy táblába csak a valóban logikailag összetartozó adatok kerüljenek, és hogy minél kevesebb ismétlődés legyen az adatok között. A relációs modellben külön eljárást fejlesztettek ki arra vonatkozóan, hogy az adatok megfelelő strukturálását, a redundancia csökkentését elősegítsék. Ez a normalizálás folyamata.

##### Első normálforma 1NF:
> Egy R relációról azt mondjuk, hogy első normálformában (1NF-ben) van, ha minden sorában
pontosan egy tulajdonság áll.

> Ha kiinduláskor a tárolandó adatok között szerepel többértékű mező az egyes rekordokban, pl. egy tantárgyhoz több oktató, akkor az első lépés, hogy annyi rekordot vegyünk fel, ahány lehetséges értéksorozat előállhat. Ez már 1NF-ben lesz.

> Azt mondjuk, hogy egy reláció első normálformában (1NF) van, ha a relációban minden érték elemi, vagyis a reláció nem tartalmaz adatcsoportot.

##### Funkcionális függés
> Adatok között akkor áll fenn funkcionális függőség, ha egy vagy több adat konkrét értékéből más adatok egyértelműen következnek.

##### Második normál forma
> Egy relációt második normálformájúnak (2NF) szokás nevezni, ha első normálformájú, és egyetlen másodlagos attribútuma sem függ egyetlen kulcsának valódi részhalmazától. Ha tehát a reláció kulcsa egyetlen mező (vagyis attribútum), a reláció automatikusan 2NF-ben is van. Ha a kulcs összetett, akkor a kulcs semmilyen része nem képes a reláció nem-kulcs mezőinek értékét egyértelműen meghatározni.

##### Tranzitív függés
> Egy A – C funkcionális függést tranzitív függésnek nevezünk, ha létezik olyan B attribútum halmaz, hogy A - B továbbá B - C.

##### Harmadik normál forma
> Egy R reláció harmadik normálformában van, ha második normálformájú és egyetlen másodlagos (nem-kulcs) attribútuma sem függ tranzitíven a kulcstól.

##### Harmadik normál forma másképpen
> Egy R reláció harmadik normálformában van, ha második normálformájú és a másodlagos (nem-kulcs) attribútumok között nincsen funkcionális függés. Boyce/Codd normál forma (BCNF) A normál formákat olyan relációkra is lehet alkalmazni, ahol több kulcs van. A normál formák definíciója alkalmazható a több kulccsal rendelkező relációkra is. Ebben az esetben minden attribútum, amely valamely kulcsnak a része, elsődleges attribútum, de ez az attribútum függhet egy másik, ezt nem tartalmazó kulcs részétől. Ha ez a helyzet fennáll, redundanciát tartalmaz a reláció. Ennek a felismerése vezetett a harmadik normál forma egy szigorúbb meghatározásához, az úgynevezett Boyce/Codd normál formához. Minden elsődleges attribútum teljes funkcionális függőségben van azokkal a kulcsokkal, amelyeknek nem része.

> (Megjegyzés: 4NF és 5NF-t csak speciális esetekben szükséges alkalmazni, általában elég a 3NF)

| [Alapok Menü](adatbaziskezeles-alapok.md) | [Sql Menü](../sql.md) |
