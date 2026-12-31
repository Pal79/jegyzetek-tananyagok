## Matematikai függvények

- ABS(X) -> a paraméter abszolút értékével tér vissza

- CEIL(X) vagy CEILING(x) -> kerekít a legközelebbi egészhez
<br/>&nbsp;&nbsp;&nbsp;SELECT CEIL(25.75); -> 26

- FLOOR(X) -> lefelé kerekít
<br/>&nbsp;&nbsp;&nbsp;SELECT FLOOR(25.75); -> 25

- ROUND(X), ROUND(X,D) -> valahány tizedesjegyre kerekít
<br/>&nbsp;&nbsp;&nbsp;SELECT ROUND(135.375, 2); -> 135.38

- TRUNCATE(X,D) -> levágja a végét
<br/>&nbsp;&nbsp;&nbsp;SELECT TRUNCATE(1.999, 1); -> 1.9
<br/>&nbsp;&nbsp;&nbsp;SELECT TRUNCATE(1.999,0); -> 1

- PI() -> pi értékével tér vissza

- POW(X,Y) vagy POWER(X,Y) -> hatványozás

- SQRT(X) -> gyökvonás

- RAND([N]) -> véletlen törtszámmal tér vissza 0 és 1.0 között (mindkettő benne a tartományban)
<br/>&nbsp;&nbsp;&nbsp;általános alak: i <= R < j -> FLOOR(i + RAND() * (j − i))
<br/>&nbsp;&nbsp;&nbsp;SELECT FLOOR(7 + (RAND() * 5)); -> 7 és 12 közötti véletlen szám (12-öt nem tartalmazza)
<br/>&nbsp;&nbsp;&nbsp;SELECT FLOOR(RAND()*(10-5+1)+5); -> 5 és 10 közötti véletlen szám (mindkettő benne)

| [Beépített függvények menü](beepitett-fuggvenyek.md) | [SQL menü](../sql.md) |
