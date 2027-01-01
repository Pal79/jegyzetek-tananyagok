
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](./main.md)

---

# Követelményfájlok (requirements)

## Python követelményfájl létrehozása
Ez csak egy szöveges fájl, amely tartalmazza a Python-projekthez szükséges összes modult. Navigáljunk a Python projektkönyvtárába, és hozzunk létre egy új **requirements.txt** dokumentumot, majd mentsük el ugyanabba a könyvtárba, mint a projekthez tartozó .py-fájlok.

A Python **requirements.txt** fájlt közvetlenül a parancssorból is létre lehet hozni:

```bash
pip freeze > requirements.txt
```

A **pip freeze** megjeleníti az összes telepített Python modul listáját a hozzájuk tartozó verziókkal együtt.

## Modulok hozzáadása a Python követelményfájlhoz
Most, hogy létrehoztunk a **requirements.txt** fájlt, ideje elkezdeni néhány modul hozzáadását! Első lépésként nyissuk meg a szöveges dokumentumot, és adjuk hozzá a telepíteni kívánt modulok nevét.

Például, ha a **tensorflow** könyvtárat szeretnénk telepíteni a projektbe, beírjuk a **tensorflow**-t a saját sorába a kívánt verzióval együtt. Írjunk be egy példát az újonnan létrehozott **requirements.txt** fájlba:

```bash
tensorflow==2.3.1
uvicorn==0.12.2
fastapi==0.63.0
```

## Python-csomagok telepítése követelményfájlból
Most, hogy a **requirements.txt** be van állítva, vessünk egy pillantást a csomagok telepítésére. Ehhez a **pip** csomagkezelőt fogjuk használni.

A **pip** segédprogram Python-csomagok telepítésére, frissítésére és eltávolítására szolgál és Python virtuális környezetek kezelésére és egyebekre.

Az indításhoz nyissunk meg egy terminált vagy egy parancssort, és keressük meg a Python-projekt könyvtárát. Ha ott van, írjuk be a következő parancsot:

```bash
pip install -r requirements.txt
```

Ez telepíti a **requirements.txt**-ben felsorolt ​​összes modult a projektkörnyezetünkbe.

```bash
Successfully installed absl-py-1.0.0 astunparse-1.6.3 cachetools-4.2.4 certifi-2021.10.8 charset-normalizer-2.0.9 click-7.1.2 fastapi-0.63.0 gast-0.3.3 google-auth-2.3.3 google-auth-oauthlib-0.4.6 google-pasta-0.2.0 grpcio-1.42.0 h11-0.12.0 h5py-2.10.0 idna-3.3 importlib-metadata-4.8.2 keras-preprocessing-1.1.2 markdown-3.3.6 numpy-1.18.5 oauthlib-3.1.1 opt-einsum-3.3.0 protobuf-3.19.1 pyasn1-0.4.8 pyasn1-modules-0.2.8 pydantic-1.8.2 requests-2.26.0 requests-oauthlib-1.3.0 rsa-4.8 six-1.16.0 starlette-0.13.6 tensorboard-2.7.0 tensorboard-data-server-0.6.1 tensorboard-plugin-wit-1.8.0 tensorflow-2.3.1 tensorflow-estimator-2.3.0 termcolor-1.1.0 typing-extensions-4.0.1 urllib3-1.26.7 uvicorn-0.12.2 werkzeug-2.0.2 wheel-0.37.0 wrapt-1.13.3 zipp-3.6.0
```

Célszerű új környezetet beállítani, mielőtt csomagokat telepítenénk a **requirements.txt** fájllal.

Ha valamilyen okból el kell távolítanunk egy modult, használjuk ugyanazt a parancsot, de az **uninstall** kulcsszóval az **install** helyett. Ezenkívül használjuk az **update**-t a telepítés helyett a korábban telepített Python-csomagok frissítéséhez.

## Python követelményfájl karbantartása
Ha valamikor egy **requirements.txt** fájlt hoztunk létre, de valamilyen okból nem sikerült karbantartanunk, akkor következőképpen tehetjük meg:

1. lépés: Adjuk meg az elavult csomagok listáját:

```bash
pip list --outdated
```

Kimenet:

```bash
Package              Version Latest Type                                                                                                                                                                     -------------------- ------- ------ -----                                                                                                                                                                    click                7.1.2   8.0.3  wheel                                                                                                                                                                    fastapi              0.63.0  0.70.0 wheel                                                                                                                                                                    gast                 0.3.3   0.5.3  wheel                                                                                                                                                                    h5py                 2.10.0  3.6.0  wheel                                                                                                                                                                    numpy                1.18.5  1.21.4 wheel                                                                                                                                                                    pip                  20.0.2  21.3.1 wheel                                                                                                                                                                    setuptools           44.0.0  59.5.0 wheel                                                                                                                                                                    starlette            0.13.6  0.17.1 wheel                                                                                                                                                                    tensorflow           2.3.1   2.7.0  wheel                                                                                                                                                                    tensorflow-estimator 2.3.0   2.7.0  wheel                                                                                                                                                                    uvicorn              0.12.2  0.15.0 wheel
```

