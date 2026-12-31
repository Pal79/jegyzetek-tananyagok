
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

# Táblák összekapcsolása

## Táblák összekapcsolása (Kapcsolt lekérdezések)
Keresztszorzat, vagyis az egyik tábla minden sorához a másik tábla minden sora hozzákapcsolódik:

```sql
SELECT * FROM dolgozo, osztaly;
```

Összekapcsolás az idegen kulcs alapján:

```sql
SELECT * FROM dolgozo,osztaly WHERE dolgozo.dolgozik=osztaly.oid;
```

A WHERE záradékban további szűrés is lehetséges:

```sql
SELECT * FROM dolgozo, osztaly WHERE dolgozo.dolgozik=osztaly.oid AND fizetes>70000;
```

## INNER JOIN (belső összekapcsolás)
Eredménye azonos az előző összekapcsolási módszerrel.

Keresztszorzat (1-1 összekapcsolás):

```sql
SELECT * FROM dolgozo JOIN osztaly ON 1=1;
```

Kapcsolómező (idegen kulcs) alapján:

```sql
SELECT * FROM dolgozo JOIN osztaly ON dolgozo.dolgozik=osztaly.oid;
SELECT * FROM dolgozo JOIN osztaly ON dolgozo.dolgozik=osztaly.oid WHERE fizetes>70000;
```

## OUTER JOIN (külső összekapcsolás)
Az összekapcsolás eredményében azok a rekordok is részt vesznek, amelyeknek nincs párjuk a másik táblában.

A baloldali tábla minden rekordja megjelenik az eredményben:

```sql
SELECT * FROM dolgozo LEFT OUTER JOIN osztaly ON dolgozo.dolgozik = osztaly.oid;
```

A jobboldali tábla minden rekordja megjelenik az eredményben:

```sql
SELECT * FROM dolgozo RIGHT OUTER JOIN osztaly ON dolgozo.dolgozik = osztaly.oid;
```

A mindkét tábla minden rekordja megjelenik az eredményben:

```sql
SELECT * FROM dolgozo FULL OUTER JOIN osztaly ON dolgozo.dolgozik = osztaly.oid;
```

## SQL JOINS

![sql-008.png](../pictures/sql/sql-008.png)

---

[Vissza](./main.md)

---
