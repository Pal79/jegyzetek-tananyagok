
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

# Gyakori Buktatók és Hogyan Kerüld El Őket
- Szóközök a változó deklarálásnál:
    - Hibás: `VALTOZO = "érték"`
    - Helyes: `VALTOZO="érték"`
    - Magyarázat: A bash a `VALTOZO = "érték"`-et úgy értelmezi, hogy a `VALTOZO` nevű programot próbálod futtatni, `="érték"` argumentummal, ami szinte biztosan hibához vezet.
- Változók hivatkozása idézőjelek nélkül:
    - Hibás: `echo $VALTOZO` (ha a `VALTOZO` értéke szóközt tartalmaz, pl. `"hello world"`)
    - Helyes: `echo "$VALTOZO"`
    - Magyarázat: Ha egy változó tartalmaz szóközt, és idézőjelek nélkül hivatkozol rá, a bash több különálló szóként értelmezi azt (`word splitting`). Az idézőjelek egyetlen stringként tartják egyben az értéket. Mindig használd a dupla idézőjeleket, amikor változóra hivatkozol, kivéve, ha tudatosan szeretnéd a word splitting-et.
- Feltételek `[` és `]` között szóköz nélkül:
    - Hibás: `if [x = y]; then`
    - Helyes: `if [ x = y ]; then`
    - Magyarázat: A `[` valójában egy parancs (aliasa a test parancsnak). A parancsok és argumentumaik közé szóközt kell tenni. Ugyanez vonatkozik a `[[` és `]]` használatára is.
- `grep`, `sed`, `awk` hibás idézése:
    - Sokszor problémát okoz az egyszeres és dupla idézőjelek használata a regexekkel.
    - Tipp: Használj egyszeres idézőjeleket a `grep`, `sed`, `awk` mintáinál, hacsak nem akarsz bash változókat beleépíteni a mintába. Az egyszeres idézőjelek megakadályozzák a shellt abban, hogy a speciális karaktereket értelmezze.
- A `set -e` figyelmen kívül hagyása:
    - Sokan elfelejtik használni a szkriptek elején. Emiatt a szkript tovább futhat egy hiba után, ami váratlan és romboló következményekkel járhat.
    - Megoldás: Mindig kezdd a szkriptjeidet `set -euo` pipefail-lel (vagy legalább `set -e`-vel).
- `rm -rf` gondatlan használata:
    - Az `rm -rf` (rekurzívan és erőltetetten töröl) rendkívül veszélyes, mert azonnal törli a megadott fájlokat/könyvtárakat, figyelmeztetés nélkül. Ha rossz útvonalat adsz meg, adatvesztés lehet a vége.
    - Tipp: Mindig teszteld a törlést más paranccsal (pl. `ls` vagy `echo`), mielőtt `rm -rf`-et használsz. Készíts biztonsági mentést!
- `root` jogok szükségtelen használata:
    - Ne futtass szkriptet `sudo`-val, ha nincs feltétlenül szükség `root` jogosultságokra. Futtass a legkevesebb szükséges jogosultsággal.

## Bevált Gyakorlatok (Best Practices)
- `Shebang`: Mindig tedd a `#!/bin/bash` sort a szkript elejére.
    - Rendezett kód:
        - Használj üres sorokat a kódblokkok elkülönítésére.
        - Következetes behúzást (indentation) használj (pl. 4 szóköz).
    - Megjegyzések (`#`):
        - Kommenteld a kódodat! Magyarázd el a komplex részeket, a függvények célját, a változók szerepét. Később hálás leszel magadnak, és mások is könnyebben megértik a kódodat.
    - Függvények: Bővítsd ki a szkriptjeidet függvényekkel a kód modularitása és újrahasznosíthatósága érdekében.
    - Lokális változók: Használj `local` kulcsszót a függvényeken belüli változókhoz, hogy elkerüld a névütközéseket.
    - Robusztus szkriptek:
        - Kezeld a hibákat (ellenőrizd a `$?` értékét, használd a `set -e`-t).
        - Használj `trap` parancsot a takarításhoz.
        - A szkript mindig lépjen ki `exit 0`-val siker esetén, és `exit N`-nel hiba esetén.
    - Kimenet irányítása: Irányítsd a szkript kimenetét naplófájlokba, és a hibaüzeneteket a `>&2`-re.
    - Változók nevei: Használj leíró, angol nyelvű változóneveket, és maradj következetes a kis- és nagybetűkkel (pl. `UPPER_CASE_FOR_GLOBALS`, `snake_case_for_locals`).
    - Súgó és Usage üzenet: Készíts egy `display_help` függvényt, ami elmagyarázza a szkript használatát és a fogadott opciókat.

