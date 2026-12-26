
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

## Matematikai függvények

- `ABS(X)`:
   - a paraméter abszolút értékével tér vissza
- `CEIL(X)` vagy `CEILING(x)`:
   - kerekít a legközelebbi egészhez
      - `SELECT CEIL(25.75);` $\rightarrow$ `26`
- `FLOOR(X)`:
   - lefelé kerekít:
      - `SELECT FLOOR(25.75);` $\rightarrow$ `25`
- `ROUND(X)`, `ROUND(X,D)`:
   - valahány tizedesjegyre kerekít:
      - `SELECT ROUND(135.375, 2);` $\rightarrow$ `135.38`
- `TRUNCATE(X,D)`:
   - levágja a végét:
      - `SELECT TRUNCATE(1.999, 1);` $\rightarrow$ `1.9`
      - `SELECT TRUNCATE(1.999,0);` $\rightarrow$ `1`
- `PI()`:
   - pi értékével tér vissza
- `POW(X,Y)` vagy `POWER(X,Y)`:
   - hatványozás
- `SQRT(X)`:
   - gyökvonás
- `RAND([N])`:
   - véletlen törtszámmal tér vissza 0 és 1.0 között (mindkettő benne a tartományban)
   - általános alak: `i <= R < j` $\rightarrow$ `FLOOR(i + RAND() * (j − i))`
      - `SELECT FLOOR(7 + (RAND() * 5));` $\rightarrow$ `7` és `12` közötti véletlen szám (`12`-öt nem tartalmazza)
      - `SELECT FLOOR(RAND()*(10-5+1)+5);` $\rightarrow$ `5` és `10` közötti véletlen szám (mindkettő benne) |

## Idő és dátumkezelő függvények
- `ADDDATE(expr, days)`, `ADDDATE(date, INTERVAL expr unit)` vagy `DATE_ADD()` - napok hozzáadása egy dátumhoz
   - `SELECT ADDDATE('2008-01-02', INTERVAL 31 DAY);` $\rightarrow$ `'2008-02-02'`
   - `SELECT DATE_ADD('2008-01-02', INTERVAL 31 DAY);` $\rightarrow$ `'2008-02-02'`
   - `SELECT ADDDATE('2008-01-02', 31);` $\rightarrow$ `'2008-02-02'`
- `ADDTIME(expr1, expr2)` - a második paramétert hozzáadja az elsőhöz
   - `SELECT ADDTIME('2007-12-31 23:59:59.999999', '1 1:1:1.000002');` $\rightarrow$ `'2008-01-02 01:01:01.000001'`
- `CURDATE()` vagy `CURRENT_DATE()` - aktuális dátummal tér vissza
   - `SELECT CURDATE();` $\rightarrow$ `'2008-06-13'`
   - `SELECT CURDATE() + 0;` $\rightarrow$ `20080613`
- `CURRENT_TIME`, `CURRENT_TIME([fsp])` - aktuális idővel tér vissza
   - `SELECT CURTIME();` $\rightarrow$ `'23:50:26'`
- `DATE(expr)` - a dátumnak vagy időbélyegnek a dátum részével tér vissza
   - `SELECT DATE('2003-12-31 01:02:03');` $\rightarrow$ `'2003-12-31'`
- `DATEDIFF(expr1, expr2)` - kivonja az első dátumot a másodikból, napokkal tér vissza
   - `SELECT DATEDIFF('2007-12-31 23:59:59','2007-12-30');` $\rightarrow$ `1`
   - `SELECT DATEDIFF('2010-11-30 23:59:59','2010-12-31');` $\rightarrow$ `-31`
- `DATE_ADD(date, INTERVAL expr unit)`, `DATE_SUB(date,INTERVAL expr unit)` - nap, hónap, év stb. hozzáadás:
   - `SELECT DATE_ADD('2018-05-01',INTERVAL 1 DAY);` $\rightarrow$ `'2018-05-02'`
   - `SELECT DATE_SUB('2018-05-01',INTERVAL 1 YEAR);` $\rightarrow$ `'2017-05-01'`
   - `SELECT DATE_ADD('2020-12-31 23:59:59', INTERVAL 1 SECOND);` $\rightarrow$ `'2021-01-01 00:00:00'`
