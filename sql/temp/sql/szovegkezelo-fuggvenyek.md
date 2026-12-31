## Szövegkezelő függvények

- CONCAT(str1, str2,...) -> szövegek összefűzése
<br/>&nbsp;&nbsp;&nbsp;SELECT CONCAT('My', 'S', 'QL'); -> 'MySQL'
<br/>&nbsp;&nbsp;&nbsp;SELECT CONCAT('My', NULL, 'QL'); -> NULL: amennyiben egyik NULL az egész NULL

- CONCAT_WS(separator, str1, str2,...) -> szöveg összefűzése határolóval
<br/>&nbsp;&nbsp;&nbsp;SELECT CONCAT_WS(',','First name',NULL,'Last Name');
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -> 'First name,Last Name' -> üres stringeket nem hagy ki, csak NULL értékűeket

- ELT(N,str1, str2, str3,...) -> a string lista N-edik elemével tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT ELT(1, 'Aa', 'Bb', 'Cc', 'Dd'); -> 'Aa'

- FIELD(str, str1, str2, str3,...) -> megkeresi hányadik a listában
<br/>&nbsp;&nbsp;&nbsp;SELECT FIELD('Bb', 'Aa', 'Bb', 'Cc', 'Dd', 'Ff'); -> 2

- FORMAT(X,D[,locale]) -> formázott kiírás
<br/>&nbsp;&nbsp;&nbsp;SELECT FORMAT(12332.1,4); -> '12,332.1000'
<br/>&nbsp;&nbsp;&nbsp;SELECT FORMAT(12332.2,0); -> ’12,332'
<br/>&nbsp;&nbsp;&nbsp;SELECT FORMAT(12332.1,4); -> '12,332.1000'

- INSERT(str, pos, len, newstr) -> szöveggel tér vissza, melyik pozíciótól, milyen hosszan és mit szúrok be
<br/>&nbsp;&nbsp;&nbsp;SELECT INSERT('Quadratic', 3, 4, 'What'); -> 'QuWhattic'

- SUBSTRING vagy SUBSTR() -> részString képzés
<br/>&nbsp;&nbsp;&nbsp;SELECT SUBSTRING('Quadratically',5);  'ratically'
<br/>&nbsp;&nbsp;&nbsp;SELECT SUBSTRING('foobarbar' FROM 4);  'barbar'
<br/>&nbsp;&nbsp;&nbsp;SELECT SUBSTRING('Quadratically',5,6);  'ratica'
<br/>&nbsp;&nbsp;&nbsp;SELECT SUBSTRING('Sakila', -3);  'ila'

- LENGTH(str) -> szöveg hosszával tér vissza
<br/>&nbsp;&nbsp;&nbsp;SELECT LENGTH('text'); -> 4

- LEFT(str,len) -> balról, adott hosszúságú stringgel tér vissza (párja RIGHT)
<br/>&nbsp;&nbsp;&nbsp;SELECT LEFT('foobarbar', 5); -> 'fooba'

- UPPER vagy UCASE() -> a kapott szöveget nagybetűssé alakítja
<br/>&nbsp;&nbsp;&nbsp;SELECT UPPER('foobar'); -> 'FOOBAR'

- LOWER vagy LCASE() -> a kapott szöveget kisbetűssé alakítja
<br/>&nbsp;&nbsp;&nbsp;SELECT LOWER('FOOBAR'); -> 'foobar'

- TRIM([{BOTH | LEADING | TRAILING} [remstr] FROM] str) -> a szöveg elejéről, végéről vagy mindkét helyről kiszedi a megadott karaktert (ha nem adunk meg, akkor a szóközöket szedi ki)
<br/>&nbsp;&nbsp;&nbsp;SELECT TRIM(' bar '); -> 'bar'
<br/>&nbsp;&nbsp;&nbsp;SELECT TRIM(LEADING 'x' FROM 'xxxbarxxx'); -> 'barxxx'
<br/>&nbsp;&nbsp;&nbsp;SELECT TRIM(BOTH 'x' FROM 'xxxbarxxx'); -> 'bar'
<br/>&nbsp;&nbsp;&nbsp;SELECT TRIM(TRAILING 'xyz' FROM 'barxxyz'); -> 'barx'

- RTRIM(str) és LTRIM(str) -> jobbról vagy balról kiszedi a szóközöket
<br/>&nbsp;&nbsp;&nbsp;SELECT RTRIM('barbar'); -> 'barbar'

- LOCATE(substr, str), LOCATE(substr,str,pos) vagy POSITION(substr IN str) -> A szövegben keresi a szövegrész első előfordulását. A 3. paraméterrel megadhatjuk, honnan kezdje a keresést. Amennyiben nem találja 0-al tér vissza.
<br/>&nbsp;&nbsp;&nbsp;SELECT LOCATE('bar', 'foobarbar'); -> 4
<br/>&nbsp;&nbsp;&nbsp;SELECT LOCATE('xbar', 'foobar'); -> 0
<br/>&nbsp;&nbsp;&nbsp;SELECT LOCATE('bar', 'foobarbar', 5); -> 7

- STRCMP(expr1, expr2) -> összehasonlít 2 szöveget
<br/>&nbsp;&nbsp;&nbsp;SELECT STRCMP('text', 'text2'); -> -1
<br/>&nbsp;&nbsp;&nbsp;SELECT STRCMP('text2', 'text'); -> 1
<br/>&nbsp;&nbsp;&nbsp;SELECT STRCMP('text', 'text'); -> 0

- REVERSE(str) -> megfordítja a szöveget
<br/>&nbsp;&nbsp;&nbsp;SELECT REVERSE('abc'); -> 'cba'

- REPLACE(str, from_str, to_str) -> az első paraméterben kapott szövegben minden előfordulását kicseréli a második paraméternek a harmadik paraméterre (szoveg, mit, mire)
<br/>&nbsp;&nbsp;&nbsp;SELECT REPLACE(’ecet', 'c', 's'); -> ’eset’

| [Beépített függvények menü](beepitett-fuggvenyek.md) | [SQL menü](../sql.md) |