Példa Egy Valós Szkriptre (Advanced Backup Script Vázlat)

Ez a szkript vázlat egy összetettebb példa arra, hogyan kombinálhatod az eddig tanultakat egy funkcionális eszközzé. Nem futtatható azonnal, de megmutatja a felépítést és a gyakorlati alkalmazást.

```Bash
#!/bin/bash
# backup_tool.sh - Egy egyszerű biztonsági mentő szkript
# Ez a szkript fájlokat és könyvtárakat ment egy megadott célhelyre.

# --- Hibakezelés és beállítások ---
set -euo pipefail # Kilépés hiba esetén, nem definiált változóknál, és pipe hibáknál

# --- Változók ---
readonly SCRIPT_NAME=$(basename "$0") # A szkript neve
readonly DATE_FORMAT="+%Y%m%d_%H%M%S"
BACKUP_DIR="" # A cél backup könyvtár
VERBOSE=0     # Részletes mód (0=ki, 1=be)
SOURCE_PATHS=() # A mentendő fájlok/könyvtárak listája

# --- Függvények ---

# Súgó megjelenítése
function display_help() {
    echo "Használat: $SCRIPT_NAME -d <cél_könyvtár> [-v] <mentendő_elemek...>"
    echo "  -d <könyvtár> : A biztonsági mentés célkönyvtára (kötelező)."
    echo "  -v            : Részletes kimenet."
    echo "  -h            : Súgó megjelenítése."
    echo ""
    echo "Példa: $SCRIPT_NAME -d /mnt/backup /home/user/documents /var/log/app.log"
    exit 0
}

# Tisztítás (ideiglenes fájlok/könyvtárak törlése)
function cleanup() {
    local exit_code="$?" # Elkapjuk a kilépési kódot, mielőtt a cleanup kiírna valamit
    echo "$(date "$DATE_FORMAT") - ${SCRIPT_NAME}: Takarítás befejezve. Kilépés kóddal: $exit_code." >&2
    exit "$exit_code"
}

# Csapda beállítása, hogy a cleanup függvény lefusson kilépéskor
trap cleanup EXIT
trap cleanup INT # Ctrl+C esetén is

# Logger függvény a szabványos kimenetre és opcionálisan fájlba
function log_message() {
    local level="$1"
    local message="$2"
    local timestamp=$(date "$DATE_FORMAT")
    echo "$timestamp [$level] $message"
}

function log_info() {
    log_message "INFO" "$1"
}

function log_error() {
    log_message "ERROR" "$1" >&2 # Hibaüzenet a stderr-re
}

function log_verbose() {
    if [[ "$VERBOSE" -eq 1 ]]; then
        log_message "DEBUG" "$1"
    fi
}

# Biztonsági mentés végrehajtása
function perform_backup() {
    local source_item="$1"
    local dest_dir="$2"
    local item_basename=$(basename "$source_item")
    local dest_path="$dest_dir/$item_basename"

    if [[ ! -e "$source_item" ]]; then
        log_error "A forrás '$source_item' nem létezik. Kihagyom."
        return 1 # Hiba, de nem állítjuk le a szkriptet teljesen
    fi

    log_verbose "Mentés indítása: '$source_item' -> '$dest_path'"

    # cp parancs futtatása. -a = archiválás (rekurzív, jogokat megtart, stb.)
    if cp -a "$source_item" "$dest_path"; then
        log_info "Sikeresen mentve: '$source_item'"
        return 0
    else
        log_error "Hiba történt a mentés során: '$source_item'"
        return 1
    fi
}

# --- Fő logika ---

log_info "Szkript indult: $SCRIPT_NAME"

# Parancssori opciók feldolgozása a getopts segítségével
while getopts "d:vh" OPTION; do
    case "$OPTION" in
        d)
            BACKUP_DIR="$OPTARG"
            ;;
        v)
            VERBOSE=1
            ;;
        h)
            display_help
            ;;
        \?)
            log_error "Hibás opció: -$OPTARG"
            display_help
            ;;
    esac
done

# Argumentumok eltolása az opciók után
shift "$((OPTIND - 1))"

# Győződjünk meg róla, hogy van célkönyvtár
if [[ -z "$BACKUP_DIR" ]]; then
    log_error "A célkönyvtár (-d opció) megadása kötelező."
    display_help
fi

# Célkönyvtár ellenőrzése és létrehozása
if [[ ! -d "$BACKUP_DIR" ]]; then
    log_info "Célkönyvtár '$BACKUP_DIR' nem létezik. Létrehozom..."
    if ! mkdir -p "$BACKUP_DIR"; then
        log_error "Hiba: Nem sikerült létrehozni a célkönyvtárat: '$BACKUP_DIR'"
        exit 1
    fi
fi

if [[ ! -w "$BACKUP_DIR" ]]; then
    log_error "Hiba: A célkönyvtár '$BACKUP_DIR' nem írható."
    exit 1
fi

# Gyűjtsük össze a mentendő elemeket a maradék argumentumokból
if [[ "$#" -eq 0 ]]; then
    log_error "Nincs megadva mentendő fájl vagy könyvtár."
    display_help
fi

SOURCE_PATHS=("$@") # Az összes maradék argumentumot tömbbe tesszük

log_info "Mentési feladatok indítása..."

# Iterálás a forrás elemeken és mentés
for item in "${SOURCE_PATHS[@]}"; do
    perform_backup "$item" "$BACKUP_DIR"
done

log_info "Minden mentési feladat befejezve."

# A szkript sikeresen befejeződött, a trap gondoskodik a cleanup-ról
exit 0
```

