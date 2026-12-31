## Mi a redundancia?

> Az ismétlődő adatot, amelynek értelmezésével már nem jutunk új információhoz redundáns adatnak nevezzük. Az adatok fölösleges ismétlését redundanciának hívjuk. Az adatbázis-kezelésben a redundancia jelensége káros, hiszen növeli az adatbázis méretét, ráadásul további kezelési nehézségeket, úgynevezett anomáliákat okoz. Az anomáliák lehetetlenné, vagy nehézzé tesznek valamilyen egyszerű rekordkezelő műveletet. Új rekord felvételét nehezíti meg a bővítési anomália. A rekordok törlését a törlési anomália, a rekordokban tárolt mezőértékek átírását a módosítási anomália nehezíti meg.

##### Módosítási anomália
- Abban az esetben, ha egy relációban egy adat módosítása több helyen történő módosítást igényel, akkor módosítási anomáliáról beszélünk.

##### Törlési anomália
- Amennyiben egy adat törlésével másik, hozzá logikailag nem kapcsolódó adatcsoportot is elveszítünk, törlési anomáliáról beszélünk.

##### Beszúrási anomália
- Beszúrási anomáliáról beszélünk abban az esetben, amikor egy adatrekord beszúrása egy másik, hozzá logikailag nem kapcsolódó adatcsoport beszúrását kívánja meg.

| [Alapok Menü](adatbaziskezeles-alapok.md) | [Sql Menü](../sql.md) |
