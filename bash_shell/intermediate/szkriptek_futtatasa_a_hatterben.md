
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

# Szkriptek Futtatása a Háttérben (`&`)

Amikor egy parancsot vagy szkriptet futtatsz a terminálban, az alapértelmezetten az előtérben fut, ami azt jelenti, hogy blokkolja a terminált, amíg be nem fejeződik. Nem tudsz más parancsot kiadni, amíg fut.

Ha egy parancsot vagy szkriptet a háttérben szeretnél futtatni, hogy azonnal visszakapd a terminál irányítását, egyszerűen tegyél egy & (ampersand) jelet a parancs végére.

Példa:
```Bash
./my_long_script.sh &
```
- Azonnal megjelenik egy folyamatazonosító (PID), pl. [1] 12345.
- A [1] a "job number" (feladat száma), a 12345 a folyamat PID-je.
- Most már tudsz más parancsokat futtatni a terminálban, miközben a szkript a háttérben dolgozik.

Figyelmeztetés: Ha bezárod a terminál ablakát, a háttérben futó folyamatok alapértelmezetten leállnak! Ahhoz, hogy egy folyamat akkor is fusson, ha bezárod a terminált, a nohup parancsot kell használnod.
```Bash
nohup ./my_long_script.sh &
```
- A nohup (no hang up) azt jelenti, hogy a folyamat nem kap SIGHUP jelet (ami a terminál bezárásakor küldődik), így tovább fut.
- A nohup a kimenetet alapértelmezetten egy nohup.out nevű fájlba írja a jelenlegi könyvtárban. Ezt átirányíthatod máshova is:
```Bash
nohup ./my_long_script.sh > /var/log/my_script_output.log 2>&1 &
```
- Folyamatok kezelése:
    - jobs: Kilistázza a jelenlegi shellben futó háttérfolyamatokat.
    - fg [job_number]: Előtérbe hozza a megadott háttérfolyamatot.
    - bg [job_number]: Háttérbe küld egy leállított folyamatot.
    - kill [PID]: Leállít (küld egy SIGTERM jelet) egy folyamatot a PID-je alapján.
    - kill -9 [PID]: Kényszerítetten leállít (küld egy SIGKILL jelet) egy folyamatot. Ezt csak végső esetben használd, mert nem ad lehetőséget a folyamatnak a tisztításra.

## Ütemezett Feladatok a ```cron``` segítségével

A cron egy démon (háttérben futó szolgáltatás) a Unix-szerű rendszereken, ami arra szolgál, hogy ütemezetten futtasson parancsokat vagy szkripteket meghatározott időközönként. Ez a kulcs az automatizáláshoz!

A cron feladatokat a crontab fájlban tároljuk. Minden felhasználónak van saját crontabja.

## A Crontab Szerkesztése
### Crontab szerkesztése:
```Bash
crontab -e
```
- Ez megnyitja a felhasználó crontab fájlját a kedvenc szövegszerkesztődben (általában nano vagy vim).
- Crontab bejegyzés formátuma:
- Minden sor a crontabban egy új ütemezett feladatot (cron job) definiál. A formátum a következő: ```perc óra nap_hónap_ban hónap nap_hét_ben parancs```
    - Perc (0-59)
    - Óra (0-23)
    - Hónap_napja (1-31)
    - Hónap (1-12, vagy jan, feb, stb.)
    - Hét_napja (0-7, 0 és 7 is vasárnap, 1 hétfő)
    - Parancs: Az a parancs vagy szkript, amit futtatni szeretnél.
- Speciális karakterek:
    - ```*```: Bármilyen értéket jelent. (Pl. * a perc helyén azt jelenti: minden percben.)
    - ```,```: Felsorolás. (Pl. 10,20,30 perc a 10., 20. és 30. percet jelenti.)
    - ```-```: Tartomány. (Pl. 9-17 óra 9 és 17 óra között.)
    - ```/```: Lépésköz. (Pl. */15 perc minden 15. percet jelenti.)

### Példák Crontab Bejegyzésekre
- Minden reggel 7:30-kor: ```30 7 * * * /home/felhasznalo/scripts/napi_backup.sh```
- Minden órában, az óra 0. és 30. percében: ```0,30 * * * * /home/felhasznalo/scripts/ellenorzo.sh```
- Minden hétfőn 20:00-kor: ```0 20 * * 1 /home/felhasznalo/scripts/heti_jelentes.sh```
- Minden 5. percben: ```*/5 * * * * /home/felhasznalo/scripts/log_rotate.sh```

