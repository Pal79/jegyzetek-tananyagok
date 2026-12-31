## Korrelált allekérdezések

> A beágyazott SELECT önmagában nem értékelhető ki, mert hivatkozik valamely külső SELECT utasításban szereplő attribútumra (kifejezésre). Korrelált vagy más néven kapcsolt alszelekt esetén a külső selectnél kezdődik a kiértékelés, átadja a hivatkozott értéket a belső selectnek, mely előállítja az értékekhez tartozó eredményt. Ezután a belső select által előállított értékkel folytatódik a külső select kiértékelése. Az alszelekt tehát újra, és újra lefut, minden átadott értéknél. Ha a külső és a belső select azonos táblára vonatkozik, akkor az egyik táblát át kell nevezni, hogy a minősített nevek különbözzenek egymástól.

**Alselectek kezelése**: Az alszelektet mindig zárójelek közt kell szerepeltetni. A lekérdezések során minden alszelektet eredményét kezelhetjük táblaként, vagyis bárhol szerepelhet, ahol korábban a táblakifejezés szót láthattuk a szintaktikában.

**Példa**: Kérdezzük le azon gyártók kódját, akiktől rendelt (boltban forgalmazott) termékek átlagára 100Ft-nál nagyobb! (táblaként kezelt alszelekt, from kulcsszó után)

```
SELECT * FROM (select gyarto, avg(beszerar) atlagar FROM cikk group by gyarto ) where atlagar > 100;
```

**Példa**: Kérdezzük le azon cikkek nevét, gyártójának nevét ahol az árrés kisebb a beszerzési ár 30 százalékánál! (táblaként kezelt alszelekt egy összakapcsolásban)

```
SELECT cikknev, gyartok.nev FROM (SELECT * FROM cikk WHERE (eladar- beszerar) < beszerar*0.3) T INNER JOIN gyartok on T.gyarto = gyartok.gyartokod;
```

#### Az allekérdezések további csoportosítási lehetősége:

- Skaláris -> az allekérdezés egy egyszerű értékkel tér vissza (egy oszlop, vagy egy sor), NULL-al tér vissza, ha nincs a lekérdezésnek megfelelő adat
- Nem-skaláris -> 0-val vagy 1-el vagy több sorral tér vissza (ha nincs eredménye a lekérdezésnek, akkor sem NULL-al!!!)

#### Használható operátorok:
1. **[NOT] EXISTS** ->
> Ott használható ahol, a boolean kifejezés értelmezett, csak WHERE feltételnél **használható**.

> Megkeresi azokat az osztályokat, ahol nincs dolgozó:

```
SELECT department_id FROM departments d WHERE NOT EXISTS (SELECT 1
FROM employees e WHERE e.department_id = d.department_id);
```

2. **ANY, ALL, !=ALL**
> ANY -> ha van olyan sor, amivel visszatér a lekérdezés, akkor TRUE
> ALL -> ha a lekérdezés minden sora megfelel a feltételnek, akkor TRUE

3. **IN** -> ugyanaz, mint az ANY<br/>**NOT IN** -> ugyanaz, mint a !=ALL

> Mindkét lekérdezés ugyanaz: megkeresi azokat az osztályokat, ahol nincs dolgozó:

```
SELECT department_id FROM departments d where d.department_id != ALL (SELECT e.department_id FROM employees e);
```

```
SELECT department_id FROM departments d WHERE d.department_id NOT IN (SELECT e.department_id FROM employees e);
```

| [SQL allekérdezések menü](sql-allekerdezesek.md) | [Sql Menü](../sql.md) |
