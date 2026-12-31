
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

# Szövegszerkesztők a Terminálban
Bár grafikus környezetben (mint amilyen a Windows, macOS, vagy egy Linux desktop) egyszerűen megnyithatunk egy szövegfájlt egy kattintással, a terminálban speciális programokra van szükségünk ehhez. Két fő típust fogunk megnézni: egyszerű megtekintőket, és interaktív szerkesztőket.

## Fájlok tartalmának gyors megtekintése
Ezek a parancsok egyszerűen kiírják a fájl tartalmát a terminálra, vagy annak egy részét. Nem tudod velük szerkeszteni a fájlt.
- `cat` (`Catenate`)
    - Ez a leggyakoribb és legegyszerűbb parancs egy fájl tartalmának kiírására. Egyszerűen kiírja a teljes fájlt a standard kimenetre.
- Példa:

```bash
cat fajlok_listaja.txt
```

- Több fájlt is összefűzhetsz vele:

```bash
cat fajl1.txt fajl2.txt > osszefuzott.txt
```

- `less`
    - A `less` egy lapozó program, ami akkor jön jól, ha egy fájl túl nagy ahhoz, hogy a `cat` egyből kiírja az egészet. A `less` nem tölti be az egész fájlt a memóriába, hanem szakaszosan mutatja, így nagyon gyors még óriási fájlok esetén is.
    - Használat:

```bash
less fajlok_listaja.txt
```

- Navigáció a less-ben:
    - `nyílbillentyűk` (`fel`/`le`): Soronként mozgás.
    - `Page Up`/`Page Down`: Oldalanként mozgás.
    - `space` (szóköz): Egy oldal lefelé.
    - `b`: Egy oldal felfelé.
    - `/szoveg`: Keresés előre szoveg után. Nyomj n-t a következő találathoz, N-t az előzőhöz.
    - `g`: Ugrás a fájl elejére.
    - `G`: Ugrás a fájl végére.
    - `q`: Kilépés a less-ből.
- Tipp: Gyakorlatilag a less mindig jobb választás nagy fájlokhoz, mint a cat, mert kontrollálhatóbb a görgetés.
- `more`
    - Ez egy régebbi lapozó, mint a less. Hasonlóan működik, de kevesebb funkciója van (pl. nem tudsz visszafelé görgetni). A `less` a javasolt, modern alternatíva.
- Használat:

```bash
more fajlok_listaja.txt
```

- Navigáció a `more`-ban: Csak a `space` (következő oldal) és q (kilépés) a legfontosabb.
- `head`
    - Ez a parancs egy fájl elejét írja ki. Alapértelmezés szerint az első 10 sort.
- Példa:

```bash
head fajlok_listaja.txt
```

- Kapcsoló: A `-n` kapcsolóval megadhatod, hány sort szeretnél látni.

```bash
head -n 5 fajlok_listaja.txt # Az első 5 sor
```

- `tail`
    - Ez a parancs egy fájl végét írja ki. Alapértelmezés szerint az utolsó 10 sort. Gyakran használják logfájlok megtekintésére.
- Példa:

```bash
tail fajlok_listaja.txt
```

- Kapcsoló: A `-n` kapcsolóval megadhatod, hány sort szeretnél látni.

```bash
tail -n 5 fajlok_listaja.txt # Az utolsó 5 sor
```

- `tail -f` (Follow): Ez egy nagyon hasznos kapcsoló. A `tail -f` folyamatosan figyeli a fájl végét, és ahogy új sorok kerülnek bele (pl. egy futó program ír a logba), azokat azonnal kiírja a képernyőre.
- Példa:

```bash
tail -f /var/log/syslog # Vagy más logfájl
```

(Nyomj `Ctrl+C`-t a kilépéshez.)

## Interaktív szövegszerkesztők
Ezekkel a programokkal nemcsak megtekintheted, hanem szerkesztheted is a fájlokat közvetlenül a terminálban.
- `nano` (Egyszerű és kezdőbarát)
    - A `nano` egy felhasználóbarát, egyszerű szövegszerkesztő. Ideális kezdőknek, mert alul megjeleníti a legfontosabb parancsokat.
- Megnyitás:

```bash
nano uj_script.sh
```