### Fontos szempontok Cron feladatoknál:
- Teljes elérési utak: Mindig teljes elérési utat használj a parancsokhoz és a szkriptekhez a crontabban! A cron környezetben a PATH környezeti változó sokkal szűkebb lehet, mint a terminálban. Tehát ne csak my_script.sh-t írj, hanem /home/felhasznalo/scripts/my_script.sh-t. Ugyanez vonatkozik a szkripten belüli parancsokra is (pl. /usr/bin/cp a cp helyett).
- Kimenet kezelése: A cron jobok alapértelmezetten megpróbálják e-mailben elküldeni a kimenetüket (stdout és stderr) a felhasználónak. Ez gyakran nem kívánatos.
    - Kimenet eldobása (ha nem érdekel): ```0 7 * * * /path/to/my_script.sh > /dev/null 2>&1```
        - ```> /dev/null```: A standard kimenetet a "fekete lyukba" irányítja, azaz eldobja.
        - ```2>&1```: A standard hibakimenetet is a standard kimenetre irányítja (ami aztán szintén a /dev/null-ba megy).
    - Kimenet fájlba írása (ha naplózni szeretnéd): ```0 7 * * * /path/to/my_script.sh >> /var/log/my_script_cron.log 2>&1```
- Környezeti változók: A cron környezet minimalista. Ha a szkripted speciális környezeti változókat igényel, azokat állítsd be a szkript elején, vagy a crontab fájl tetején.
```Bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO="" # Nem küld e-mailt
```
- Szkript jogai: Győződj meg róla, hogy a szkripted futtatási engedéllyel rendelkezik (chmod +x).

### Crontab megtekintése és törlése

    Crontab tartalmának megjelenítése:
```Bash
crontab -l
```

Crontab törlése (minden ütemezett feladat törlése!):
```Bash
crontab -r
```
Légy rendkívül óvatos ezzel a paranccsal!


## Gyakorlati Feladatok
- long_running_task.sh:
    - Készíts egy szkriptet long_running_task.sh néven.
    - A szkript írjon ki egy sort a terminálra, hogy "Szkript indult: [aktuális dátum és idő]".
    - Várjon 10 másodpercet (sleep 10).
    - Írjon ki egy sort, hogy "Szkript befejeződött: [aktuális dátum és idő]".
    - Futtasd ezt a szkriptet a háttérben (&), és figyeld meg, hogy azonnal visszakapod az irányítást.
    - Futtasd a jobs parancsot.
    - Futtasd a szkriptet a háttérben nohup paranccsal, és irányítsd a kimenetet egy nohup_output.log fájlba.
```Bash
nohup ./long_running_task.sh > nohup_output.log 2>&1 &
```
Zárd be a terminált, majd nyisd meg újra, és ellenőrizd a nohup_output.log fájlt.

