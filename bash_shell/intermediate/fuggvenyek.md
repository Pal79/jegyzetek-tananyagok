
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

# Függvények (Functions) a Bashben
A függvények olyan kódrészletek, amiket egy névvel azonosíthatsz, és amiket a szkriptedben (vagy más szkriptekből) többször is meghívhatsz. Gondolj rájuk úgy, mint mini szkriptekre a szkripteden belül.

## Miért használjunk függvényeket?
- Újrahasznosíthatóság: Ugyanazt a kódot több helyen is felhasználhatod anélkül, hogy lemásolnád.
- Moduláris felépítés: A komplex szkripteket kisebb, kezelhetőbb részekre bonthatod. Ez javítja az olvashatóságot és a karbantarthatóságot.
- Hibakeresés: Könnyebb megtalálni a hibákat, ha a kód kisebb, jól definiált egységekre van bontva.

## Függvény deklarálása (létrehozása)
Két fő szintaxisa van egy függvény létrehozásának bashben:
- Szintaxis 1 (ajánlott, hagyományos):

```bash
function fuggveny_neve() {
    # Itt jönnek a parancsok, amiket a függvény végrehajt
    echo "Ez egy függvény belsejéből fut."
}
```

## Szintaxis 2 (kompaktabb, de kevésbé olvasható function nélkül):

```bash
fuggveny_neve() {
    # Itt jönnek a parancsok
    echo "Ez is egy függvény."
}
```

A function kulcsszó használata egyértelműbbé teszi, hogy függvényről van szó, de mindkettő működik.

**Fontos**: A függvényt definiálni kell, mielőtt meghívnád. Általában a szkript elején definiáljuk az összes függvényt.

## Függvény meghívása
Egy függvényt a nevének beírásával hívhatsz meg, mintha egy parancsot futtatnál:

```bash
fuggveny_neve
```

- Példa:

```bash
#!/bin/bash

# Függvény definíciója
function udvozles() {
    echo "Szia! Üdvözöllek az első bash függvényedben."
    echo "A dátum és idő: $(date)"
}

# Függvény meghívása
udvozles
echo "A függvény lefutott."
udvozles # Megint meghívjuk
```

## Függvényparaméterek (Argumentumok)
A függvényeknek is átadhatsz paramétereket (vagy argumentumokat), akárcsak a szkripteknek. Ezeket a függvényen belül a speciális változók segítségével éred el:
- `$1`, `$2`, `$3`, ...: Az egyes átadott paraméterek.
- `$#`: Az átadott paraméterek száma.
- `$@` vagy `$*`: Az összes átadott paraméter.

Példa paraméterekkel:

```bash
#!/bin/bash

# Függvény, ami üdvözöl egy nevet
function koszont_nevvel() {
    if [[ "$#" -eq 0 ]]; then
        echo "Hiba: Kérlek adj meg egy nevet argumentumként!"
        return 1 # Hibaállapot visszatérítése
    fi
    echo "Szia, $1! Remélem, jól vagy."
    echo "Második paraméter (ha van): $2"
    echo "Összes paraméter: $@"
}

# Függvény meghívása paraméterekkel
koszont_nevvel "Béla" "Kovács"
echo "---"
koszont_nevvel "Anna"
echo "---"
koszont_nevvel # Nincs paraméter, hibát fog jelezni
```

- return [szám]: Egy függvényből a return paranccsal tudsz kilépni, és egy kilépési státuszt (egy számot) visszaadni. Ez a szám `$?` változóban lesz elérhető a függvény meghívása után, akárcsak egy parancs esetén. A 0 általában a sikeres futtatást jelöli, míg más számok a hibát.

## Lokális változók (local)
Egy függvényen belül deklarált változók alapértelmezés szerint globálisak lesznek, azaz a szkript bármely pontjáról elérhetők. Ez problémákat okozhat, ha ugyanazt a változónevet használod a függvényen kívül és belül.

A local kulcsszóval deklarált változók lokálisak lesznek a függvényre nézve, azaz csak a függvényen belül léteznek és érhetők el. Ez a javasolt gyakorlat a függvényeken belüli változókhoz, mert elkerüli a névütközéseket és tisztábbá teszi a kódot.

Példa lokális változóra:

```bash
#!/bin/bash

globalis_valtozo="Ez egy globális változó"

function mutasd_valtozokat() {
    local lokal_valtozo="Ez egy lokális változó"
    globalis_valtozo="A globális változó megváltozott a függvényben (rossz gyakorlat nélkül 'local')"
    echo "Függvényen belül:"
    echo "  Lokális változó: $lokal_valtozo"
    echo "  Globális változó (a függvényből): $globalis_valtozo"
}

echo "Függvény előtt:"
echo "  Globális változó: $globalis_valtozo"
# echo "  Lokális változó: $lokal_valtozo" # Hiba: ez nem létezik itt

mutasd_valtozokat

echo "Függvény után:"
echo "  Globális változó: $globalis_valtozo"
# echo "  Lokális változó: $lokal_valtozo" # Hiba: ez nem létezik itt
```

Figyeld meg a különbséget, ha a local kulcsszót elhagyod a lokal_valtozo deklarálásánál! Próbáld ki!

## Gyakorlati Feladatok
- `file_ops.sh`:
    - Írj egy szkriptet, ami két függvényt tartalmaz:
        - `create_file_with_content()`: Ez a függvény két paramétert fogad: egy fájlnevet és egy szöveget. Hozza létre a fájlt a megadott névvel, és írja bele a megadott szöveget. Ha a fájl már létezik, írjon ki figyelmeztetést.
        - `read_file_content()`: Ez a függvény egy paramétert fogad: egy fájlnevet. Ha a fájl létezik és olvasható, írja ki a tartalmát. Ha nem létezik vagy nem olvasható, írjon ki hibaüzenetet.
        A szkript fő része hívja meg ezeket a függvényeket. Például:

```bash
create_file_with_content "hello.txt" "Hello, ez az első fájl."
read_file_content "hello.txt"
read_file_content "nem_letezo.txt"
```

- `validate_input.sh`:
    - Írj egy függvényt `is_valid_number()` néven, ami egy paramétert fogad (egy stringet).
    A függvény ellenőrizze, hogy a string egy érvényes, pozitív egész szám-e.
        - Tipp: Ehhez a `[[ "$string" =~ ^[0-9]+$ ]]` reguláris kifejezés illesztést használhatod (a `^[0-9]+$` azt jelenti: a string elejétől (`^`) a végéig (`$`) csak számjegyek (`[0-9]`) legyenek, legalább egy vagy több (`+)`).
    - A függvény `return 0` (siker) értéket adjon vissza, ha érvényes szám, és `return 1` (hiba) értéket, ha nem.
    - A szkript fő része kérjen be egy számot a felhasználótól, majd hívja meg az `is_valid_number()` függvényt. A függvény visszatérési értéke alapján írjon ki megfelelő üzenetet.
- Példa:

```bash
read -p "Kérek egy számot: " INPUT
if is_valid_number "$INPUT"; then
    echo "Ez egy érvényes szám!"
else
    echo "Ez NEM érvényes szám!"
fi
```

---

[Vissza](../main.md)

---