Ami új/fontos ebben a példában:
- Kommentek, Shebang, `set -euo` pipefail: Azonnal a szkript elején.
- readonly változók: Olyan változókhoz, amiknek az értéke nem változik futás közben (pl. szkript neve, dátum formátum).
- `log_message`, `log_info`, `log_error`, `log_verbose` függvények: Egy professzionális szkript naplózási funkcióval rendelkezik, ami konzisztens kimenetet biztosít, és könnyebbé teszi a hibakeresést. A verbose mód egy egyszerű logikai kapcsolóval vezérelhető.
- trap cleanup EXIT INT: Biztosítja, hogy a takarítás minden esetben megtörténjen.
- return parancsok a függvényekben: Kilépési státuszt adnak vissza, amit a hívó fél ellenőrizhet.
- getopts és shift: Professzionális opciókezelés.
- Fájl/könyvtár ellenőrzések: Mielőtt bármilyen műveletet végeznél, ellenőrzöd, hogy a fájlok/könyvtárak léteznek-e és megfelelő jogokkal rendelkeznek-e.
- `$((OPTIND - 1))`: A shift argumentuma a getopts után.
- Tömbök `(SOURCE_PATHS=("$@"), for item in "${SOURCE_PATHS[@]}")`: Bár nem téma volt, a "$@" tömbbe pakolása biztonságosabbá teszi a fájlnevek kezelését (különösen, ha szóköz van bennük).

## Még Néhány Tipp a További Tanuláshoz
- Olvasd el mások szkriptjeit: A legjobb módja a tanulásnak, ha megnézed, hogyan csinálják mások. Nézz körül a GitHubon, keress egyszerű automatizálási szkripteket.
- Online források: Rengeteg kiváló blog, tutorial és dokumentáció található online (pl. Bash Reference Manual, Stack Overflow).
- Gyakorlás: A kulcs a rendszeres gyakorlás. Írj kis szkripteket a mindennapi feladataidhoz.
- Parancsok kézikönyve (man): Ha egy paranccsal találkozol, és nem tudod, mit csinál, a man parancs_neve parancs megnyitja a kézikönyvét.
- Shellcheck: Ez egy online eszköz (és sok IDE-be beépíthető), ami elemzi a bash szkriptjeidet és javaslatokat tesz a hibák kijavítására és a bevált gyakorlatok követésére. Nagyon hasznos!

---

[Vissza](../main.md)

---