- `DATE_FORMAT(date, format)` - formázott dátumkiírás
   - `SELECT DATE_FORMAT('2009-10-04 22:23:00', '%W %M %Y');` $\rightarrow$ `'Sunday October 2009'`
   - `SELECT DATE_FORMAT('2007-10-04 22:23:00', '%H:%i:%s');` $\rightarrow$ `'22:23:00'`
- `DAYNAME(date)` - nap neve:
   - `SELECT DAYNAME('2007-02-03');` $\rightarrow$ `'Saturday'`
- `DAYOFMONTH(date)` - a hónap melyik napja:
   - `SELECT DAYOFMONTH('2007-02-03');` $\rightarrow$ `3`
- `DAYOFWEEK(date)` - a hét hányadik napja:
   - `SELECT DAYOFWEEK('2007-02-03');` $\rightarrow$ `7`
- `DAYOFYEAR(date)` - az év hányadik napja:
   - `SELECT DAYOFYEAR('2007-02-03');` $\rightarrow$ `34`
- `HOUR(time)` - időből csak az órát veszi:
   - `SELECT HOUR('10:05:03');` $\rightarrow$ `10`
- `MINUTE(time)` - időből csak a percet veszi:
   - `SELECT MINUTE('2008-02-03 10:05:03');` $\rightarrow$ `5`
- `SECOND(time)` - időből csak mp-et veszi:
   - `SELECT SECOND('10:05:03');` $\rightarrow$ `3`
- `LAST_DAY(date)` - a dátum utolsó napjával tér vissza:
   - `SELECT LAST_DAY('2003-02-05');` $\rightarrow$ `'2003-02-28'`
- `SEC_TO_TIME(seconds)` - mp-ből dátumot állít elő:
   - `SELECT SEC_TO_TIME(2378);` $\rightarrow$ `'00:39:38'`
- `STR_TO_DATE(str,format)` - szövegből dátumot állít elő:
   - `SELECT STR_TO_DATE('01,5,2013','%d,%m,%Y');` $\rightarrow$ `'2013-05-01'`
- `MONTH(date)` - dátum sorszáma 1-12:
   - `SELECT MONTH('2008-02-03');` $\rightarrow$ `2`
- `MONTHNAME(date)` - hónap nevével tér vissza:
   - `SELECT MONTHNAME('2008-02-03');` $\rightarrow$ `'February'`
- `NOW([fsp])` - aktuális dátum és idővel tér vissza:
   - `SELECT NOW();` $\rightarrow$ `'2007-12-15 23:50:26'`
- `TIME(expr)` - idővel tér vissza:
   - `SELECT TIME('2003-12-31 01:02:03');` $\rightarrow$ `'01:02:03'`
- `TIMEDIFF(expr1,expr2)` - első kifejezésből kivonja a másodikat:
   - `SELECT TIMEDIFF('2000:01:01 00:00:00', '2000:01:01 00:00:00.000001');` $\rightarrow$ `'-00:00:00.000001'`
- `TIMESTAMPDIFF(unit,datetime_expr1,datetime_expr2)` - időbélyeg különbsége:
   - `SELECT TIMESTAMPDIFF(MONTH,'2003-02-01','2003-05-01');` $\rightarrow$ `3`
- `TIME_FORMAT(time,format)`:
   - `SELECT TIME_FORMAT('100:00:00', '%H %k %h %I %l');` $\rightarrow$ `'100 100 04 04 4'`
- `YEAR(date)` - dátumból az évvel tér vissza:
   - `SELECT YEAR('1987-01-01');` $\rightarrow$ `1987`
- `WEEKOFYEAR(date)` vagy `WEEK(date[,mode])` - 1-53 között:
   - `SELECT WEEKOFYEAR('2008-02-20');` $\rightarrow$ `8`
- `WEEKDAY(date)` - Hétfő 0 index:
   - `SELECT WEEKDAY('2008-02-03 22:23:00');` $\rightarrow$ `6`

---

[Vissza](./main.md)

---
