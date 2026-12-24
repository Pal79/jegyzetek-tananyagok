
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

# A `Standard Stream`-ek (Standard adatfolyamok)

Minden parancs, amit futtatsz a terminálban, alapvetően három úgynevezett "standard adatfolyammal" dolgozik:

- Standard Bemenet (`stdin` - `Standard Input`): Ez az, ahonnan a parancsok az adatokat kapják. Alapértelmezés szerint ez a billentyűzeted. (Fájlok beolvasására is használható.)
- Standard Kimenet (`stdout` - `Standard Output`): Ez az, ahová a parancsok a normál eredményeiket írják. Alapértelmezés szerint ez a terminál ablaka (a képernyő).
- Standard Hiba (`stderr` - `Standard Error`): Ez az, ahová a parancsok a hibaüzeneteket írják. Alapértelmezés szerint ez is a terminál ablaka.

## Átirányítás (Redirection)

Az átirányítás azt jelenti, hogy megváltoztatjuk, honnan kapja egy parancs az adatokat, vagy hová írja a kimenetét (vagy hibaüzeneteit). Erre a célra speciális operátorokat használunk:

### Kimenet átirányítása fájlba (`>` és `>>`)
- `>` (Felülírja a fájlt): A parancs standard kimenetét egy megadott fájlba írja, felülírva annak tartalmát, ha a fájl már létezik. Ha nem létezik, létrehozza.
- Példa:
```Bash
ls -l > fajlok_listaja.txt # Az 'ls -l' kimenetét a fajlok_listaja.txt fájlba írja, felülírva azt.
cat fajlok_listaja.txt    # Megnézzük a fájl tartalmát
```
- `>>` (Hozzáfűz a fájlhoz): A parancs standard kimenetét egy megadott fájlba írja, de hozzáfűzi a meglévő tartalomhoz, nem írja felül.
- Példa:
```Bash
echo "Ez az elso sor." > naplo.txt     # Létrehozza a naplo.txt-t ezzel a sorral.
echo "Ez a masodik sor." >> naplo.txt # Hozzáírja a második sort.
cat naplo.txt                         # Megnézzük a fájl tartalmát
```
- echo parancs: Kiírja a megadott szöveget a standard kimenetre.

### Hibaüzenet átirányítása (`2>`)
- A standard hiba (stderr) átirányításához a `2>` operátort használjuk, mert az `stderr` a `2`-es számú adatfolyam (az `stdin` az `0`, az `stdout` az `1`, de ezekhez nem kell kiírni a számot).
-  `2>` (Hibaüzenetek felülírása): A parancs standard hiba kimenetét egy fájlba írja, felülírva azt.
- Példa:
```Bash
ls nem_letezo_fajl 2> hibak.txt # Az 'ls' hibaüzenetét (ha nem találja a fájlt) a hibak.txt-be írja.
cat hibak.txt
```
- `2>>` (Hibaüzenetek hozzáfűzése): Hozzáírja a hibaüzeneteket egy fájlhoz.

### Kimenet és hiba egy fájlba (`&>`, `2>&1`)
- Gyakori, hogy a normál kimenetet és a hibaüzeneteket is ugyanabba a fájlba szeretnéd írni. Erre kétféle szintaxis létezik:
    - `&>` (Bash 4-től): Ez a modernebb és egyszerűbb szintaxis.
```Bash
ls -l nem_letezo_fajl &> osszes_kimenet.txt # Minden kimenet (normál és hiba) ide kerül.
cat osszes_kimenet.txt
```
- `2>&1` (Régebbi, de továbbra is használt): Ez azt jelenti, hogy a `2`-es adatfolyamot (hiba) irányítsa át az `1`-es adatfolyamba (normál kimenet), ami azután átirányítva lesz a fájlba. Fontos a sorrend!
```Bash
ls -l nem_letezo_fajl > osszes_kimenet.txt 2>&1
cat osszes_kimenet.txt
```

### Bemenet átirányítása (`<`)
Ez ritkábban használt, de fontos tudni róla. A parancs standard bemenetét egy fájlból olvassa, ahelyett, hogy a billentyűzetről várná az inputot.
- Példa:
```Bash
cat < fajlok_listaja.txt # A 'cat' parancs a 'fajlok_listaja.txt' tartalmát olvassa be, és írja ki a képernyőre.
```
(Bár ez a `cat` fajlok_listaja.txt paranccsal ugyanazt az eredményt adja, komplexebb esetekben van értelme, pl. amikor egy parancs interaktív bemenetet várna.)

