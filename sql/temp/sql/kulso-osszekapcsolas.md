# OUTER JOIN (külső összekapcsolás)

> Az összekapcsolás eredményében azok a rekordok is részt vesznek, amelyeknek nincs párjuk a másik táblában.

> A baloldali tábla minden rekordja megjelenik az eredményben:

```
	SELECT * FROM dolgozo LEFT OUTER JOIN osztaly ON dolgozo.dolgozik = osztaly.oid;
```

> A jobboldali tábla minden rekordja megjelenik az eredményben:

```
	SELECT * FROM dolgozo RIGHT OUTER JOIN osztaly ON dolgozo.dolgozik = osztaly.oid;
```

> A mindkét tábla minden rekordja megjelenik az eredményben:

```
	SELECT * FROM dolgozo FULL OUTER JOIN osztaly ON dolgozo.dolgozik = osztaly.oid;
```

| [Táblák összekapcsolása](tablak-osszekapcsolasa.md) | [SQL menü](../sql.md) |
