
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

# Beépített függvények

## Szövegkezelő függvények

- `CONCAT(str1, str2,...)`:
   - szövegek összefűzése
      - `SELECT CONCAT('My', 'S', 'QL');` $\rightarrow$ `'MySQL'`
      - `SELECT CONCAT('My', NULL, 'QL');` $\rightarrow$ `NULL`: amennyiben egyik `NULL` az egész `NULL`
- `CONCAT_WS(separator, str1, str2,...)`:
   - szöveg összefűzése határolóval:
      - `SELECT CONCAT_WS(',','First name',NULL,'Last Name');` $\rightarrow$ `'First name,Last Name'` $\rightarrow$ üres stringeket nem hagy ki, csak `NULL` értékűeket
- `ELT(N,str1, str2, str3,...)`:
   - a string lista N-edik elemével tér vissza:
      - `SELECT ELT(1, 'Aa', 'Bb', 'Cc', 'Dd');` $\rightarrow$ `'Aa'`
- `FIELD(str, str1, str2, str3,...)`:
   - megkeresi hányadik a listában:
      - `SELECT FIELD('Bb', 'Aa', 'Bb', 'Cc', 'Dd', 'Ff');` $\rightarrow$ `2`
- `FORMAT(X,D[,locale])`:
   - formázott kiírás:
      - `SELECT FORMAT(12332.1,4);` $\rightarrow$ `'12,332.1000'`
      - `SELECT FORMAT(12332.2,0);` $\rightarrow$ `’12,332'`
      - `SELECT FORMAT(12332.1,4);` $\rightarrow$ `'12,332.1000'`
- `INSERT(str, pos, len, newstr)`:
   - szöveggel tér vissza, melyik pozíciótól, milyen hosszan és mit szúrok be:
      - `SELECT INSERT('Quadratic', 3, 4, 'What');` $\rightarrow$ `'QuWhattic'`
- `SUBSTRING` vagy `SUBSTR()`:
   - részString képzés:
      - `SELECT SUBSTRING('Quadratically',5);` $\rightarrow$ `'ratically'`
      - `SELECT SUBSTRING('foobarbar' FROM 4);` $\rightarrow$ `'barbar'`
      - `SELECT SUBSTRING('Quadratically',5,6);` $\rightarrow$ `'ratica'`
      - `SELECT SUBSTRING('Sakila', -3);` $\rightarrow$ `'ila'`
- `LENGTH(str)`:
   - szöveg hosszával tér vissza:
      - `SELECT LENGTH('text');` $\rightarrow$ `4`
- `LEFT(str,len)`:
   - balról, adott hosszúságú stringgel tér vissza (párja: `RIGHT`):
      - `SELECT LEFT('foobarbar', 5);` $\rightarrow$ `'fooba'`
- `UPPER` vagy `UCASE()`:
   - a kapott szöveget nagybetűssé alakítja:
      - `SELECT UPPER('foobar');` $\rightarrow$ `'FOOBAR'`
- `LOWER` vagy `LCASE()`:
   - a kapott szöveget kisbetűssé alakítja:
      - `SELECT LOWER('FOOBAR');` $\rightarrow$ `'foobar'`
- `TRIM([{BOTH | LEADING | TRAILING} [remstr] FROM] str)`:
   - a szöveg elejéről, végéről vagy mindkét helyről kiszedi a megadott karaktert (ha nem adunk meg, akkor a szóközöket szedi ki):
      - `SELECT TRIM(' bar ');` $\rightarrow$ `'bar'`
      - `SELECT TRIM(LEADING 'x' FROM 'xxxbarxxx');` $\rightarrow$ `'barxxx'`
      - `SELECT TRIM(BOTH 'x' FROM 'xxxbarxxx');` $\rightarrow$ `'bar'`
      - `SELECT TRIM(TRAILING 'xyz' FROM 'barxxyz');` $\rightarrow$ `'barx'`
- `RTRIM(str)` és `LTRIM(str)`:
   - jobbról vagy balról kiszedi a szóközöket:
      - `SELECT RTRIM('barbar');` $\rightarrow$ `'barbar'`
- `LOCATE(substr, str)`, `LOCATE(substr,str,pos)` vagy `POSITION(substr IN str)`:
   - A szövegben keresi a szövegrész első előfordulását. A 3. paraméterrel megadhatjuk, honnan kezdje a keresést. Amennyiben nem találja 0-al tér vissza:
      - `SELECT LOCATE('bar', 'foobarbar');` $\rightarrow$ `4`
      - `SELECT LOCATE('xbar', 'foobar');` $\rightarrow$ `0`
      - `SELECT LOCATE('bar', 'foobarbar', 5);` $\rightarrow$ `7`
