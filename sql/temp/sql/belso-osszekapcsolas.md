# INNER JOIN (belső összekapcsolás)

> Eredménye azonos az előző összekapcsolási módszerrel.

>Keresztszorzat (1-1 összekapcsolás):

```
	SELECT * FROM dolgozo JOIN osztaly ON 1=1;
```

> Kapcsolómező (idegen kulcs) alapján:

```
	SELECT * FROM dolgozo JOIN osztaly ON dolgozo.dolgozik=osztaly.oid;
	SELECT * FROM dolgozo JOIN osztaly ON dolgozo.dolgozik=osztaly.oid WHERE fizetes>70000;
```

| [Táblák összekapcsolása](tablak-osszekapcsolasa.md) | [SQL menü](../sql.md) |