2. lépés: Frissítsük a szükséges csomagot:

```bash
pip install -U PackageName
```

Példaként frissítsük a fastapit:

```bash
pip install -U fastapi
```

Kimenet:

```bash
Successfully installed anyio-3.4.0 fastapi-0.70.0 sniffio-1.2.0 starlette-0.16.0
```

A pip install -U -r **requirements.txt** fájllal is lehet mindent frissíteni.

3. lépés: Ellenőrizzük, hogy az összes teszt sikeres-e.

4. lépés: Futtassuk a **pip freeze > requirements.txt** fájlt a Python követelményfájl frissítéséhez.

5. lépés: Futtassuk a **git commit** és a **git push** parancsot az éles ágra.

Ha ellenőriznünk kell a hiányzó függőségeket, ezt a következő paranccsal tehetjük meg:

```bash
python -m pip check
```

Kimenet:

```bash
No broken requirements found.
```

## Python követelményfájl létrehozása a fejlesztés után
Bár manuálisan is létrehozható, jó gyakorlat a **pipreqs** modul használata. Az importált adatok átvizsgálására és egy Python követelményfájl létrehozására szolgál.

A dokumentáció szerint a telepítés után a következő paranccsal:

```bash
pip install pipreqs
```

A parancssorban a **pipereqs** futtatása automatikusan létrehoz egy **requirements.txt** fájlt:

```bash
$ pipreqs /home/project/location
Successfully saved requirements file in   /home/project/location/requirements.txt
```

### Miért érdemes Python követelményfájlt használni?
Hozzunk létre egy Python **requirements.txt** fájlt egy új adattudományi projekt indításakor. Mindig jó ötlet egyet beépíteni a projektbe, különösen a verziókezeléssel összefüggésben.

A Python követelményfájlok használata a Python fejlesztésének bevált gyakorlatai közé tartozik. Jelentősen csökkenti a különböző könyvtárak kezelésének és felügyeletének szükségességét. A könyvtári függőségek egy helyről történő kezelése egyszerűbbé, kényelmesebbé és gyorsabbá teszi. Segít abban, hogy minden szervezett és egyszerű legyen minden érintett számára.

Összehasonlítva azzal, hogy a függőségi útvonalak listáját minden alkalommal beillesztjük a parancssorba, amikor telepíteni vagy frissíteni kívánjuk őket, ez megkönnyíti a Python-alkalmazások telepítését egy másik rendszerre. Ez egy nagyszerű módja annak, hogy megbizonyosodjunk arról, hogy minden szükséges függőség telepítve van a projekthez.

Ezenkívül a GitHub automatizált sebezhetőségi riasztásokat biztosít az adattárban lévő függőségekről. Ha feltöltjük a **requirements.txt** fájlt a kóddal, a GitHub ellenőrzi az esetleges ütközéseket, és figyelmeztetést küld a rendszergazdának, ha ilyet észlel. Akár automatikusan is feloldhatjuk a sebezhetőséget!

### A Python követelményfájl használatának bevált gyakorlatai
Számos bevált módszert kell követni a Python **requirements.txt** fájl használatával kapcsolatban:
- Mindig használjuk a **pip freeze** parancsot a projekt virtuális környezetébe telepített Python-modulok és csomagok listájának létrehozásához. Ez biztosítja, hogy a lista naprakész és pontos legyen.
- Csak azokat a Python modulokat és csomagokat soroljuk fel, amelyekre a projektnek szüksége van. Ne adjunk meg szükségtelen modulokat vagy csomagokat, mert ez a .txt fájlt felduzzasztja és nehezen olvashatóvá teszi. Ez is az erőforrások pazarlása.
- Mentsük el a Python **requirements.txt** fájlt a projekt forráskód-tárába, hogy más fejlesztők könnyedén telepíthessék az összes Python-modult és -csomagot, amikor klónozzák vagy megnézik a projektet.
- A **pip install -r requirements.txt** paranccsal telepíthetjük a **requirements.txt** fájlban felsorolt ​​összes Python-modult és csomagot. Ez időt és erőfeszítést takarít meg.
- Tartsuk naprakészen és pontosan a **requirements.txt** fájlokat. Ez biztosítja, hogy a projekt mindig a Python modulok és csomagok legújabb verzióit használjuk.

---

[Vissza](./main.md)

---
