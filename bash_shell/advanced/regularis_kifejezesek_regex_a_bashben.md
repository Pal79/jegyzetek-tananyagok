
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

# Reguláris Kifejezések (Regex) a Bashben
- A reguláris kifejezés egy olyan karakterlánc, ami egy keresési mintát ír le. Ez nem egy `bash` parancs, hanem egy mintaillesztési nyelv, amit sok parancs és programozási nyelv (pl. `grep`, `sed`, `awk`, `Python`, `Perl`) használ a szövegekben való keresésre és manipulálásra.
- A bash maga is tud alapvető `regex`et kezelni a `[[ ... ]]` feltételes utasításban az `=~` operátorral, de a legtöbb szövegfeldolgozáshoz külső parancsokat használunk.

## Alapvető Regex Kifejezések és Karakterek
Nézzük meg a leggyakoribb regex elemeket.

### Literális Karakterek:
- Egyszerűen illeszkednek önmagukra. - Példa: `cat` illeszkedik a `"cat"` szóra.

### Metakarakterek (Speciális Karakterek):
Ezeknek különleges jelentésük van.

$$
\begin{array}{|l|l|l|l|}
\hline
\textbf{Jelölés} & \textbf{Megnevezés} & \textbf{Leírás} & \textbf{Példa} \\
\hline
\text{.} & \text{pont} & \text{Bármilyen egyetlen karakterre illeszkedik (kivéve az új sort).} & \text{c.t illeszkedik a "cat", "cot", "c_t", "c1t",... szavakra.} \\
\hline
\text{^} & \text{kalap} & \text{A sor elejére illeszkedik.} & \text{\^alma illeszkedik a "almafa" kezdetű sorokra, de nem illeszkedik a "Piros alma" sorra.} \\
\hline
\text{\$} & \text{dollár jel} & \text{A sor végére illeszkedik.} & \text{alma\$ illeszkedik a "piros alma" végű sorokra, de nem illeszkedik az "almafa" szóra.} \\
\hline
\text{\*} & \text{csillag} & \text{Az előtte lévő karakterre illeszkedik nulla vagy több alkalommal.} & \text{ab*c illeszkedik az "ac", "abc", "abbc", "abbbc" szavakra. \textbar .\* illeszkedik bármilyen karakterláncra (nulla vagy több karakter, bármi).} \\
\hline
\text{+} & \text{plusz} & \text{Az előtte lévő karakterre illeszkedik egy vagy több alkalommal.} & \text{ab+c illeszkedik az "abc", "abbc", "abbbc" szavakra, de nem az "ac" szóra.} \\
\hline
\text{?} & \text{kérdőjel} & \text{Az előtte lévő karakterre illeszkedik nulla vagy egy alkalommal (opcionális).} & \text{colou?r illeszkedik a "color" és a "colour" szavakra.} \\
\hline
\text{\[\]} & \text{szögletes zárójel} & \text{Karakterosztály. Bármely, a zárójelben lévő karakterre illeszkedik.} & \text{\[abc\] illeszkedik az "a", "b" vagy "c" karakterre. \textbar \[0-9\] illeszkedik bármely számjegyre (0-tól 9-ig). \textbar \[a-zA-Z\] illeszkedik bármely betűre (kis- vagy nagybetű). \textbar \[^abc\] illeszkedik bármely karakterre, ami NEM "a", "b" vagy "c".} \\
\hline
\text{()} & \text{zárójel} & \text{Csoportosítás. Több karaktert kezel egy egységként, és a tartalmát később referálhatod.} & \text{(ab)+ illeszkedik az "ab", "abab", "ababab" szavakra.} \\
\hline
\text{\textbar} & \text{függőleges vonal} & \text{VAGY (OR) operátor. A \textbar két kifejezés közül az egyikre illeszkedik.} & \text{kutya \textbar macska illeszkedik a "kutya" vagy a "macska" szóra.} \\
\hline
\text{\textbackslash} & \text{backslash} & \text{Escape karakter. Eltávolítja egy metakarakter speciális jelentését, és literális karakterként kezeli. Vagy speciális karaktereket ad egy literális karakternek.} & \text{\textbackslash. illeszkedik a literális pontra, nem pedig bármilyen karakterre. \textbar \textbackslash d (digit) illeszkedik egy számjegyre (egyes rendszerekben \[0-9\] helyett), \textbackslash s (whitespace) illeszkedik egy szóközt jelölő karakterre. (Ezek a "szélesebb" regex dialektusokban gyakoribbak, mint a POSIX Basic/Extended Regex-ben, amiket a grep/sed alapból használnak.)} \\
\hline
\end{array}
$$

