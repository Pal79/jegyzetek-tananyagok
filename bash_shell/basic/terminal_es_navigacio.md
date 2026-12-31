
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

# Terminál és navigáció

## Mi az a Shell?

A `shell` (héj) egy parancsértelmező program. Gondolj rá úgy, mint egy fordítóra a géped és te közötted.  
Amikor beírsz egy parancsot a billentyűzeten (pl. `ls` vagy `cd`), az operációs rendszer (`Linux` vagy `macOS` esetén) nem közvetlenül érti azt.  
A `shell` az, ami lefordítja a beírt szöveges utasításaidat olyan parancsokká, amiket a rendszer végre tud hajtani.

Számos különböző `shell` létezik (pl. `zsh`, `fish`), de a `bash` (`Bourne-Again SHell`) a legelterjedtebb és alapértelmezett a legtöbb `Linux` disztribúción és `macOS`-en is. Ezért is érdemes ezt megtanulni.

## Mi az a Terminál (Terminal) vagy Konzol (Console)?

A terminál az az alkalmazás, amiben a shellt használod. Ez egy grafikus felületű program, ami lehetővé teszi, hogy szöveges parancsokat írj be, és lásd a parancsok kimenetét. Ha Windows-t használtál, gondolj rá úgy, mint a `Parancssor` (`Command Prompt`) vagy a PowerShell. Linuxon és macOS-en általában `Terminal` néven találod meg az alkalmazások között.

Amikor megnyitsz egy terminált, látsz egy parancssort (prompt), ami valahogy így néz ki:

```bash
user@hostname:~$
```

- **user**: A jelenlegi felhasználóneved.
- **hostname**: A számítógéped neve.
- **:~**: A jelenlegi könyvtárad. A `~` (`tilde`) a saját (home) könyvtáradat jelöli. Ez egy nagyon fontos és gyakran használt rövidítés!
- **$**: A prompt végét jelző karakter. Ha root felhasználóként vagy bejelentkezve (rendszergazda), akkor ez általában # lesz, jelezve, hogy kiemelt jogosultságaid vannak.

## Első Parancsok és Navigáció

Most, hogy tudjuk, mi a `shell` és a `terminál`, nézzünk meg néhány alapvető parancsot, amikkel el tudsz kezdeni mozogni a fájlrendszerben!

### `pwd` (`Print Working Directory`)
- Ez a parancs kiírja a jelenlegi könyvtárad teljes elérési útját.
- Próbáld ki: `pwd`
- Valószínűleg valami ilyesmit fogsz látni: `/home/felhasznalonev` (`Linux`on) vagy `/Users/felhasznalonev` (`macOS`-en).

### `ls` (`List`)
- Ez a parancs kilistázza a jelenlegi könyvtárban található fájlokat és alkönyvtárakat.
- Próbáld ki: `ls`
- Kapcsolók (Options) az `ls`-hez: A parancsokhoz gyakran adhatsz úgynevezett kapcsolókat vagy zászlókat (`options/flags`), amik módosítják a működésüket. Ezeket általában egy vagy két kötőjel (`-` vagy `--`) előzi meg.
    - **ls -l**: Hosszas listázás (`long listing format`). Több információt látsz: engedélyek, tulajdonos, méret, dátum.
        - `ls -l`
    - **ls -a**: Az összes fájlt listázza, beleértve a rejtett fájlokat is (amik ponttal kezdődnek, pl. `.bashrc`).
        - `ls -a`
    - **ls -h**: Emberi olvasható méretek (`human readable`). A fájlméreteket `KB`, `MB`, `GB` formában mutatja. Gyakran használjuk az `ls -l`-el együtt:
        - `ls -lh`
    - Több kapcsolót is kombinálhatsz, akár összevonva is: `ls -lah` vagy `ls -l -a -h`.

### `cd` (`Change Directory`)
- Ezzel a paranccsal tudsz mozogni a könyvtárak között.
- Abszolút útvonal: Az útvonal a gyökérkönyvtárból (`/`) indul.

```bash
cd /usr/local/bin
pwd
```

- Relatív útvonal: Az útvonal a jelenlegi könyvtáradhoz képest van megadva.

```bash
cd Dokumentumok/
# Vagy:
cd ~/Dokumentumok
```

- Fontos rövidítések a cd-hez:
    - **cd ..**: Egy szinttel feljebb lép a könyvtárhierarchiában (szülőkönyvtárba).
    - **cd .**: Marad a jelenlegi könyvtárban (nem csinál semmit, de néha hasznos lehet).
    - **cd ~**: Visszalép a saját (home) könyvtáradba.
    - cd: Ugyancsak visszalép a saját (home) könyvtáradba (ez a leggyorsabb).
    - **cd -**: Vissza az előzőleg látogatott könyvtárba. Nagyon hasznos!

## Gyakorlati Feladatok

- Nyiss meg egy terminált.
- Ellenőrizd a jelenlegi könyvtáradat a pwd paranccsal.
- Listázd ki a saját könyvtárad tartalmát a ls paranccsal.
- Lépj be a "Dokumentumok" (vagy "Documents") könyvtárba a cd paranccsal. Ha nincs ilyen, hozz létre egyet a mkdir Dokumentumok paranccsal (ezt majd a következő órán vesszük).
- Listázd ki a Dokumentumok könyvtár tartalmát.
- Lépj vissza a saját könyvtáradba a leggyorsabb módon.
- Lépj egy szinttel feljebb a könyvtárhierarchiában a cd .. paranccsal.
- Lépj vissza a saját könyvtáradba a cd - paranccsal.

---

[Vissza](../main.md)

---