## Csővezetékek (Pipes - `|`)
Ez a bash egyik leghasznosabb funkciója! A `|` (függőleges vonal) operátorral egy parancs standard kimenetét át tudod irányítani egy másik parancs standard bemenetére. Ez lehetővé teszi, hogy komplex adatfeldolgozási láncokat hozz létre.

Gondolj rá úgy, mint egy futószalagra: az egyik gép (parancs) elkészít valamit, és azt egyből a következő gép (parancs) szalagra dobja feldolgozásra.
- Példa: Fájlok listázása és szűrése:
- Tegyük fel, hogy csak azokat a fájlokat szeretnéd látni a hosszú listából (`ls -l`), amelyeknek a nevében szerepel a "`.txt`" kiterjesztés.
```Bash
ls -l | grep ".txt"
```
- Az `ls -l` parancs kimenete (a fájlok hosszú listája) átkerül a grep parancs bemenetére.
- A `grep ".txt"` parancs pedig megkeresi azokat a sorokat, amelyek tartalmazzák a ".txt" szöveget, és csak azokat írja ki a képernyőre.
- További példák:
    - Melyik parancsról van a legtöbb információ a man oldalon?
```Bash
man -k . | sort | uniq -c | sort -nr | head -n 5
```
- `man -k .`: Az összes man oldalt listázza, és azok leírását.
- `sort`: Rendezni fogja a sorokat (ABC sorrendbe).
- `uniq -c`: Megszámolja az egymás után ismétlődő sorokat (és kiírja, hányszor szerepeltek).
- `sort -nr`: Számszerűen és fordított sorrendben rendezi a kimenetet (így a legnagyobb számú elem kerül felülre).
- `head -n 5`: Csak az első 5 sort írja ki. Ez a példa demonstrálja, hogy több | operátorral hogyan lehet összefűzni parancsokat, hogy valami hasznos eredményt kapjunk.
    - A tíz legnagyobb fájl a jelenlegi könyvtárban:
```Bash
ls -lhS | head -n 11 | tail -n 10
```
- `ls -lhS`: Listázza a fájlokat emberi olvasható méretben, méret szerint rendezve (S - size). Az ls kimenetében az első sor általában egy összesítő, ami nem fájl, ezért vesszük az első 11 sort, majd abból az utolsó 10-et.
- `head -n 11`: Az első 11 sort veszi.
- `tail -n 10`: Az ebből a 11-ből az utolsó 10 sort veszi (így kihagyjuk az total sort).

## Gyakorlati Feladatok
Most jöjjön egy kis gyakorlás! Lépj a saját könyvtáradba (`cd`), és hozz létre néhány fájlt (pl. `touch fajl1.txt fajl2.log hello.sh`):
- Listázd ki a könyvtárad tartalmát, és írd át a kimenetet egy `mappataralom.txt` nevű fájlba.
- Ellenőrizd a `mappataralom.txt` tartalmát a `cat` paranccsal.
- Add hozzá az aktuális dátumot és időt a `mappataralom.txt` fájl végéhez (használd a date parancsot).
- Kísérelj meg listázni egy nem létező fájlt (`ls nemletezo.xyz`), és a hibaüzenetet írd át egy `hibauzenet.log` nevű fájlba.
- Listázd ki a könyvtárad tartalmát hosszú formátumban (`ls -l`), és a kimenetet küldd tovább a grep parancsnak, ami csak azokat a sorokat szűri, amelyek tartalmazzák a "fajl" szót.
- Listázd ki a könyvtárad tartalmát, majd a kimenetet rendezd betűrendben fordítva (`sort -r`).
- Hányszor szerepel a "bash" szó a `man` bash kimenetében? (Tipp: `man bash | grep -o "bash" | wc -l`)
    - `grep -o`: Csak az illeszkedő részt írja ki, minden találatot új sorba.
    - `wc -l`: Megszámolja a sorokat.

---

[Vissza](../main.md)

---
