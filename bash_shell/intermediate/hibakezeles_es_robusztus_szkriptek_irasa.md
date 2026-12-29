
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](../main.md)

---

# Hibakezelés és Robusztus Szkriptek Írása

A shell szkriptek néha trükkösek lehetnek, mert alapértelmezés szerint nem állnak le azonnal, ha egy parancs hibát ad vissza. Ez néha hasznos, de gyakran váratlan eredményekhez vezethet. Nézzünk meg néhány kulcsfontosságú technikát a hibakezelésre.

## Kilépési státusz ($?) és Hibajelzés

- Ahogy korábban említettük, minden parancs és függvény futása után egy kilépési státuszt (exit status) ad vissza.
    - 0: A parancs sikeresen futott le.
    - Bármilyen más szám (1-255 között): Hiba történt. A konkrét szám a hiba típusára utalhat, a parancstól függően.
- Ezt a $? speciális változóval érheted el. Ezt felhasználva tudsz if feltételeket írni a parancsok sikerességének ellenőrzésére.

Példa:

```bash
#!/bin/bash

# Próbáljuk meg lemásolni egy nem létező fájlt
cp nem_letezo_fajl.txt uj_helyre/
if [[ "$?" -ne 0 ]]; then # Ha a cp parancs nem 0-t adott vissza (azaz hibát jelzett)
    echo "Hiba: A fájl másolása sikertelen volt." >&2
    exit 1 # Kilépés hibakóddal
fi

echo "A fájl másolása sikeres volt (ezt nem látod, ha hiba van)."
exit 0 # Kilépés sikerrel

    exit N: Ezzel a paranccsal tudod a szkriptet leállítani, és egy N kilépési státuszt visszaadni. Fontos, hogy ha a szkript sikeresen lefutott, exit 0-val lépjen ki. Ha hiba történt, exit valamilyen nem nulla értékkel.
    >&2: Emlékszel még rá? A hibaüzenetet a standard hiba kimenetre küldi, ami a jó gyakorlat.
```

## set -e (Exit on Error)

- Ez a leggyakoribb és talán a legfontosabb módja a hibakezelésnek egy bash szkriptben. A szkript elejére írva:

```bash
set -e
```

- Ez azt jelenti: "Ha bármelyik parancs hibával tér vissza (nem nulla kilépési státusszal), azonnal állítsa le a szkriptet."
- Ez drámaian növeli a szkriptek robusztusságát, mert megakadályozza, hogy hibás állapotban tovább fusson a kód, potenciálisan nagyobb problémákat okozva.

Példa set -e-vel:

```bash
#!/bin/bash
set -e # Ha valami elromlik, azonnal állj le!

echo "Szkript indítása..."

mkdir ideiglenes_konyvtar
echo "Ideiglenes könyvtár létrehozva."

cp nem_letezo_fajl.txt ideiglenes_konyvtar/ # Ez hibát fog dobni!
echo "Ez a sor soha nem fog megjelenni, ha a cp hibázott."

rmdir ideiglenes_konyvtar # Ez sem fog lefutni, ha a cp hibázott
echo "Szkript befejezve."
```

- Futtasd le ezt a szkriptet, és látni fogod, hogy a cp hibája után azonnal leáll, és a későbbi echo vagy rmdir parancsok már nem futnak le.

## set -u (Treat Unset Variables as Error)

```bash
set -u
```

- Ez a beállítás azt mondja a shellnek: "Ha egy nem definiált változót próbálsz használni, az hibának számít, és állítsd le a szkriptet."
- Ez segít elkapni a gépelési hibákat vagy a logikai hibákat, ahol egy változó értéke nem került beállításra.

Példa set -u-val:

```bash
#!/bin/bash
set -u # Hibát jelez, ha nem definiált változót használsz

nev="Péter"
echo "Hello, $nev"

# echo "Hello, $ismeretlen_valtozo" # Ez hibát fog dobni, mert a változó nincs definiálva!
```

Próbáld ki ezt a szkriptet set -u nélkül és azzal. Látni fogod a különbséget.

## set -x (Debug Mode)

```bash
set -x
```

- Ez a beállítás nem hibakezelésre, hanem hibakeresésre (debugging) szolgál. Amikor bekapcsolod, a shell minden egyes parancsot kiír a standard hiba kimenetre, mielőtt végrehajtaná azt. Ez rendkívül hasznos, ha meg akarod érteni, pontosan mi történik a szkriptben, vagy hol tér el a várt viselkedéstől.

Példa set -x-el:

```bash
#!/bin/bash
set -x # Minden parancsot kiír, mielőtt végrehajtaná

echo "Szkript indítása..."
VAR="érték"
echo "A változó: $VAR"

if [[ -f "non_existent.txt" ]]; then
    echo "Fájl létezik."
else
    echo "Fájl nem létezik."
fi

echo "Szkript vége."
```

