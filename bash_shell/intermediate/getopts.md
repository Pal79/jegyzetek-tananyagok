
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

# Parancssori Argumentumok Fejlett Kezelése: getopts
Amikor egyszerűen csak $1, $2 stb. változókat használtál, az megfelelő volt néhány argumentum esetén. De mi van, ha a szkriptednek sok opcióra van szüksége, rövid (-a) és hosszú (--all) formában is, vagy ha egy opcióhoz érték is tartozik (-o output.txt)? Ilyenkor a manuális elemzés gyorsan bonyolulttá és hibalehetőségessé válik.

Erre a célra a bash (és más shell-ek) beépített parancsot biztosít: a getopts-t. A getopts arra lett tervezve, hogy könnyedén elemezze a parancssori opciókat.

## A getopts működése

A getopts egy while ciklusban fut, és minden iterációban feldolgoz egy opciót.

- Szintaxis:

```bash
while getopts "opciókarakterlánc" VALTOZO; do
    case "$VALTOZO" in
        a)
            # -a opció feldolgozása
            ;;
        b)
            # -b opció feldolgozása
            ;;
        o)
            # -o opció feldolgozása, értéke a $OPTARG változóban lesz
            echo "Az -o opció értéke: $OPTARG"
            ;;
        \?) # Ha ismeretlen opció
            echo "Hibás opció: -$OPTARG" >&2 # Hibaüzenet a standard hibakimenetre
            exit 1
            ;;
    esac
done
```

- Magyarázat:
    - opciókarakterlánc (Option String): Ez a legfontosabb része.
        - Egy listát tartalmaz az összes lehetséges rövid opciókarakterből (pl. `a`, `b`, `o`).
        - Ha egy opcióhoz érték is tartozik, akkor az opció karakterét kettősponttal kell követni (pl. `o:`).
        - Példa: `"ab:c"` azt jelenti, hogy `-a`, `-b` (amelyhez érték tartozik), és `-c` opciók megengedettek.

    - `VALTOZO`: Ez egy változó, amibe a `getopts` beírja az aktuálisan feldolgozott opció karakterét (pl. `a`, `b`, `o`).

    - `$OPTARG`: Ha egy opcióhoz érték tartozik (pl. `-o valami.txt`), akkor ez az érték a speciális `$OPTARG` változóban lesz elérhető.

    - `$OPTIND`: Ez egy speciális változó, ami a következő feldolgozandó parancssori argumentum indexét tárolja. Amikor a `getopts` befejezte az összes opció feldolgozását, az `OPTIND` értéke a nem-opciós argumentumok (pl. fájlnevek) kezdetét mutatja. Ez segít az opciók utáni argumentumok elérésében.

    - case utasítás: Gyakran használjuk a case utasítást a getopts ciklusban az opciók egyszerű feldolgozására.
        - `a)`, `b)`, `o)`: Ezek a feltételek, amelyek az aktuális opció karakterét ellenőrzik.
        - `\?)`: Ez az ág akkor fut le, ha a `getopts` ismeretlen opciót talál. Fontos a `\` escape karakter a `?` előtt, mert a `?` speciális karakter a bashben.
        - `>&2`: Ezzel a hibaüzeneteket a standard hiba kimenetre irányítjuk, nem a normál kimenetre. Ez jó gyakorlat, hogy a hibaüzenetek ne keveredjenek a szkript normál kimenetével.

Példa getopts használatára

Írjunk egy szkriptet, ami feldolgoz néhány opciót:
- `-v`: Részletes (verbose) mód
- `-o`: `<fájlnév>`: Kimeneti fájl megadása
- `-h`: Súgó megjelenítése

```bash
#!/bin/bash

# Alapértelmezett értékek
VERBOSE=0
OUTPUT_FILE=""

# Függvény a súgó megjelenítéséhez
function display_help() {
    echo "Használat: $0 [-v] [-o <fájl>] [-h] [argumentumok...]"
    echo "  -v          : Részletes (verbose) kimenet."
    echo "  -o <fájlnév>: Kimeneti fájl megadása."
    echo "  -h          : Súgó megjelenítése."
    exit 0 # Kilépés sikerrel
}

