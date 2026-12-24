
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

# Fájlok és Könyvtárak Létrehozása

## `touch` (Fájl létrehozása vagy időbélyeg módosítása)
- A legegyszerűbb módja egy üres fájl létrehozásának. Ha a fájl már létezik, akkor csak az utolsó módosítási idejét (`timestamp`) frissíti.
- Példa:
```Bash
touch elso_fajl.txt
ls -l elso_fajl.txt
```
- Kipróbálhatod úgy is, hogy kétszer futtatod a `touch` parancsot ugyanarra a fájlra, és figyeld meg az időbélyeget az `ls -l` kimenetében.

## `mkdir` (`Make Directory` - Könyvtár létrehozása)
- Ezzel a paranccsal tudsz új könyvtárat (mappát) létrehozni.
- Példa:
```Bash
mkdir uj_konyvtar
ls -l
```
- Kapcsolók az `mkdir`-hez:
    - `mkdir -p`: Létrehozza a szükséges szülőkönyvtárakat is, ha azok nem léteznek. Ez akkor hasznos, ha egy mélyebben fekvő könyvtárat szeretnél létrehozni egy lépésben.
- Példa:
```Bash
mkdir -p projektek/szoftver/frontend
ls -l projektek/szoftver/
```
- (Ha a projektek vagy szoftver könyvtárak még nem léteztek, ez a parancs létrehozza őket is.)

## Fájlok és Könyvtárak Másolása

### `cp` (`Copy` - Másolás)
- Fájlok és könyvtárak másolására szolgál.
- Fájl másolása: `cp forrasfajl.txt celhely/celneve.txt`
- Példa:
```Bash
cp elso_fajl.txt masolat.txt
ls
```

### Fájl másolása egy másik könyvtárba (ugyanazzal a névvel):
```Bash
cp elso_fajl.txt uj_konyvtar/
ls uj_konyvtar/
```

### Könyvtár másolása:
- Egy könyvtár másolásához a `-r` (`recursive` - rekurzív) kapcsolót kell használni, mert a könyvtárak általában tartalmaznak fájlokat és alkönyvtárakat.
- `cp -r forraskonyvtar celdestinacio/`
- Példa:
```Bash
cp -r uj_konyvtar masolt_konyvtar
ls -l
ls -l masolt_konyvtar
```

### Fontos kapcsolók a `cp`-hez:
- `cp -i`: Interaktív mód. Rákérdez, ha felülírna egy már létező fájlt.
- `cp -v`: Részletes (`verbose`) kimenet. Megmutatja, melyik fájlt hova másolja.

## Fájlok és Könyvtárak Áthelyezése/Átnevezése

### `mv` (`Move` - Áthelyezés / Átnevezés)
- Az `mv` parancs kétféle célt szolgál:
    - Fájlok vagy könyvtárak áthelyezése egyik helyről a másikra.
    - Fájlok vagy könyvtárak átnevezése (ez technikailag egy áthelyezés ugyanazon a helyen belül).
    - Fájl áthelyezése: `mv forrasfajl.txt celkonyvtar/`
- Példa:
```Bash
mv masolat.txt uj_konyvtar/
ls
ls uj_konyvtar/
```

### Fájl átnevezése:
`mv regi_nev.txt uj_nev.txt`
- Példa:
```Bash
mv uj_konyvtar/masolat.txt uj_konyvtar/atnevezett_masolat.txt
ls uj_konyvtar/
```

### Könyvtár áthelyezése/átnevezése:
- Az `mv` parancs rekurzívan működik a könyvtárakra, így nincs szükség `-r` kapcsolóra.
    - `mv regi_konyvtar uj_konyvtar_nev`
- Példa:
```Bash
mv masolt_konyvtar atnevezett_konyvtar
ls -l
```
- Fontos kapcsolók az mv-hez:
    - `mv -i`: Interaktív mód. Rákérdez, ha felülírna egy már létező fájlt.
    - `mv -v`: Részletes (verbose) kimenet.

### Fájlok és Könyvtárak Törlése

### `rm` (`Remove` - Törlés)
- Fájlok törlésére szolgál. Légy rendkívül óvatos az rm paranccsal, mert a törölt fájlokat nagyon nehéz vagy lehetetlen visszaállítani!
- Fájl törlése: `rm torlendo_fajl.txt`
- Példa:
```Bash
touch ideiglenes.txt
ls
rm ideiglenes.txt
ls
```
- Fontos kapcsolók az `rm`-hez:
    - `rm -i`: Interaktív mód. Rákérdez minden egyes fájl törlése előtt. Erősen ajánlott használni, amíg nem vagy biztos a dolgodban!
    - `rm -f`: Erőltetett törlés (force). Nem kérdez rá, és figyelmen kívül hagyja a nem létező fájlokkal kapcsolatos hibákat. Ezt kerüld, amíg nem tudod pontosan, mit csinálsz!
    - `rm -v`: Részletes (verbose) kimenet.

### Könyvtár törlése:
- Egy üres könyvtárat az `rmdir` paranccsal tudsz törölni.
- `rmdir ures_konyvtar`
- Nem üres könyvtár törléséhez, vagy ha a `rmdir` helyett az `rm`-et akarod használni, akkor az `rm -r` (rekurzív) kapcsolóra van szükséged. Ez törli a könyvtárat és minden tartalmát (alkönyvtárakat és fájlokat).
    - `rm -r torlendo_konyvtar`
- Példa:
```Bash
rm -r atnevezett_konyvtar
ls -l
```
- Figyelmeztetés: Az `rm -rf /` parancs (amely rekurzívan és erőltetve törölne mindent a gyökérkönyvtárból) a Linux történetének egyik leghíresebb és legveszélyesebb parancsa. **SOHA NE FUTTASD!** Csak példaként említettem a súlyos következmények illusztrálására.

## Gyakorlati Feladatok
Nyisd meg a terminált, és próbáld ki a következőket:
- Lépj a saját (`home`) könyvtáradba (`cd`).
- Hozz létre egy gyakorlat nevű könyvtárat.
- Lépj be a gyakorlat könyvtárba.
- Hozz létre benne három üres fájlt: `fajl1.txt`, `fajl2.log`, `fajl3.sh`.
- Listázd ki a könyvtár tartalmát.
- Másold le a `fajl1.txt` fájlt `fajl1_masolat.txt` néven ugyanabban a könyvtárban.
- Hozz létre egy `al_konyvtar` nevű könyvtárat a gyakorlat könyvtáron belül.
- Helyezd át a `fajl2.log` fájlt az `al_konyvtar`-ba.
- Nevezd át a `fajl3.sh` fájlt `script.sh` névre.
- Töröld a `fajl1_masolat.txt` fájlt.
- Menj egy szinttel feljebb (vissza a saját könyvtárba).
- Próbáld meg törölni a gyakorlat könyvtárat az `rmdir` paranccsal. Mi történik? Miért?
- Töröld a gyakorlat könyvtárat és minden tartalmát a megfelelő rm paranccsal.

---

[Vissza](../main.md)

---