- Futtasd ezt a szkriptet, és figyeld meg a kimenetet. Látni fogod, hogy minden egyes parancsot megismétel a shell a + jellel.

- Tipp: Ezeket a set opciókat gyakran együtt használják a robusztus szkriptek elején:

```bash
#!/bin/bash
set -euo pipefail # A "pipefail" opciót lásd lentebb

    set -eu: A leggyakoribb kombináció.
    set -eux: Hibakereséskor.
```

## Hibakeresés a Szkript Futtatásakor (bash -x)
- A set -x parancs bekapcsolása helyett futtathatod a szkriptet is debug módban közvetlenül a bash paranccsal:

```bash
bash -x my_script.sh
```

- Ez a megközelítés gyakran jobb, mert nem kell módosítanod magát a szkriptet.

## Hibakezelés trap paranccsal (Haladóbb)
- A trap parancs lehetővé teszi, hogy a szkript reagáljon bizonyos eseményekre, például megszakításra (Ctrl+C) vagy a szkript befejezésére. Ez különösen hasznos tisztítási feladatokhoz (cleanup), pl. ideiglenes fájlok törléséhez.

```bash
#!/bin/bash

# Függvény, ami lefut, ha a szkript kilép
function cleanup() {
    echo "Szkript befejeződött vagy megszakadt. Takarítás..."
    rm -rf /tmp/my_temp_dir_$$ # Töröljük az ideiglenes könyvtárat
}

# A TRAP beállítása: ha EXIT (kilépés) vagy INT (Ctrl+C megszakítás) történik, futtasd a cleanup függvényt
trap cleanup EXIT
trap cleanup INT

echo "Szkript indítása. Létrehozok egy ideiglenes könyvtárat..."
mkdir /tmp/my_temp_dir_$$ # $$ a szkript PID-je, így egyedi a könyvtár neve
echo "Ideiglenes könyvtár: /tmp/my_temp_dir_$$"

# Simulate some work
sleep 10 # Vár 10 másodpercet. Próbáld meg Ctrl+C-vel megszakítani közben!

echo "Munka befejezve."

    trap cleanup EXIT: Ha a szkript bármilyen módon kilép (normális befejezés, hiba miatti leállás, exit parancs), a cleanup függvény lefut.
    trap cleanup INT: Ha a szkriptet a felhasználó megszakítja (Ctrl+C), a cleanup függvény lefut.
```

## set -o pipefail
- Ez az opció megakadályozza, hogy a pipe-ok (`|`) lánca akkor is sikeresnek tűnjön, ha valamelyik közbülső parancs hibával tért vissza. Normális esetben, ha parancs1 `|` parancs2 van, és a parancs1 hibázik, de a parancs2 sikeresen lefut, a pipe kilépési státusza 0 (sikeres) lesz. A `set -o` pipefail esetén a pipe kilépési státusza az első hibázó parancs kilépési státusza lesz.

```bash
#!/bin/bash
set -euo pipefail # Mindig használjuk együtt!

echo "Ez egy teszt." | grep "nem_létező_szöveg" # A grep hibát jelez, mert nem találja
echo "Ez a sor nem fog lefutni a pipefail miatt, ha a grep hibázott."
```

## Gyakorlati Feladatok
- robust_copy.sh:
    - Készíts egy szkriptet, ami fájlokat másol.
    - A szkript elején használd a set -euo pipefail beállításokat.
    - A szkript fogadjon két parancssori argumentumot: forrás és cél.
    - Ellenőrizze:
        - Hogy pontosan 2 argumentumot kapott-e. Ha nem, írjon ki súgó üzenetet a >&2-re, és lépjen ki hibával.
        - Hogy a forrás fájl létezik-e és olvasható-e. Ha nem, írjon ki hibaüzenetet és lépjen ki hibával.
        - Hogy a cél útvonal könyvtár-e, és írható-e. Ha nem, írjon ki hibaüzenetet és lépjen ki hibával.
    - Végül próbálja meg lemásolni a forrás fájlt a cél könyvtárba. Ha a másolás sikertelen (pl. írási jog hiánya), akkor a set -e miatt a szkript automatikusan leáll.
    - Próbáld ki a szkriptet különböző esetekben: érvényes, nem létező forrás, nem írható célkönyvtár, kevés argumentum.
- temp_file_processor.sh:
    - Írj egy szkriptet, ami létrehoz egy ideiglenes fájlt (/tmp/my_temp_file_$$).
    - Írjon bele néhány sort (pl. echo "Sor 1" >> /tmp/my_temp_file_$$).
    - Állítson be egy trap függvényt, ami a szkript kilépésekor (EXIT vagy INT) törli ezt az ideiglenes fájlt.
    - Szimulálj valamilyen munkát (sleep 5).
    - Próbáld meg megszakítani a szkriptet Ctrl+C-vel, és ellenőrizd, hogy az ideiglenes fájl törlődött-e.

---

[Vissza](../main.md)

---