# Parancssori opciók feldolgozása a getopts segítségével
while getopts "vo:h" OPTION; do
    case "$OPTION" in
        v)
            VERBOSE=1
            ;;
        o)
            OUTPUT_FILE="$OPTARG"
            ;;
        h)
            display_help
            ;;
        \?) # Ismeretlen opció
            echo "Hiba: Hibás opció: -$OPTARG" >&2
            display_help
            exit 1
            ;;
    esac
done

# Argumentumok eltolása az opciók után
shift "$((OPTIND - 1))"

# Most a $1, $2, ... már a nem-opciós argumentumokra mutat
# Például: ./myscript.sh -v -o log.txt elso_arg masodik_arg
# Itt az $1 az "elso_arg", $2 a "masodik_arg" lesz.

echo "--- Szkript indítása ---"

if [[ "$VERBOSE" -eq 1 ]]; then
    echo "Részletes mód engedélyezve."
fi

if [[ -n "$OUTPUT_FILE" ]]; then
    echo "Kimenet a következő fájlba íródik: $OUTPUT_FILE"
    # Itt lehetne átirányítani a szkript kimenetét
    # Például: exec > "$OUTPUT_FILE" 2>&1
fi

echo "Fő logika futása..."
echo "A feldolgozandó nem-opciós argumentumok ($# darab): $@"

# Példa: iterálás a nem-opciós argumentumokon
for arg in "$@"; do
    echo "  Feldolgozom az argumentumot: $arg"
done

echo "--- Szkript vége ---"
```

## A shift parancs
A shift parancs rendkívül hasznos a getopts után.
- `shift N`: Eltolja a parancssori argumentumokat `$N` pozícióval balra.
- Például, ha a szkripted `arg1` `arg2` `arg3` argumentumokkal indul, akkor a `shift 1` után az `arg2` lesz az `$1`, az `arg3` lesz a `$2`, és `arg1` eltűnik.
- A `shift "$((OPTIND - 1))"` parancs pontosan annyi argumentumot tol el, amennyit a getopts már feldolgozott (az opciókat), így a `$1`, `$2` stb. változók már a nem-opciós, "normál" argumentumokra fognak mutatni.

## Mi van a Hosszú Opciókkal (--option)?
A getopts csak a rövid opciókat (`-o`) tudja közvetlenül kezelni. Ha hosszú opciókra (`--output-file`) is szükséged van, akkor bonyolultabb manuális feldolgozásra van szükség, vagy külső segédprogramokra, mint a getopt (ami nem azonos a getopts-szel!).
- A getopt egy különálló program, ami rugalmasabb, de használata sokkal összetettebb. Kezdő szinten a getopts bőven elegendő.
- Haladóbb szinten érdemes megvizsgálni a getopt (nem getopts) használatát, de egyelőre maradjunk a getopts-nél.

## Gyakorlati Feladatok
- `backup_script.sh`:
    - Készíts egy szkriptet, ami biztonsági mentést készít `fájlokról/könyvtárakról`.
    - A szkript fogadjon el a getopts segítségével a következő opciókat:
        - `-d <cél_könyvtár>`: Kötelező opció, megadja a biztonsági mentés célkönyvtárát. Ha nincs megadva, vagy a könyvtár nem létezik/nem írható, írjon ki hibaüzenetet és lépjen ki.
        - `-v`: Részletes (verbose) mód. Ha be van kapcsolva, írja ki, melyik fájlt hova másolja.
        - `-h`: Súgó megjelenítése, majd kilépés.
    - A szkript fő része a megmaradó, nem-opciós argumentumokat (`$@` a shift után) vegye figyelembe mint a biztonsági mentendő fájlokat vagy könyvtárakat.
    - Iteráljon végig a mentendő elemeken, és másolja őket a célkönyvtárba. Használd a `cp -r` parancsot. Ha a `-v` opció be van kapcsolva, akkor a `cp -v -r` parancsot használd.
- Példa futtatás:

```bash
./backup_script.sh -d /tmp/backup -v my_document.txt "important folder"
./backup_script.sh -h
./backup_script.sh my_document.txt # Hiba, mert hiányzik a -d opció
```

---

[Vissza](../main.md)

---
