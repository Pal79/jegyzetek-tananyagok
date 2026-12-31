# Táblák összekapcsolása (Kapcsolt lekérdezések)

> Keresztszorzat, vagyis az egyik tábla minden sorához a másik tábla minden sora hozzákapcsolódik:

```
	SELECT * FROM dolgozo, osztaly;
```

> Összekapcsolás az idegen kulcs alapján:

```
	SELECT * FROM dolgozo,osztaly WHERE dolgozo.dolgozik=osztaly.oid;
```

> A WHERE záradékban további szűrés is lehetséges:

```
	SELECT * FROM dolgozo, osztaly WHERE dolgozo.dolgozik=osztaly.oid AND fizetes>70000;
```

| [Táblák összekapcsolása](tablak-osszekapcsolasa.md) | [SQL menü](../sql.md) |
