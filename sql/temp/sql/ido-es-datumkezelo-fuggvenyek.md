## Idő és dátumkezelő függvények

- ADDDATE(expr, days)) , ADDDATE(date, INTERVAL expr unit) vagy DATE_ADD() -> napok hozzáadása egy dátumhoz
<br/>&nbsp;&nbsp;&nbsp;SELECT ADDDATE('2008-01-02', INTERVAL 31 DAY); -> '2008-02-02'
<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_ADD('2008-01-02', INTERVAL 31 DAY); -> '2008-02-02'
<br/>&nbsp;&nbsp;&nbsp;SELECT ADDDATE('2008-01-02', 31); -> '2008-02-02'

- ADDTIME(expr1, expr2) -> a második paramétert hozzáadja az elsőhöz
<br/>&nbsp;&nbsp;&nbsp;SELECT ADDTIME('2007-12-31 23:59:59.999999', '1 1:1:1.000002'); -> '2008-01-02 01:01:01.000001'

- CURDATE() vagy CURRENT_DATE() -> aktuális dátummal tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT CURDATE(); -> '2008-06-13'
<br/>&nbsp;&nbsp;&nbsp;SELECT CURDATE() + 0; -> 20080613

- CURRENT_TIME, CURRENT_TIME([fsp]) -> aktuális idővel tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT CURTIME(); -> '23:50:26'

- DATE(expr) -> a dátumnak vagy időbélyegnek a dátum részével tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT DATE('2003-12-31 01:02:03'); -> '2003-12-31'

- DATEDIFF(expr1, expr2) -> kivonja az első dátumot a másodikból, napokkal tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT DATEDIFF('2007-12-31 23:59:59','2007-12-30'); -> 1
<br/>&nbsp;&nbsp;&nbsp;SELECT DATEDIFF('2010-11-30 23:59:59','2010-12-31');  -31

- DATE_ADD(date, INTERVAL expr unit), DATE_SUB(date,INTERVAL expr unit) -> nap, hónap, év stb. hozzáadás
<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_ADD('2018-05-01',INTERVAL 1 DAY); -> '2018-05-02'
<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_SUB('2018-05-01',INTERVAL 1 YEAR); -> '2017-05-01'
<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_ADD('2020-12-31 23:59:59', INTERVAL 1 SECOND); -> '2021-01-01 00:00:00'

- DATE_FORMAT(date, format) -> formázott dátumkiírás
<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_FORMAT('2009-10-04 22:23:00', '%W %M %Y'); -> 'Sunday October 2009'
<br/>&nbsp;&nbsp;&nbsp;SELECT DATE_FORMAT('2007-10-04 22:23:00', '%H:%i:%s'); -> '22:23:00'

- DAYNAME(date) -> nap neve
<br/>&nbsp;&nbsp;&nbsp;SELECT DAYNAME('2007-02-03'); -> 'Saturday'

- DAYOFMONTH(date) -> a hónap melyik napja
<br/>&nbsp;&nbsp;&nbsp;SELECT DAYOFMONTH('2007-02-03'); -> 3

- DAYOFWEEK(date) -> a hét hányadik napja
<br/>&nbsp;&nbsp;&nbsp;SELECT DAYOFWEEK('2007-02-03'); -> 7

- DAYOFYEAR(date) -> az év hányadik napja
<br/>&nbsp;&nbsp;&nbsp;SELECT DAYOFYEAR('2007-02-03'); -> 34

- HOUR(time) -> időből csak az órát veszi
<br/>&nbsp;&nbsp;&nbsp;SELECT HOUR('10:05:03'); -> 10

- MINUTE(time) -> időből csak a percet veszi
<br/>&nbsp;&nbsp;&nbsp;SELECT MINUTE('2008-02-03 10:05:03'); -> 5

- SECOND(time) -> időből csak mp-et veszi
<br/>&nbsp;&nbsp;&nbsp;SELECT SECOND('10:05:03'); -> 3

- LAST_DAY(date) -> a dátum utolsó napjával tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT LAST_DAY('2003-02-05'); -> '2003-02-28'

- SEC_TO_TIME(seconds) -> mp-ből dátumot állít elő
<br/>&nbsp;&nbsp;&nbsp;SELECT SEC_TO_TIME(2378); -> '00:39:38'

- STR_TO_DATE(str,format) -> szövegből dátumot állít elő
<br/>&nbsp;&nbsp;&nbsp;SELECT STR_TO_DATE('01,5,2013','%d,%m,%Y'); -> '2013-05-01'

- MONTH(date) -> dátum sorszáma 1-12
<br/>&nbsp;&nbsp;&nbsp;SELECT MONTH('2008-02-03'); -> 2

- MONTHNAME(date) -> hónap nevével tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT MONTHNAME('2008-02-03'); -> 'February'

- NOW([fsp]) -> aktuális dátum és idővel tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT NOW(); -> '2007-12-15 23:50:26'

- TIME(expr) -> idővel tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT TIME('2003-12-31 01:02:03'); -> '01:02:03'

- TIMEDIFF(expr1,expr2) -> első kifejezésből kivonja a másodikat
<br/>&nbsp;&nbsp;&nbsp;SELECT TIMEDIFF('2000:01:01 00:00:00', '2000:01:01 00:00:00.000001'); -> '-00:00:00.000001'

- TIMESTAMPDIFF(unit,datetime_expr1,datetime_expr2) -> időbélyeg különbsége
<br/>&nbsp;&nbsp;&nbsp;SELECT TIMESTAMPDIFF(MONTH,'2003-02-01','2003-05-01'); -> 3

- TIME_FORMAT(time,format)
<br/>&nbsp;&nbsp;&nbsp;SELECT TIME_FORMAT('100:00:00', '%H %k %h %I %l'); -> '100 100 04 04 4'

- YEAR(date) -> dátumból az évvel tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT YEAR('1987-01-01'); -> 1987

- WEEKOFYEAR(date) vagy WEEK(date[,mode]) -> 1-53 között
<br/>&nbsp;&nbsp;&nbsp;SELECT WEEKOFYEAR('2008-02-20'); -> 8

- WEEKDAY(date) -> Hétfő 0 index
<br/>&nbsp;&nbsp;&nbsp;SELECT WEEKDAY('2008-02-03 22:23:00'); -> 6

| [Beépített függvények menü](beepitett-fuggvenyek.md) | [SQL menü](../sql.md) |
