## Korrelálatlan allekérdezések (egyszerű belső select)

> A SELECT parancson belül további SELECT parancs is szerepelhet. Amennyiben a beágyazott SELECT önmagában is értelmezhető (nem függ a külső SELECT utasítástól), korrelálatlan alszelektről beszélünk. Ebben az esetben a teljese SELECT utasítás kiértékelése során először az alszelekt értékelődik ki és az általa előállított értékkel kerül át a külső SELECT utasításhoz, ami ez után értékelődik ki. Az alszelekt tehát egyetlen egyszer fut le.

> A legtöbbet kereső dolgozó adatai:

```
SELECT * FROM dolgozo WHERE fizetes=(SELECT MAX(fizetes) FROM dolgozo);
```

> Az átlagnál többet keresők neve, fizetése:

```
SELECT nev,fizetes FROM dolgozo WHERE fizetes>( SELECT avg(fizetes) FROM dolgozo);
```

| [SQL allekérdezések menü](sql-allekerdezesek.md) | [Sql Menü](../sql.md) |