- `STRCMP(expr1, expr2)`:
   - összehasonlít 2 szöveget
      - `SELECT STRCMP('text', 'text2');` $\rightarrow$ `-1`
      - `SELECT STRCMP('text2', 'text');` $\rightarrow$ `1`
      - `SELECT STRCMP('text', 'text');` $\rightarrow$ `0`
- `REVERSE(str)`:
   - megfordítja a szöveget:
      - `SELECT REVERSE('abc');` $\rightarrow$ `'cba'`
- `REPLACE(str, from_str, to_str)`:
   - az első paraméterben kapott szövegben minden előfordulását kicseréli a második paraméternek a harmadik paraméterre (szoveg, mit, mire):
      - `SELECT REPLACE(’ecet', 'c', 's');` $\rightarrow$ `’eset’`

## Matematikai függvények</summary>

---

| Parancs | Leírás |
| :-- | :-- |
| ABS(X) | a paraméter abszolút értékével tér vissza |
| CEIL(X) vagy CEILING(x) | kerekít a legközelebbi egészhez<br/>&nbsp;&nbsp;&nbsp;SELECT CEIL(25.75); -> 26 |
| FLOOR(X) | lefelé kerekít<br/>&nbsp;&nbsp;&nbsp;SELECT FLOOR(25.75); -> 25 |
| ROUND(X), ROUND(X,D) | valahány tizedesjegyre kerekít<br/>&nbsp;&nbsp;&nbsp;SELECT ROUND(135.375, 2); -> 135.38 |
| TRUNCATE(X,D) | levágja a végét<br/>&nbsp;&nbsp;&nbsp;SELECT TRUNCATE(1.999, 1); -> 1.9<br/>&nbsp;&nbsp;&nbsp;SELECT TRUNCATE(1.999,0); -> 1 |
| PI() | pi értékével tér vissza |
| POW(X,Y) vagy POWER(X,Y) | hatványozás |
| SQRT(X) | gyökvonás |
| RAND([N]) | véletlen törtszámmal tér vissza 0 és 1.0 között (mindkettő benne a tartományban)<br/>&nbsp;&nbsp;&nbsp;általános alak: i <= R < j -> FLOOR(i + RAND() * (j − i))<br/>&nbsp;&nbsp;&nbsp;SELECT FLOOR(7 + (RAND() * 5)); -> 7 és 12 közötti véletlen szám (12-öt nem tartalmazza)<br/>&nbsp;&nbsp;&nbsp;SELECT FLOOR(RAND()*(10-5+1)+5); -> 5 és 10 közötti véletlen szám (mindkettő benne) |

</details>

<details>
<summary>Idő és dátumkezelő függvények</summary>

---

