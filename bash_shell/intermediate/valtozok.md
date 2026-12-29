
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

# Változók a `Bash`-ben
- Gondolj a változókra úgy, mint kis dobozokra, amikbe információt (adatokat) tehetsz, és amiket később felhasználhatsz a szkriptedben. 
- Ezek az információk lehetnek szövegek, számok, vagy bármi más, amivel a szkriptednek dolgoznia kell.
- A bashben a változók nagyon rugalmasak és egyszerűen használhatók. Nincs szükség típusdeklarációra (mint `C++` vagy `Java` esetén, ahol meg kell mondani, hogy egy változó szám vagy szöveg lesz).

## Változó deklarálása és értékadás
- Egy változó létrehozása és érték adása a következő szintaxissal történik:
```Bash
VALTOZO_NEVE=ertek
```
- Fontos szabályok:
    - `Nincs` `szóköz` az `=` jel `előtt` és `után`! Ez nagyon gyakori hiba.
    - A változó neve betűvel vagy aláhúzással (`_`) kezdődhet. Utána tartalmazhat számokat is.
    - Konvenció szerint a `bash` változóneveket csupa `nagybetű`vel írjuk, de ez nem kötelező, csak ajánlott a olvashatóság kedvéért.
- Példák:
```Bash
nev="Kiss Péter"
kor=30
uzenet="Üdv a bash világában!"
mappa="/home/user/dokumentumok"
```
- Ha az érték tartalmaz szóközt vagy speciális karaktereket, akkor idézőjelek közé kell tenned (egyes `''` vagy dupla `""` idézőjel).
- Dupla idézőjel (`""`): Lehetővé teszi a változók kibontását és a parancshelyettesítést a stringen belül. Ez azt jelenti, hogy ha egy változót idézőjelbe teszel, a shell helyettesíti az értékét.
```bash
nev="Minta János"
echo "Szia, $nev!" # Kimenet: Szia, Minta János!
```
- Egyszeres idézőjel (`''`): Nem bontja ki a változókat. A benne lévő tartalom szó szerint értelmeződik.
```bash
nev="Minta János"
echo 'Szia, $nev!' # Kimenet: Szia, $nev!
```
- Általában dupla idézőjelet használsz, ha szeretnéd, hogy a változók értéke behelyettesítődjön a stringbe. Egyszerest, ha pont ezt akarod elkerülni.

## Változó értékének elérése
- Egy változó értékének eléréséhez (hivatkozásához) a neve elé egy `$` jelet kell tenni.

```bash
#!/bin/bash

# Változók deklarálása
nev="Anna"
kor=25
varos="Budapest"

# Változók értékének kiírása
echo "A nevem: $nev"
echo "A korom: $kor"
echo "A lakhelyem: $varos"

# Stringek összefűzése változókkal
koszonto_uzenet="Szia, $nev! Üdvözöllek $varos városában."
echo "$koszonto_uzenet"

# A mai dátum változóba mentése
mai_datum=$(date +%Y-%m-%d) # A `date` parancs kimenetét mentjük el.
echo "A mai dátum: $mai_datum"
```

- `$(parancs)` vagy `'parancs'` (Parancshelyettesítés): Ez egy nagyon hasznos technika, amivel egy parancs kimenetét (standard outputját) mentheted el egy változóba. A modernebb `$(parancs)` forma az ajánlott, mert jobban olvasható és beágyazható. Például:

```bash
JELENLEGI_KONYVTAR=$(pwd)
echo "Jelenlegi könyvtár: $JELENLEGI_KONYVTAR"

FELHASZNALO=$(whoami)
echo "Jelenlegi felhasználó: $FELHASZNALO"
```