- daily_report.sh:
    - Készíts egy szkriptet daily_report.sh néven.
    - Ez a szkript írja ki a felhasználó nevét, a jelenlegi könyvtárat, a mai dátumot és a futó folyamatok számát (pl. ps -ef | wc -l) egy daily_report.log nevű fájlba, hozzáfűzve.
    - Add hozzá a szkripthez a shebang sort (#!/bin/bash).
    - Adj neki futtatási engedélyt (chmod +x).
    - Crontab feladat: Nyisd meg a crontabot (crontab -e). Add hozzá a daily_report.sh szkriptet úgy, hogy az minden percben lefusson a következő 5-10 percben (például * * * * * /home/felhasznalo/path/to/daily_report.sh).
        - FONTOS: Ne hagyd futni sokáig a minden perces feladatot, mert spameli a logot! Miután kipróbáltad, töröld a crontab bejegyzést (crontab -e, majd töröld a sort, vagy crontab -r ha csak ez az egy feladat van).
    - Figyeld meg a daily_report.log fájl növekedését.
    - Töröld a cron bejegyzést, miután meggyőződtél a működéséről.

---

## További Hasznos Eszközök és Tippek Bash Szkriptekhez

Ez a rész nem egy új témakört vezet be, hanem kiegészíti az eddigieket, és segít a mindennapi munkában, valamint a szkriptek finomhangolásában.
### Bemenet Olvasása: a read Parancs
- Bár korábban már találkoztunk vele, érdemes részletesebben is megnézni a read parancsot, amivel a felhasználótól tudsz bemenetet kérni.
    - read VALTOZO: Beolvassa a felhasználó által begépelt sort egy változóba.
    - read -p "Kérdés: " VALTOZO: A -p (prompt) kapcsolóval megjeleníthetsz egy kérdést, mielőtt a bemenetre vár.
    - read -s VALTOZO: A -s (silent) kapcsolóval elrejtheted a begépelt karaktereket, ami jelszavak bekérésénél hasznos.
    - read -t IDO_MASODPERCBEN VALTOZO: A -t (timeout) kapcsolóval időkorlátot állíthatsz be a bemenet olvasására. Ha letelik az idő, és a felhasználó nem írt be semmit, a read parancs hibakóddal tér vissza.

Példa:
```Bash
#!/bin/bash

read -p "Kérem a neved: " NEV
echo "Szia, $NEV!"

read -s -p "Kérem a jelszavad: " JELSZO
echo # Új sor a jelszó után, mivel a -s nem tesz
echo "A jelszavad: $JELSZO" # Ezt éles szkriptben soha ne írd ki!

if read -t 5 -p "Folytatja (igen/nem)? " VLASZ; then
    if [[ "$VLASZ" == "igen" ]]; then
        echo "Folytatjuk..."
    else
        echo "Megszakítva."
    fi
else
    echo "Nem érkezett válasz 5 másodpercen belül. Megszakítva."
fi
```

### Számítások (Aritmetikai Kifejezések)
A bash képes egyszerű matematikai műveleteket is végezni. Ezt a (( ... )) szintaxissal teheted meg.
```Bash
#!/bin/bash

a=10
b=5

osszeg=$(( a + b ))
echo "Összeg: $osszeg"

kulonbseg=$(( a - b ))
echo "Különbség: $kulonbseg"

szorzat=$(( a * b ))
echo "Szorzat: $szorzat"

hanyados=$(( a / b ))
echo "Hányados: $hanyados"

maradek=$(( a % b ))
echo "Maradék: $maradek"

# Növelés és csökkentés
(( a++ ))
echo "A növelve: $a"

(( b-- ))
echo "B csökkentve: $b"

# Összetettebb kifejezések
eredmeny=$(( (a + b) * 2 ))
echo "Összetett eredmény: $eredmeny"
```
Fontos: Ez csak egész számokkal működik. Ha lebegőpontos számításokra van szükséged, akkor külső parancsokra, például a bc (basic calculator) programra lesz szükséged.
```Bash
#!/bin/bash
# Lebegőpontos számítás
echo "scale=2; 10 / 3" | bc # Kimenet: 3.33
```

### Dátum és Idő Formázása
A date parancs rendkívül rugalmas a dátum és idő formázásában. A + jellel adhatod meg a formátumot.
- ```%Y```: Év (négy számjegy)
- ```%m```: Hónap (01-12)
- ```%d```: Hónap napja (01-31)
- ```%H```: Óra (24 órás formátum, 00-23)
- ```%M```: Perc (00-59)
- ```%S```: Másodperc (00-59)
- ```%F```: Teljes dátum (YYYY-MM-DD)
- ```%T```: Teljes idő (HH:MM:SS)

Példa:
```Bash
#!/bin/bash

mai_datum=$(date +%Y-%m-%d)
echo "Mai dátum: $mai_datum"

aktualis_ido=$(date +%H:%M:%S)
echo "Aktuális idő: $aktualis_ido"

teljes_timestamp=$(date +"%Y%m%d_%H%M%S")
echo "Teljes időbélyeg: $teljes_timestamp"

# A hét napja (név)
het_napja=$(date +%A)
echo "A hét napja: $het_napja"
```
Ezt gyakran használják naplófájlok vagy biztonsági mentések elnevezéséhez, hogy egyediek legyenek.

### Fájlmanipuláció: find, xargs
Ezek a parancsok rendkívül erőteljesek a fájlok keresésére és manipulálására.
- ```find```: Fájlok és könyvtárak keresése a fájlrendszerben számos kritérium alapján.
    - ```find . -name "*.txt"```: Keresi az összes .txt fájlt a jelenlegi könyvtárban és alkönyvtáraiban.
    - ```find /var/log -type f -mtime +7```: Keresi az összes normál fájlt a /var/log könyvtárban, amelyek módosítva lettek több mint 7 napja.
    - ```find . -size +10M```: Keresi a 10MB-nál nagyobb fájlokat.
- ```xargs```: Parancsok futtatása a standard bemenetként kapott elemekkel. Nagyon gyakran használják a find kimenetével.

Példa:
```Bash
#!/bin/bash

# Keresd meg az összes .log fájlt, ami nagyobb, mint 1MB, és írd ki a nevüket
find . -name "*.log" -size +1M

# Töröld az összes .bak kiterjesztésű fájlt a jelenlegi könyvtárban és alatta
# FIGYELEM: Óvatosan használd a rm-et!
# find . -name "*.bak" -print0 | xargs -0 rm

# Másolj minden .txt fájlt egy másik könyvtárba
# mkdir -p backup_txt_files
# find . -name "*.txt" -print0 | xargs -0 cp -t backup_txt_files/
```
- ```find ... -print0```: Null karakterrel (\0) választja el a kimenet elemeit, így a fájlnevekben lévő szóközök nem okoznak problémát.
- ```xargs -0```: A null karakterrel elválasztott bemenetet dolgozza fel. Ez a legbiztonságosabb módja a find és xargs kombinálásának.

### trap - Tisztítás (Cleanup)
Bár már beszéltünk róla a hibakezelésnél, érdemes megismételni, hogy a trap parancs milyen hasznos a szkriptekben lévő ideiglenes fájlok vagy könyvtárak automatikus törlésére, még akkor is, ha a szkript hibával lép ki, vagy a felhasználó megszakítja (Ctrl+C).
```Bash
#!/bin/bash
set -euo pipefail

# Létrehozunk egy ideiglenes könyvtárat
TEMP_DIR=$(mktemp -d) # mktemp -d létrehoz egy egyedi nevű ideiglenes könyvtárat
echo "Ideiglenes könyvtár: $TEMP_DIR"

# Beállítjuk a takarító függvényt
function cleanup() {
    echo "Takarítás: törlöm az ideiglenes könyvtárat ($TEMP_DIR)..."
    rm -rf "$TEMP_DIR"
    echo "Takarítás befejeződött."
}

# A szkript befejezésekor (EXIT) vagy megszakításakor (INT) futtassa a cleanup függvényt
trap cleanup EXIT
trap cleanup INT

# Itt történik a szkript fő logikája, ami ideiglenes fájlokat használhat
echo "Munka folyamatban..."
echo "Valami tartalom" > "$TEMP_DIR/temp_file.txt"
cat "$TEMP_DIR/temp_file.txt"
sleep 5 # Szimulálunk valamilyen munkát

echo "Szkript normálisan befejeződött."
```
Próbáld ki ezt a szkriptet úgy, hogy normálisan lefut, és úgy is, hogy Ctrl+C-vel megszakítod. Látni fogod, hogy a cleanup függvény mindkét esetben lefut.

## Gyakorlati Feladatok
- system_monitor.sh:
    - Írj egy szkriptet, ami kiírja a rendszer alapvető információit egy logfájlba, timestamp-pel ellátva.
    - A logfájl neve a dátumot tartalmazza, pl. monitor_2025-06-15.log.
    - A szkript írja a logfájlba:
        - Az aktuális dátumot és időt (pl. YYYY-MM-DD HH:MM:SS).
        - A szabad lemezterületet a gyökérkönyvtáron (df -h /).
        - A memória használatot (free -h).
        - A futó folyamatok számát (ps -ef | wc -l).
    - Futtasd ezt a szkriptet többször, és ellenőrizd a logfájlt.
    - Bónusz: Állítsd be cron-ban, hogy 5 percenként fusson le (majd ne felejtsd el törölni!).
- calculator.sh:
    - Készíts egy egyszerű számológép szkriptet, ami két számot és egy operátort (összeadás, kivonás, szorzás, osztás) fogad parancssori argumentumként.
    - Példa futtatás: ./calculator.sh 10 + 5
    - Használd a (( ... )) aritmetikai kifejezéseket.
    - Kezelje a 0-val való osztás esetét, és jelezzen hibát.
    - Használj if/elif/else struktúrát az operátor ellenőrzésére.
    - Hibakezelés: Ha nem pontosan 3 argumentumot kap, vagy az operátor érvénytelen, írjon ki súgót és lépjen ki hibával.

---

[Vissza](../main.md)

---