## Regex használata parancsokkal
A leggyakrabban használt parancsok a `regex`hez:

### `grep` (Global Regular Expression Print)
Keres egy mintát fájlokban vagy a standard bemeneten, és kiírja az illeszkedő sorokat.
- Alapértelmezett: Basic Regular Expressions (BRE)

```bash
grep "alma" gyumolcsok.txt # Keresi az "alma" szót a gyumolcsok.txt-ben
```

1. `-E` (Extended Regular Expressions - ERE): Engedélyezi a modernebb regex szintaxist, pl. `+`, `?`, `|`, `()`. Ezt érdemes használni!

```bash
grep -E "alma|körte" gyumolcsok.txt # Keresi az "alma" VAGY "körte" szót
grep -E "^[0-9]{3}$" telefonszamok.txt # 3 jegyű számok sor elején és végén
```

- `{n}`: pontosan `n` alkalommal. `{n,}`: legalább `n` alkalommal. `{n,m}`: `n` és `m` között.
- `-i`: Kis- és nagybetű figyelmen kívül hagyása.
- `-v`: Azok a sorok, amelyek NEM illeszkednek a mintára.
- `-c`: Csak az illeszkedő sorok számát írja ki.
- `-n`: Az illeszkedő sorok sorszámával együtt írja ki.
- `-o`: Csak az illeszkedő részt írja ki, minden találatot külön sorba.

Példa `grep`-pel:

```bash
echo "apple" > fruits.txt
echo "banana" >> fruits.txt
echo "Pineapple" >> fruits.txt
echo "orange" >> fruits.txt

grep -E "apple" fruits.txt # apple, Pineapple
grep -E "^apple" fruits.txt # apple
grep -E "apple$" fruits.txt # apple
grep -E "[Aa]pple" fruits.txt # apple, Pineapple
grep -E ".*a.*" fruits.txt # apple, banana, orange
grep -E "(apple|banana)" fruits.txt # apple, banana
grep -i "apple" fruits.txt # apple, Pineapple
```

2. `sed` (Stream Editor)
Szöveg átalakítására és szűrésére szolgál. Gyakran használják szövegek helyettesítésére `regex` segítségével.
- Alap szintaxis (helyettesítésre): `sed 's/keresesi_minta/csere_szoveg/g'`
    - `s`: helyettesítés (substitute)
    - `g`: globális (globally) - az összes előfordulást helyettesíti a sorban. Ha elhagyod, csak az elsőt.

Példa `sed`-del:

```bash
echo "Hello World, hello Bash!" | sed 's/hello/HI/g' # HI World, HI Bash!
echo "The quick brown fox." | sed 's/fox/cat/' # The quick brown cat. (csak az elsőt cseréli)
echo "file_01.txt" | sed -E 's/([0-9]+)/NUM_\1/' # file_NUM_01.txt (a zárójelek tartalmára \1-gyel lehet hivatkozni)
```

- `\1`, `\2` stb.: Hivatkozás a `()` csoportok tartalmára.

3. `awk` (Pattern Scanning and Processing Language)
Egy erőteljes szövegfeldolgozó nyelv, ami mintákra illeszt sorokat, majd azokon műveleteket hajt végre. Oszlopokra bontja a sorokat.
- Alap szintaxis: `awk 'minta { akció }'`
    - `minta`: Egy regex minta, amire illeszkedő sorokon az akció végrehajtódik.
    - `{ akció }`: A végrehajtandó parancsok.

Példa `awk`-val:

```bash
echo "Nev: Bela, Kor: 30, Varos: Budapest" | awk -F', ' '{print $1}' # Nev: Bela
# -F', ' : a mezőelválasztó itt vessző és szóköz
# $1, $2, ...: az egyes oszlopok
```

## Regex használata a `[[ ... =~ ... ]]` Bash operátorral
A `bash` saját, beépített `=~` `operátor`ával is tudsz `reguláris` kifejezéseket használni a feltételekben. Ez akkor jó, ha egy `string`et szeretnél ellenőrizni, és nem kell egy egész sort szűrni, mint a `grep` esetén.

```bash
#!/bin/bash

# Ellenőrizzük, hogy egy string tartalmaz-e számot
STR="my_file_123.txt"
if [[ "$STR" =~ [0-9] ]]; then
    echo "'$STR' tartalmaz számot."
else
    echo "'$STR' nem tartalmaz számot."
fi

# Ellenőrizzük, hogy egy IP cím formátumú-e (egyszerűsített)
IP="192.168.1.100"
if [[ "$IP" =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
    echo "'$IP' egy érvényes IP címnek tűnik."
else
    echo "'$IP' nem tűnik érvényes IP címnek."
fi

# Email cím egyszerű ellenőrzése
EMAIL="user@example.com"
if [[ "$EMAIL" =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "'$EMAIL' egy érvényes email címnek tűnik."
else
    echo "'$EMAIL' nem tűnik érvényes email címnek."
fi
```

**Fontos**: A jobb oldalon lévő regex-et nem szabad idézőjelek közé tenni, ha azt akarod, hogy regexként értelmezze a bash. Ha idézőjelbe teszed, literális stringként kezeli.

## Gyakorlati Feladatok
- log_analyzer.sh:
    - Készíts egy egyszerű logfájlt `app.log` néven, például a következő tartalommal:

    - **INFO**: `User logged in from 192.168.1.10`
    - **ERROR**: `Database connection failed.`
    - **INFO**: `User logged out from 10.0.0.5`
    - **WARNING**: `Disk space low.`
    - **ERROR**: `File not found: /var/log/missing.log`

    - Írj egy szkriptet, ami:
        - Kilistázza az összes `"ERROR"` sort a `grep` segítségével.
        - Kilistázza az összes `"INFO"` sort, amely `IP` címet is tartalmaz (az `IP` cím formátuma: `számjegy.számjegy.számjegy.számjegy`). Használj `regex`et és `grep -E`-t.
        - Megszámolja, hány `"WARNING"` sor van a `log`ban (`grep -c`).
        - Kicseréli az összes `"INFO"` szót `"NOTIFICATION"`-re a `sed` segítségével, és kiírja az eredményt a terminálra.

- `rename_files.sh`:
    - Hozz létre néhány fájlt a `touch` paranccsal: `image_001.jpg`, `image_002.png`, `document_report.txt`, `image_003.jpeg`.
    - Írj egy szkriptet, ami:
        - Végigiterál (`for` ciklussal) a jelenlegi könyvtárban található összes `image_xxx.jpg`, `image_xxx.png` vagy `image_xxx.jpeg` fájlon.
        - A fájlneveket alakítsa át úgy, hogy az `image_` előtag helyett `photo_` előtagot kapjanak. (Pl. `image_001.jpg` $\leftarrow$ `photo_001.jpg`).
        - Használd a `mv` parancsot a fájl átnevezéséhez, és a sed parancsot a fájlnévben lévő `"image"` rész lecserélésére, vagy a `bash` saját `string` manipulációs képességeit.
        - Tipp: `mv "$fajl" "$(echo "$fajl" | sed 's/^image_/photo_/')" vagy mv "$fajl" "${fajl/image_/photo_}"` (utóbbi a `bash` Parameter Expansion, de a `sed` `regex`-hez jobb).
- `validate_email.sh`:
    - Írj egy szkriptet, ami kér be egy email címet a felhasználótól.
    - A `[[ ... =~ ... ]]` operátor és az előző példában szereplő `regex` segítségével ellenőrizd, hogy az email cím nagy valószínűséggel érvényes formátumú-e.
    - Írjon ki megfelelő üzenetet a felhasználónak.

---

[Vissza](../main.md)

---
