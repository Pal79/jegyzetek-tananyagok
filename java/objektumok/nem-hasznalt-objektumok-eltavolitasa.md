## Nem használt objektumok eltávolítása

> A Java memóriakezeléséről folyamatos a vita szakmai körökben, annyiban viszont szinte mindenki egyet tud érteni, hogy a programozó sok esetben (szinte mindig) elég lazán is bánhat ezzel a kérdéssel, mert a garbage collector (szemétgyűjtő) elintézi a munka oroszlánrészét.

> Az objektumokat szinte határtalan mennyiségben hozhatjuk létre (korlátot csak a rendelkezésre álló memóriánk és a processzorunk teljesítménye szab), de amint azok használata befejeződik, a JRE elintézi, hogy felszabaduljon a memória, vagyis a nem használt objektumok törlődjenek. Ezt nevezik szemétgyűjtésnek.

> Ha már nincs hivatkozás egy objektumra, vagy értéke null objektum, akkor megszüntethető. (Minden hivatkozásnak meg kell szűnnie a törölhetőséghez.)

```
Rectangle rect = new Rectangle(); // létrehozás
rect = null; // megszüntetés
```

#### A garbage collector (szemétgyűjtő)

> A szemétgyűjtő többnyire automatikusan teszi a dolgát és nincs szükség a közbeavatkozásra. Ez egy ciklikus folyamat, amelyben bizonyos időközönként átnézi a objektumokat és a felhasznált memóriát, majd a nem használt (szeméttel teli) memóriarészeket kiüríti.

> Ha egy kódrész sokat szemetel, vagy a következő sok memóriát igényel, akkor manuálisan is meghívhatjuk a programunkból:

```
System.gc()
```

#### Takarítás

> Mielőtt egy objektum végleg kisöprésre kerül, a garbage collector még ad egy lehetőséget neki arra, hogy kitakarítson maga után. Ennek módja a finalize metódus meghívása.
Minden osztálynak van finalize metódusa, amelyet a Java valódi ősosztályától, az Object osztálytól örökölt, viszont ez felülírható (szükség szerint). Ekkor viszont a metódus végén meg kell hívnunk az alábbi függvényt:

```
super.finalize()
```

| [java menü](../java.md) | [README](../../README.md) |
