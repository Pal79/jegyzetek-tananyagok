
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

# Feltételes utasítások: az `if`
- Az `if` utasítás a programozásban azt jelenti: "Ha ez a feltétel igaz, akkor tedd ezt; különben (esetleg) tedd azt."
- A bashben az `if` szintaxisa a következő:

```bash
if [ feltétel ]; then
    # Parancsok, amik akkor futnak le, ha a feltétel IGAZ
fi
```
- `if [ feltétel ]`; then: Ez indítja a feltételes blokkot.
- `fi`: Ez zárja a feltételes blokkot (az if visszafelé írva).

## Feltételek írása (`[]` és `[[]]`)
- A feltételeket általában a `[` és `]` (vagy `[[` és `]]`) zárójelek közé tesszük. Fontos, hogy szóközök legyenek a zárójelek és a feltétel között!
- `[ és ] (teszt parancs)`: Ez egy hagyományos parancs a bashben.

```bash
if [ "$nev" = "Béla" ]; then
    echo "Szia, Béla!"
fi
```

- `[[ és ]] (kiterjesztett teszt)`: Ez egy bash specifikus kiterjesztés, és általában ez az ajánlott forma, mert rugalmasabb és biztonságosabb a stringek és minták kezelésében.

 ```bash
if [[ "$nev" == "Béla" ]]; then # A '==' itt preferált, de az '=' is működik
echo "Szia, Béla!"
fi
```

- Ezen a szinten mindkettővel találkozni fogsz, de próbáljuk meg a `[[ ... ]]` formát használni, ahol lehet.

## Gyakori feltétel operátorok
### String összehasonlítás
- `=` vagy `==`: Egyenlő

```bash
nev="Péter"
if [[ "$nev" == "Péter" ]]; then
    echo "A név Péter."
fi
```

- `!=`: Nem egyenlő

```bash
szin="piros"
if [[ "$szin" != "kék" ]]; then
    echo "A szín nem kék."
fi
```

- `-z` string: Igaz, ha a string üres (`zero length`).

```bash
valtozo=""
if [[ -z "$valtozo" ]]; then
    echo "A változó üres."
fi
```

- `-n` string: Igaz, ha a string nem üres (`non-zero length`).

```bash
valtozo="valami"
if [[ -n "$valtozo" ]]; then
    echo "A változó nem üres."
fi
```

### Számszerű összehasonlítás (integer comparison)
Számok összehasonlításakor nem az `=`, `!=` jeleket használjuk, hanem speciális operátorokat!
- `-eq`: Egyenlő (`equal`)

```bash
szam=10
if [[ "$szam" -eq 10 ]]; then
    echo "A szám 10."
fi
```

- `-ne`: Nem egyenlő (`not equal`)
- `-gt`: Nagyobb, mint (`greater than`)
- `-ge`: Nagyobb vagy egyenlő, mint (`greater than or equal`)
- `-lt`: Kisebb, mint (`less than`)
- `-le`: Kisebb vagy egyenlő, mint (`less than or equal`)

- Példa:

```bash
#!/bin/bash

# Parancssori argumentumként kapott szám
if [[ "$#" -eq 0 ]]; then
    echo "Kérlek adj meg egy számot argumentumként."
    exit 1 # Kilépés hibakóddal
fi

szam=$1 # Az első parancssori argumentum

if [[ "$szam" -gt 0 ]]; then
    echo "$szam pozitív."
elif [[ "$szam" -lt 0 ]]; then # 'elif' = else if (különben ha)
    echo "$szam negatív."
else
    echo "$szam nulla."
fi
```

- Futtatás: `./szam_ellenorzo.sh 5`, `./szam_ellenorzo.sh -3`, `./szam_ellenorzo.sh 0`

### Fájl és könyvtár feltételek
Nagyon gyakran használjuk ezeket a szkriptekben:
- `-f` fájl: Igaz, ha a fájl létezik és egy normál fájl (nem könyvtár).
- `-d` könyvtár: Igaz, ha a könyvtár létezik és egy könyvtár.
- `-e` fájl_vagy_konyvtar: Igaz, ha a fájl vagy könyvtár létezik.
- `-r` fájl: Igaz, ha a fájl olvasható.
- `-w` fájl: Igaz, ha a fájl írható.
- `-x` fájl: Igaz, ha a fájl végrehajtható.