| Parancs | Leírás |
| :-- | :-- |
| ADDDATE(expr, days)) , ADDDATE(date, INTERVAL expr unit) vagy DATE_ADD() | napok hozzáadása egy dátumhoz<br/>&nbsp;&nbsp;&nbsp;SELECT ADDDATE('2008-01-02', INTERVAL 31 DAY); -> '2008-02-02'<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_ADD('2008-01-02', INTERVAL 31 DAY); -> '2008-02-02'<br/>&nbsp;&nbsp;&nbsp;SELECT ADDDATE('2008-01-02', 31); -> '2008-02-02' |
| ADDTIME(expr1, expr2) | a második paramétert hozzáadja az elsőhöz<br/>&nbsp;&nbsp;&nbsp;SELECT ADDTIME('2007-12-31 23:59:59.999999', '1 1:1:1.000002'); -> '2008-01-02 01:01:01.000001' |
| CURDATE() vagy CURRENT_DATE() | aktuális dátummal tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT CURDATE(); -> '2008-06-13'<br/>&nbsp;&nbsp;&nbsp;SELECT CURDATE() + 0; -> 20080613 |
| CURRENT_TIME, CURRENT_TIME([fsp]) | aktuális idővel tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT CURTIME(); -> '23:50:26' |
| DATE(expr) | a dátumnak vagy időbélyegnek a dátum részével tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT DATE('2003-12-31 01:02:03'); -> '2003-12-31' |
| DATEDIFF(expr1, expr2) | kivonja az első dátumot a másodikból, napokkal tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT DATEDIFF('2007-12-31 23:59:59','2007-12-30'); -> 1<br/>&nbsp;&nbsp;&nbsp;SELECT DATEDIFF('2010-11-30 23:59:59','2010-12-31');  -31 |
| DATE_ADD(date, INTERVAL expr unit), DATE_SUB(date,INTERVAL expr unit) | nap, hónap, év stb. hozzáadás<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_ADD('2018-05-01',INTERVAL 1 DAY); -> '2018-05-02'<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_SUB('2018-05-01',INTERVAL 1 YEAR); -> '2017-05-01'<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_ADD('2020-12-31 23:59:59', INTERVAL 1 SECOND); -> '2021-01-01 00:00:00' |
| DATE_FORMAT(date, format) | formázott dátumkiírás<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_FORMAT('2009-10-04 22:23:00', '%W %M %Y'); -> 'Sunday October 2009'<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_FORMAT('2007-10-04 22:23:00', '%H:%i:%s'); -> '22:23:00' |
| DAYNAME(date) | nap neve<br/>&nbsp;&nbsp;&nbsp;SELECT DAYNAME('2007-02-03'); -> 'Saturday' |
| DAYOFMONTH(date) | a hónap melyik napja<br/>&nbsp;&nbsp;&nbsp;SELECT DAYOFMONTH('2007-02-03'); -> 3 |
| DAYOFWEEK(date) | a hét hányadik napja<br/>&nbsp;&nbsp;&nbsp;SELECT DAYOFWEEK('2007-02-03'); -> 7 |
| DAYOFYEAR(date) | az év hányadik napja<br/>&nbsp;&nbsp;&nbsp;SELECT DAYOFYEAR('2007-02-03'); -> 34 |
| HOUR(time) | időből csak az órát veszi<br/>&nbsp;&nbsp;&nbsp;SELECT HOUR('10:05:03'); -> 10 |
| MINUTE(time) | időből csak a percet veszi<br/>&nbsp;&nbsp;&nbsp;SELECT MINUTE('2008-02-03 10:05:03'); -> 5 |
| SECOND(time) | időből csak mp-et veszi<br/>&nbsp;&nbsp;&nbsp;SELECT SECOND('10:05:03'); -> 3 |
| LAST_DAY(date) | a dátum utolsó napjával tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT LAST_DAY('2003-02-05'); -> '2003-02-28' |
| SEC_TO_TIME(seconds) | mp-ből dátumot állít elő<br/>&nbsp;&nbsp;&nbsp;SELECT SEC_TO_TIME(2378); -> '00:39:38' |
| STR_TO_DATE(str,format) | szövegből dátumot állít elő<br/>&nbsp;&nbsp;&nbsp;SELECT STR_TO_DATE('01,5,2013','%d,%m,%Y'); -> '2013-05-01' |
| MONTH(date) | dátum sorszáma 1-12<br/>&nbsp;&nbsp;&nbsp;SELECT MONTH('2008-02-03'); -> 2 |
| MONTHNAME(date) -> hónap nevével tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT MONTHNAME('2008-02-03'); -> 'February' |
| NOW([fsp]) | aktuális dátum és idővel tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT NOW(); -> '2007-12-15 23:50:26' |
| TIME(expr) | idővel tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT TIME('2003-12-31 01:02:03'); -> '01:02:03' |
| TIMEDIFF(expr1,expr2) | első kifejezésből kivonja a másodikat<br/>&nbsp;&nbsp;&nbsp;SELECT TIMEDIFF('2000:01:01 00:00:00', '2000:01:01 00:00:00.000001'); -> '-00:00:00.000001' |
| TIMESTAMPDIFF(unit,datetime_expr1,datetime_expr2) | időbélyeg különbsége<br/>&nbsp;&nbsp;&nbsp;SELECT TIMESTAMPDIFF(MONTH,'2003-02-01','2003-05-01'); -> 3 |
| TIME_FORMAT(time,format) | <br/>&nbsp;&nbsp;&nbsp;SELECT TIME_FORMAT('100:00:00', '%H %k %h %I %l'); -> '100 100 04 04 4' |
| YEAR(date) | dátumból az évvel tér vissza<br/>&nbsp;&nbsp;&nbsp;SELECT YEAR('1987-01-01'); -> 1987 |
| WEEKOFYEAR(date) vagy WEEK(date[,mode]) | 1-53 között<br/>&nbsp;&nbsp;&nbsp;SELECT WEEKOFYEAR('2008-02-20'); -> 8 |
| WEEKDAY(date) | Hétfő 0 index<br/>&nbsp;&nbsp;&nbsp;SELECT WEEKDAY('2008-02-03 22:23:00'); -> 6 |

</details>

---

[Vissza](./main.md)

---
