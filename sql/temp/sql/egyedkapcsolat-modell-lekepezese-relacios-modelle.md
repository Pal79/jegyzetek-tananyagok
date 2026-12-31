# Egyedkapcsolat modell leképezése relációs modellé

> A tervezés negyedik fázisában a kész EK modellt leképezzük az általunk kiválasztott logikai modellé. A leképezés egyszerű szabályok alkalmazásával megoldható.
> Mivel napjainkban túlnyomó részt relációs adatbázis-kezelő rendszereket használunk a továbbiakban a relációs modell leképzési szabályait ismerjük meg.

#### Egyedtípus leképezése

![sql-017.png](../../.pictures/sql-017.png)

> &nbsp;&nbsp;&nbsp;Relációs modell:
> &nbsp;&nbsp;&nbsp;HALLGATÓ(neptunkód, név, település, utca_hsz, évfolyam)

> **A szabály**: Minden egyes egyedtípusnak (a gyenge egyed kivételével) relációt feleltetünk meg, amelynek mezői az egyes egyedek attribútumai lesznek. A kulcsattribútum alkotja a reláció elsődleges kulcsát. Az összetett attribútumot részeire kell bontani.

#### A gyenge egyedtípus leképezése

> EK modell:

![sql-018.png](../../.pictures/sql-018.png)


> Relációs modell:

![sql-019.png](../../.pictures/sql-019.png)

> **A szabály**: A gyenge egyedtípusnak olyan relációt feleltetünk meg, amelynek elsődleges kulcsa az azonosító (szülő) egyedből képzett reláció elsődleges kulcsából és a gyenge egyed parciális kulcsából (ha van) áll.

#### 1-1 kapcsolat leképzése ha mindkét egyedtípus részvétele teljes

> EK modell:

![sql-020.png](../../.pictures/sql-020.png)

> Relációs modell:

```
HÁZASTÁRSAK(férj_igsz, férj_név, férj_szülidő, fel_igsz, fel_név, fel_szülidő)
```

> A szabály: 1-1 kapcsolat és mindkét oldal teljes részvétele esetén a két egyedtípusnak egy közös relációt feleltetünk meg, amelyben mindkét egyedtípus attribútumai szerepelnek. A reláció elsődleges kulcsa tetszőlegesen választva az egyik egyedtípus kulcsattribútuma lesz.

#### 1-1 kapcsolat leképzése ha az egyik egyedtípus részvétele teljes, a másiké részleges

> EK modell:

![sql-021.png](../../.pictures/sql-021.png)

> Relációs modell:

![sql-022.png](../../.pictures/sql-022.png)

> A szabály: 1-1 kapcsolat és az egyik oldal teljes, a másik részleges részvétele esetén mindkét egyedtípusnak egy-egy relációt feleltetünk meg, amelyek egyenként tartalmazzák az egyedtípusok attribútumait, illetve a teljes oldali relációt kiegészítjük a részleges oldal elsődleges kulcsával, mint idegen kulccsal. A relációk elsődleges kulcsa a megfelelő egyedtípus kulcsattribútuma lesz.

#### 1-1 kapcsolat leképzése mindkét egyedtípus részleges részvétele esetén

> EK modell:

![sql-023.png](../../.pictures/sql-023.png)

> Relációs modell:

![sql-024.png](../../.pictures/sql-024.png)

> A szabály: 1-1 kapcsolat és mindkét oldal részleges részvétele esetén mindkét egyedtípusnak egy-egy relációt feleltetünk meg, amelyek egyenként tartalmazzák az egyedtípusok attribútumait. A relációk elsődleges kulcsa a megfelelő egyedtípus kulcsattribútuma lesz.
> A kapcsolatból egy külön relációt hozunk létre, amely a két egyedreláció elsődleges kulcsát tartalmazza, amelyek egyenként idegen kulcsok, közülük az egyiket tetszőlegesen kiválasztjuk a reláció elsődleges kulcsának. Ha a kapcsolatnak vannak attribútumai, akkor azok is a kapcsoló relációba kerülnek.

