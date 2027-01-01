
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

# Flask

## Telepítés

### Python verzió
Javasolt a Python legújabb verziójának a használata.

A Flask a Python 3.8-as és újabb verzióit támogatja.

### Dependencies (Függőségek)
Ezek a disztribúciók automatikusan telepítésre kerülnek a Flask telepítésekor.
- A [Werkzeug](#werkzeug) a WSGI-t, a szabványos Python interfészt valósítja meg az alkalmazások és szerverek között.
- A [Jinja](#jinja) egy sablonnyelv, amely megjeleníti az alkalmazás által kiszolgált oldalakat.
- A [MarkupSafe](#markupsafe) a Jinja-val érkezik. Megszökik a nem megbízható beviteltől a sablonok megjelenítésekor, hogy elkerülje az injekciós támadásokat.
- Az [ItsDangerous](#itsDangerous) biztonságosan aláírja az adatokat, hogy biztosítsa azok integritását. Ez a Flask munkamenet-sütijének védelmére szolgál.
- A [Click](#click) egy keretrendszer parancssori alkalmazások írására. Ez biztosítja a flask parancsot, és lehetővé teszi egyéni felügyeleti parancsok hozzáadását.
- A [Blinker](#blinker) támogatja a jeleket.

### Opcionális függőségek
Ezek a disztribúciók nem települnek automatikusan. A Flask észleli és használja őket, ha telepíti őket.
- A [python-dotenv](#pythonDotenv) lehetővé teszi a dotenv környezeti változóinak támogatását a flask parancsok futtatásakor.
- A [Watchdog](#watchdog) gyorsabb és hatékonyabb újratöltőt biztosít a fejlesztői szerver számára.

### greenlet
Dönthetünk úgy, hogy gevent vagy eventlet-et használunk az alkalmazáshoz. Ebben az esetben greenlet>=1.0 szükséges. PyPy használatakor PyPy>=7.3.7 szükséges.

Ezek nem a minimálisan támogatott verziók, csak az első verziókat jelzik, amelyek a szükséges funkciókat hozzáadták. Használjuk mindegyik legújabb verzióját.

### Virtual Environments (Virtuális környezetek)
Használjunk virtuális környezetet a projekt függőségek kezeléséhez, mind a fejlesztés, mind a termelés során.

Milyen problémát old meg egy virtuális környezet? Minél több Python-projektje van, annál valószínűbb, hogy a Python-könyvtárak különböző verzióival, vagy akár magával a Python-nal kell dolgoznunk. Az egyik projekthez tartozó könyvtárak újabb verziói megszakíthatják a kompatibilitást egy másik projektben.

A virtuális környezetek Python-könyvtárak független csoportjai, projektenként egy-egy. Az egyik projekthez telepített csomagok nem érintik a többi projektet vagy az operációs rendszer csomagjait.

A Python a **venv** modullal együtt érkezik a virtuális környezetek létrehozásához.

##### Környezet létrehozása
Hozzunk létre egy projektmappát és egy `.venv` mappát a következőkben:

| macOS / Linux | Windows |
| :------------ | :------ |
| $ mkdir myproject<br/>$ cd myproject<br/>$ python3 -m venv .venv | > mkdir myproject<br/>> cd myproject<br/>> py -3 -m venv .venv |

##### Környezet aktiválása
Mielőtt a projekten dolgoznánk, aktiváljuk a megfelelő környezetet:

| macOS / Linux | Windows |
| :------------ | :------ |
| $ . .venv/bin/activate | > .venv\Scripts\activate |

A shell prompt megváltozik, és megjeleníti az aktivált környezet nevét.

### Flask telepítése

Az aktivált környezetben használjuk a következő parancsot a Flask telepítéséhez:

```bash
$ pip install Flask
```

## Gyors indítás

### Minimális alkalmazás létrehozása
Egy minimális Flask alkalmazás valahogy így néz ki:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

Szóval mit csinál ez a kód?
1. Először a **Flask** osztályt importáltuk. Ennek az osztálynak egy példánya lesz a WSGI alkalmazásunk.
1. Ezután létrehozzuk ennek az osztálynak egy példányát. Az első argumentum az alkalmazás moduljának vagy csomagjának neve. A `__name__` egy kényelmes parancsikon erre, amely a legtöbb esetben megfelelő. Erre azért van szükség, hogy a Flask tudja, hol keresse az erőforrásokat, például a sablonokat és a statikus fájlokat.
1. Ezután a **route()** dekorátorral megmondjuk a Flask-nak, hogy melyik URL-címen kell aktiválni a funkciónkat.
1. A függvény azt az üzenetet adja vissza, amelyet meg akarunk jeleníteni a felhasználó böngészőjében. Az alapértelmezett tartalomtípus a HTML, így a karakterláncban lévő HTML-t a böngésző jeleníti meg.

Mentsük el `hello.py` vagy valami hasonló néven. Ügyeljünk arra, hogy ne hívjuk meg az alkalmazást a `flask.py` fájlban, mert ez ütközne magával a Flask-val.

Az alkalmazás futtatásához használjuk a `flask` vagy a `python -m flask` parancsot. Az `--app` kapcsolóval meg kell adni a Flask-nak, hogy hol van az alkalmazás.

```python
$ flask --app hello run
 * Serving Flask app 'hello'
 * Running on http://127.0.0.1:5000 (Press CTRL+C to quit)
```

##### Alkalmazásfelderítési viselkedés
Ha a fájl neve `app.py` vagy `wsgi.py`, akkor nem kell az `--app`-ot használnunk. További részletekért lásd: [Parancssori interfész](#commandLineInterface).

Ez elindít egy nagyon egyszerű beépített szervert, amely elég jó a teszteléshez, de valószínűleg nem az, amit a termelésben használni szeretne. A telepítési lehetőségekért lásd: [Telepítés élesre](#deployingToProduction).

Most lépjünk a *http://127.0.0.1:5000/* oldalra, és látnunk kell a hello world üdvözlést.

Ha egy másik program már használja az 5000-es portot, akkor az `OSError: [Errno 98]` vagy az `OSError: [WinError 10013]` üzenet jelenik meg, amikor a kiszolgáló megpróbál elindulni. Ennek kezeléséhez lásd a már [használatban lévő címet](#addressAlreadyInUse).

##### Külsőleg látható szerver
Ha futtatjuk a kiszolgálót, észre fogjuk venni, hogy a kiszolgáló csak a saját számítógépről érhető el, a hálózaton belül másról nem. Ez az alapértelmezett, mert hibakeresési módban az alkalmazás felhasználója tetszőleges Python-kódot futtathat a számítógépen.

Ha le van tiltva a hibakereső, vagy megbízunk a hálózat felhasználóiban, a szervert nyilvánosan elérhetővé tehetjük a `--host=0.0.0.0` parancssorba való hozzáadásával:

```bash
$ flask run --host=0.0.0.0
```

Ez arra utasítja az operációs rendszert, hogy figyeljen az összes nyilvános IP-címen.

## Hibakeresési mód
A `flask run` parancs többre képes, mint a fejlesztőkiszolgáló elindítása. A hibakeresési mód engedélyezésével a szerver automatikusan újratöltődik, ha a kód megváltozik, és interaktív hibakeresőt jelenít meg a böngészőben, ha egy kérés közben hiba történik.

![flask_001.png](../pictures/python/flask_001.png)

---

[Vissza](./main.md)

---