## Speciális `Bash` Változók
- A `bash` számos előre definiált, speciális változót is tartalmaz, amelyek hasznos információkat szolgáltatnak a szkript futtatásáról vagy a `shell` környezetről. Ezeket nem te deklarálod, hanem a `shell` automatikusan beállítja őket.
    - `$0`: A futtatott szkript neve.
    - `$1`, `$2`, `$3`, ...: A szkriptnek átadott parancssori argumentumok (pozicionális paraméterek). A `$1` az első argumentum, a `$2` a második, és így tovább.
    - `$#`: A szkriptnek átadott parancssori argumentumok száma.
    - `$?`: Az utoljára futtatott parancs kilépési státusza. A `0` általában sikeres végrehajtást jelent, míg bármilyen más szám hibát vagy nem-nulla státuszt (a parancs specifikus hibakódja). Ez kulcsfontosságú a hibakezeléshez!
    - `$$`: A jelenlegi `shell` folyamat azonosítója (`Process ID` - `PID`).
    - `$USER` vagy `$LOGNAME:` A jelenlegi felhasználó neve.
    - `$HOSTNAME`: A gép neve.
    - `$HOME`: A felhasználó saját (`home`) könyvtárának elérési útja.
    - `$PATH`: Az a környezeti változó, ami megadja, hol keressen a `shell` végrehajtható fájlokat.
- Példa a speciális változókra:

```bash
#!/bin/bash

echo "A szkript neve: $0"
echo "A szkriptnek átadott argumentumok száma: $#"

if [ "$#" -gt 0 ]; then # Ha több mint 0 argumentum van
    echo "Az első argumentum: $1"
    echo "Az összes argumentum: $@" # @ az összes argumentumot listaként kezeli
    echo "Az összes argumentum: $*" # * az összes argumentumot egyetlen stringként kezeli
fi

ls nem_letezo_fajl # Futtatunk egy parancsot, ami hibát generál
echo "Az 'ls nem_letezo_fajl' parancs kilépési státusza: $?"

echo "A jelenlegi felhasználó: $USER"
echo "A gép neve: $HOSTNAME"
echo "A saját könyvtáram: $HOME"
```
- Futtasd ezt a szkriptet így:
```bash
chmod +x specialis_valtozok.sh
./specialis_valtozok.sh elso_arg masodik_arg "Harmadik argumentum"
```

## Gyakorlati Feladatok
- Hozd létre a `my_script.sh` fájlt.
- Add hozzá a `shebang` sort.
- Deklarálj egy `FILENEV` nevű változót, és add neki értékül a `"log.txt"` stringet.
- Deklarálj egy `UZENET` nevű változót, és add neki értékül: "A szkript futtatva: `$(date)`". (Figyelj a parancshelyettesítésre!)
- Írasd ki az `UZENET` változó tartalmát a terminálra.
- Írd bele az `UZENET` változó tartalmát a `FILENEV` változó által megadott fájlba (azaz a `log.txt`-be), hozzáfűzve a meglévő tartalomhoz.
- Hozz létre egy másik szkriptet `welcome_user.sh` néven.
- Ez a szkript kérje be a felhasználó nevét (a `read` parancsot még nem tanultuk, de megmutatom: `read -p "Kérem a neved: " NEV`), és köszönjön neki a nevén.

```bash
#!/bin/bash
echo "Kérlek add meg a neved:"
read NEV
echo "Szia, $NEV! Üdvözöllek a bash szkriptelésben."
```
- Futtasd ezt a szkriptet, és figyeld meg, hogyan működik a `read` parancs.
- Módosítsd a `welcome_user.sh` szkriptet úgy, hogy a felhasználó nevét ne bekérje, hanem parancssori argumentumként kapja meg (pl.: `./welcome_user.sh Bela`). A szkript akkor is működjön, ha nincs megadva név (ekkor írja ki pl.: `"Szia, Ismeretlen!"`). Használd a `$1` és `$#` speciális változókat.
   -  Tipp: Használhatsz egy egyszerű `if` feltételt (`if [ "$#" -eq 0 ]; then ... else ... fi`). Ezeket a feltételeket a következő leckében részletesebben is megnézzük.

---

[Vissza](../main.md)

---