- Használat a `nano`-ban:
    - Írj be szöveget, mintha egy hagyományos szövegszerkesztőben lennél.
    - A parancsok általában `Ctrl` (vagy `^`) plusz egy betűvel működnek.
        - `Ctrl+X`: Kilépés.
        - `Ctrl+O`: Mentés (Write Out).
        - `Ctrl+K`: Sor kivágása.
        - `Ctrl+U`: Kivágott sor beillesztése.
        - `Ctrl+W`: Keresés.
- Gyakorlat: Nyisd meg a nano szerkesztőt, írj bele néhány sort, mentsd el, majd lépj ki.
- `vim` / `vi` (Nagyon erőteljes, de meredek tanulási görbével)
    - A `vi` egy régebbi, de rendkívül erőteljes szerkesztő, amiből a `vim` (`Vi IMproved`) a modernebb verzió. A `vim` szinte minden `Linux/Unix` rendszeren alapból elérhető, és a professzionális rendszergazdák és fejlesztők körében nagyon népszerű a hatékonysága miatt. Azonban nagyon más a kezelése, mint a megszokott grafikus szerkesztőké.
    - A `vim`-nek különböző módjai vannak:
        - Normál mód (`Normal Mode`): Ez az alapértelmezett. Itt tudsz mozogni, törölni, másolni, de nem tudsz szöveget írni.
        - Beszúrás mód (`Insert Mode`): Ide `i` (insert) lenyomásával jutsz. Ebben a módban tudsz gépelni és szöveget szerkeszteni. A `Esc` gombbal térhetsz vissza a normál módba.
        - Parancs mód (`Command-line Mode`): Ide `:` (kettőspont) lenyomásával jutsz a normál módból. Itt tudsz fájlt menteni, kilépni, keresni stb.
- Megnyitás:

```bash
vim masodik_script.sh
```

- Alapvető `vim` parancsok:
    - Normál módban:
        - `i`: Belépés beszúrás módba (insert).
        - `x`: Karakter törlése a kurzornál.
        - `dd`: Aktuális sor törlése.
        - `yy`: Aktuális sor másolása.
        - `p`: Beillesztés (paste).
    - Beszúrás módból:
        - `Esc`: Vissza a normál módba.
        - Parancs módban (normál módból, : után):
            - `:w`: Mentés (write).
            - `:q`: Kilépés (quit).
            - `:wq` vagy `ZZ`: Mentés és kilépés.
            - `:q!`: Kilépés mentés nélkül (ha van módosítás).
            - `:/szoveg`: Keresés szoveg után. n a következő találathoz.
    - Gyakorlat: Próbáld ki a `vim`-et. Nyisd meg, lépj be beszúrás módba, írj be pár sort, mentsd el, lépj ki. Lesznek vele elsőre nehézségeid, de ne csüggedj, ez normális! A `vim` megéri a befektetett energiát, ha sokat dolgozol majd terminálban.

## Gyakorlati Feladatok
Most jöjjön egy kis gyakorlás! Lépj a saját könyvtáradba (`cd`), vagy egy általad létrehozott gyakorló könyvtárba.
- Hozd létre a `my_notes.txt` fájlt a `touch` paranccsal.
- Nyisd meg a `my_notes.txt` fájlt a `nano` szerkesztővel.
- Írj bele néhány gondolatot a mai tanulásról, a kedvenc parancsaidról stb.
- Mentsd el a fájlt és lépj ki a `nano`-ból.
- Tekintsd meg a `my_notes.txt` tartalmát a `cat` paranccsal.
- Ha a `mappataralom.txt` fájlod nagy, próbáld meg megnyitni a less paranccsal és navigálj benne. Lépj is ki belőle.
- Hozd létre a `log_test.log` fájlt.
- Nyiss meg egy második terminál ablakot.
- Az első terminálban írd be: `tail -f log_test.log`. (Ezt a parancsot ne szakítsd meg!)
- A második terminálban írd be a következő parancsokat, és figyeld meg, mi történik az első terminálban:

```Bash
echo "Ez az elso log bejegyzes." >> log_test.log
sleep 3 # Vár 3 másodpercet
echo "Ez a masodik log bejegyzes." >> log_test.log
sleep 3
echo "Es a harmadik." >> log_test.log
```

- (Nyomj `Ctrl+C`-t az első terminálban, hogy kilépj a `tail -f` módból.)
- Ha bátor vagy, próbáld meg a vim használatát is a `my_notes.txt` fájlon Csak a legfontosabb parancsokkal: megnyitás, `i` a szerkesztéshez, valami beírása, `Esc` vissza a normál módba, `:wq` mentés és kilépés.

---

[Vissza](../main.md)

---