- Példa:

```bash
#!/bin/bash

FAJLNEV="teszt_fajl.txt"
KONYVTARNEV="teszt_konyvtar"

if [[ -f "$FAJLNEV" ]]; then
    echo "$FAJLNEV létezik és fájl."
else
    echo "$FAJLNEV nem létezik vagy nem fájl."
fi

if [[ -d "$KONYVTARNEV" ]]; then
    echo "$KONYVTARNEV létezik és könyvtár."
else
    echo "$KONYVTARNEV nem létezik vagy nem könyvtár."
fi
```

### `if-else` és `elif`
- `if-else`: Ha van egy alternatív cselekvés, amit akkor kell végrehajtani, ha a feltétel hamis.

```bash
if [ feltétel ]; then
    # Ha igaz
else
    # Ha hamis
fi
```

### `elif` (`else if`): Ha több feltételt is ellenőrizni szeretnél egymás után. A `shell` az első igaz feltétel blokkját hajtja végre, majd kilép az `if` struktúrából.

```bash
if [ feltétel1 ]; then
    # Ha az 1. igaz
elif [ feltétel2 ]; then
    # Ha az 1. hamis ÉS a 2. igaz
elif [ feltétel3 ]; then
    # Ha az 1. és 2. hamis ÉS a 3. igaz
else
    # Ha egyik sem igaz
fi
```

## Logikai Operátorok
Több feltételt is összevonhatsz logikai operátorokkal.
- `&&` (AND): Igaz, ha mindkét feltétel igaz.

```bash
if [[ -f "config.txt" && -r "config.txt" ]]; then
    echo "A config.txt fájl létezik és olvasható."
fi
```

- `||` (OR): Igaz, ha legalább az egyik feltétel igaz.

```bash
if [[ "$nap" == "szombat" || "$nap" == "vasarnap" ]]; then
    echo "Hétvége van!"
fi
```

- `!` (NOT): Negálja a feltételt (igazból hamisat, hamisból igazat csinál).

```bash
if [[ ! -d "backup" ]]; then
    echo "A backup könyvtár nem létezik, létrehozom..."
    mkdir backup
fi
```

## Gyakorlati Feladatok
- Hozd létre a `check_file.sh` szkriptet.
    - Kérj be egy fájlnevet a felhasználótól (pl.: `read -p "Kérem egy fájl nevét: " FNEV`).
    - Ellenőrizd:
        - Ha a fájl létezik (`-e`).
        - Ha létezik és olvasható (`-r`).
        - Ha létezik és végrehajtható (`-x`).
    - Írj ki megfelelő üzeneteket minden egyes ellenőrzés után.
    - Példa kimenet:

```bash
A fajl.txt letezik.
A fajl.txt olvashato.
A fajl.txt NEM vegrehajthato.
```

- Módosítsd a `welcome_user.sh` szkriptet az előző leckéből.
    - Ha a felhasználó nem ad meg parancssori argumentumot (azaz `$#` nulla), akkor kérje be a nevét a `read` paranccsal.
    - Ha megadja a nevét parancssori argumentumként, akkor használja azt.
    - A szkript mindig köszönjön a felhasználónak a nevével.
    - Tipp: Használj `if [[ "$#" -eq 0 ]]; then ... else ... fi` szerkezetet.
- Írj egy `age_checker.sh` szkriptet.
    - Kérjen be egy életkort a felhasználótól.
    - Ha az életkor kisebb mint 18, írja ki: "Ön még kiskorú."
    - Ha az életkor 18 és 65 között van (beleértve a 18-at és a 65-öt), írja ki: "Ön felnőtt."
    - Ha az életkor nagyobb, mint 65, írja ki: "Ön nyugdíjas korú."
    - Hibakezelés: Ha a felhasználó nem számot ad meg, vagy üresen hagyja, jelezzen hibát. (Ezt a `[[ "$kor" =~ ^[0-9]+$ ]]` regex-szel lehet ellenőrizni, ha számról van szó. Ezt később fogjuk tanulni, de most megadhatod, hogy ellenőrizzük, hogy üres-e a string.)

---

[Vissza](../main.md)

---
