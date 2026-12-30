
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

# Mi az a Bash Szkript?
Egy `bash` szkript egyszerűen egy szöveges fájl, ami `bash` parancsokat tartalmaz, amiket sorban hajt végre a `shell`. Mintha beírnád őket a terminálba egyesével, csak itt előre leírod az egészet, és utána futtatod a fájlt.

## A Shebang Sor (#!)
Minden `bash` szkript első sora nagyon fontos, ez az úgynevezett `shebang` (vagy `hashbang`) sor. Ez mondja meg az operációs rendszernek, hogy milyen értelmezővel kell futtatnia a szkriptet. `Bash` szkriptek esetén ez majdnem mindig a következő:

```bash
#!/bin/bash

#!: Ez a speciális jelzés mondja meg a kernelnek, hogy egy értelmező programra van szükség a fájl futtatásához.
```

`/bin/bash`: Ez pedig az értelmező program teljes elérési útja. A legtöbb Linux rendszeren a bash program itt található.

Miért fontos ez? Ha nem adod meg a `shebang` sort, a rendszer megpróbálja az alapértelmezett `shell`jével futtatni a szkriptet, ami nem biztos, hogy `bash`. Ez furcsa hibákhoz vezethet.

## Szkript Futtatási Engedélyek
Ahhoz, hogy egy szöveges fájlt szkriptként futtathass, végrehajtási engedélyt kell adnod neki. Ezt a `chmod` (`change mode`) paranccsal teheted meg.
- `chmod +x [fájlnév]`: Ez a leggyakoribb módja az engedély megadásának. A `+x` azt jelenti, hogy "add hozzá a végrehajtási engedélyt".
- Példa:
```Bash
touch elso_script.sh         # Létrehozzuk a fájlt
ls -l elso_script.sh         # Nézd meg az engedélyeket: -rw-r--r--
chmod +x elso_script.sh      # Engedély megadása
ls -l elso_script.sh         # Nézd meg újra: -rwxr-xr-x (látszik az 'x' a jogok között)
```
- Az `ls -l` kimenetében a jogok (permissions) így néznek ki: `[típus][felhasználó jogai][csoport jogai][mások jogai]`. Az `x` a "végrehajtás" (execute) jogot jelenti.

## Az Első "Hello, World!" Szkript
Most írjuk meg az első szkriptünket!
- Hozd létre a szkript fájlt:
- Nyisd meg a kedvenc terminálos szövegszerkesztődet (pl. `nano`):

```bash
nano hello_world.sh
```

Írd be a következő sorokat:

```bash
#!/bin/bash
# Ez az első bash szkriptem.
# Kiírja a "Hello, World!" szöveget a képernyőre.

echo "Hello, World!"
```

- A `#` karakterrel kezdődő sorok megjegyzések. A shell figyelmen kívül hagyja őket a futtatás során. Nagyon fontosak a szkriptek olvashatóságának és karbantartásának szempontjából!
- Az `echo` parancs egyszerűen kiírja a paraméterként megadott szöveget a standard kimenetre (azaz a terminálra).
- Mentsd el és lépj ki a szerkesztőből (`nano` esetén `Ctrl+O` majd `Enter` a mentéshez, `Ctrl+X` a kilépéshez).
- Adj végrehajtási engedélyt:

```bash
chmod +x hello_world.sh
```
- Futtasd a szkriptet:

### Két fő módja van a futtatásnak:
- Relatív elérési úttal (`./`): Ha a szkript a jelenlegi könyvtáradban van, a `.` jelöli a jelenlegi könyvtárat. Ez a leggyakoribb és ajánlott módszer:    

```bash
./hello_world.sh
```

- Abszolút elérési úttal: Ha tudod a szkript teljes elérési útját, azt is használhatod:

```bash
/home/felhasználónév/hello_world.sh # Cseréld le a felhasználónevedre!
```

A kimenetnek a következőnek kell lennie: `Hello, World!`

## A `PATH` környezeti változó (röviden)
Felmerülhet a kérdés, hogy miért kell `./`-t írni a szkript neve elé, míg az `ls` vagy `cd` parancsokhoz nem kell.

Ennek oka a `PATH` környezeti változó. Ez egy speciális változó, ami tartalmazza azoknak a könyvtáraknak a listáját, ahol a `shell` parancsokat keres. Amikor beírsz egy parancsot (pl. `ls`), a `shell` végigmegy a `PATH`-ban szereplő könyvtárakon, és megkeresi a parancshoz tartozó végrehajtható fájlt.
- Az `ls` vagy `cd` programok alapértelmezett rendszerkönyvtárakban vannak (pl. `/bin`, `/usr/bin`), amelyek benne vannak a `PATH`-ban.
- A te szkripted a saját könyvtáradban van, ami általában nincs benne a `PATH`-ban a biztonság kedvéért. Ezért kell explicit módon megmondanod a shellnek, hogy "a jelenlegi könyvtárban (`.`) keresd a `hello_world.sh` nevű fájlt".

Megtekintheted a `PATH` változót:

```bash
echo $PATH
```

Ezt később, haladóbb szinten részletesebben is megnézzük, de most elég annyit tudni, hogy ezért kell a `./`.

## Gyakorlati Feladatok

- Hozd létre a `my_info.sh` nevű szkriptet a `nano` vagy `vim` segítségével.
- Add hozzá a `shebang` sort (`#!/bin/bash`).
- Írj megjegyzéseket a szkript elejére, ami leírja, mit csinál.
- Írd bele a következő parancsokat (mindegyik külön `echo` sorba):
    - echo "A felhasználóneved:"
    - whoami (Ez kiírja a felhasználónevedet)
    - echo "A jelenlegi könyvtárad:"
    - pwd
    - echo "A mai dátum:"
    - date
- Mentsd el a szkriptet.
- Adj neki futtatási engedélyt (`chmod +x my_info.sh`).
- Futtasd a szkriptet (`./my_info.sh`).

---

[Vissza](../main.md)

---