#### 1-N kapcsolat leképzése teljes részvételű N oldal esetén

> Az EK modell:

![sql-025.png](../../.pictures/sql-025.png)

> Relációs modell:

![sql-026.png](../../.pictures/sql-026.png)

> A szabály: Mindkét egyedtípusnak külön relációt hozunk létre, melyek kulcsai a kulcsattríbutumok lesznek. Az N-oldali relációt kiegészítjük az 1-oldal elsődleges kulcsával, mint idegen kulccsal. Ha a kapcsolatnak vannak attribútumai, azok az N-oldali relációba kerülnek.

#### 1-N kapcsolat leképzése részleges részvételű N oldal esetén

> Az EK modell:

![sql-027.png](../../.pictures/sql-027.png)

> Relációs modell:

![sql-028.png](../../.pictures/sql-028.png)

> **A szabály**: Mindkét egyedtípusnak külön relációt hozunk létre, melyek kulcsai a kulcsattríbutumok lesznek. A kapcsolatnak külön relációt hozunk létre, amely tartalmazza a kapcsolat attribútumait és a két egyedreláció elsődleges kulcsát, mint idegen kulcsokat. A kapcsolóreláció kulcsa az N-oldal elsődleges kulcsa lesz.

#### M-N kapcsolat leképzése

> Az EK modell:

![sql-029.png](../../.pictures/sql-029.png)

> Relációs modell:

![sql-030.png](../../.pictures/sql-030.png)

> A **szabály**: Az egyedek számára külön-külön relációt feleltetünk meg az egyedtípusok attribútumaival. A kapcsolatnak külön relációt hozunk létre, amely a kapcsolat attribútumait és az egyedrelációk elsődleges kulcsait tartalmazza, melyek a reláció összetett elsődleges kulcsát képezik, illetve egyenként idegen kulcsok is, amelyek segítségével hivatkozhatunk az egyedrelációk rekordjaira.

#### Többágú M-N kapcsolat leképzése

> Az EK modell:

![sql-031.png](../../.pictures/sql-031.png)

> Relációs modell:

![sql-032.png](../../.pictures/sql-032.png)

> A **szabály**: Megegyezik a kétágú M-N kapcsolat leképzésével.

#### Többértékű attribútum leképzése

> Az EK modell:

![sql-033.png](../../.pictures/sql-033.png)

> Relációs modell:

![sql-034.png](../../.pictures/sql-034.png)

> A **szabály**: A többértékű attribútumot kihagyjuk az egyedrelációból és új relációt hozunk létre a számára, amely tartalmazza az egyedreláció elsődleges kulcsát és a többértékű attribútumot, mint a reláció összetett elsődleges kulcsát, ahol az egyedreláció elsődleges kulcsa egyben idegen kulcs is.

#### Rekurzív 1-N kapcsolat leképzése

> Az EK modell:

![sql-035.png](../../.pictures/sql-035.png)

> Relációs modell:

![sql-036.png](../../.pictures/sql-036.png)

> A **szabály**: Az egyedtípusból kapott relációt kiegészítjük a reláció elsődleges kulcsának megfelelő, de attól eltérő nevű idegen kulccsal, ami a reláció elsődleges kulcsára mutat.

#### Rekurzív M-N kapcsolat leképzése

> Az EK modell:

![sql-037.png](../../.pictures/sql-037.png)

> Relációs modell:

![sql-038.png](../../.pictures/sql-038.png)

> A **szabály**: A kapcsolatból is relációt hozunk létre a kapcsolat attribútumaival, illetve a résztvevő relációból származó elsődleges kulcsokból összerakott összetett kulccsal. A kulcs összetevői idegen kulcsok is, melyek a résztvevő reláció elsődleges kulcsára mutatnak.

| [EK modell menü](ek-modell.md) | [SQL menü](../sql.md) |
