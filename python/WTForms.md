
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

# WTForms

---

<details>
<summary>API</summary>

---

<details>
<summary>Forms</summary>

---

> Az űrlapok biztosítják a legmagasabb szintű API-t a WTForms-ban. Tartalmazzák a meződefiníciókat, a delegált érvényesítést, a bemeneti adatokat, összesítik a hibákat, és általában mindent összefogó ragasztóként funkcionálnak.

<details>
<summary>A Form Osztály</summary>

---

```
class wtforms.form.Form
    Deklaratív Form alaposztály
```

##### Felépítése (Construction)

```
__init__(formdata=None, obj=None, prefix="", data=None, meta=None, **kwargs)
```

##### Paraméterek:

- **formdata** - Az ügyféltől származó bemeneti adatok, általában request.form vagy azzal egyenértékű. Egy „többszörös” felületet kell biztosítania egy adott kulcs értékeinek listájához, például a Werkzeug, a Django és a WebOb értékeinek listájához.
- **obj** - A meglévő adatok gyűjtése az objektum attribútumaiból, amelyek megfelelnek az űrlapmező attribútumainak. Csak akkor használható, ha nem adják át a formátumadatokat.
- **prefix** - Ha meg van adva, akkor minden mező neve előtt az érték szerepel. Ez több űrlap megkülönböztetésére szolgál egyetlen oldalon. Ez csak az egyező bemeneti adatok HTML-nevét érinti, a meglévő adatok egyeztetésének Python-nevét nem.
- **data** - Meglévő adatok vétele a kulcsokból ebben a diktálásban, amely megfelel az űrlapmező attribútumainak. Az obj elsőbbséget élvez, ha egyező attribútuma is van. Csak akkor használható, ha nem adják át a formátumadatokat.
- **meta** - Az űrlap metapéldányán felülírandó attribútumok parancsa.
- **extra_filterek** - Egy diktált leképezési mező attribútumneveket a futtatandó extra szűrőfüggvények listájához. Az extra szűrők a mező létrehozásakor átadott szűrők után futnak. Ha az űrlapon szűrő_<mezőnév> szerepel, akkor ez az utolsó extra szűrő.
- **kwargs** - Egyesített adatokkal, hogy lehetővé tegye a meglévő adatok paraméterként történő átadását. Felülír minden duplikált kulcsot az adatokban. Csak akkor használható, ha nem adják át a formátumadatokat.

> Űrlap inicializálása. Ez általában az alkalmazásban lévő nézet/vezérlő kontextusában történik. Az űrlap összeállításakor a mezők kitöltik a bemenetüket a formdata, az obj és a kwargs alapján.

> Megjegyzés: A háttértár objektumokat és a kwargokat is elvárják, hogy az értékek már kényszerített adattípusok legyenek. A WTForms nem ellenőrzi a bejövő objektumadatok típusait, és nem kényszeríti ki őket, mint a formdata esetében, mivel ezek az adatok alapértelmezettek, vagy az űrlap által képviselt háttértárból származó adatok. További információért tekintse meg az Űrlapok használatáról szóló részt.

##### Tulajdonságok (Properties)

> <a name="form-data"></a>**data**
   > Az egyes mezők adatait tartalmazó diktátum.
   > Ne feledje, hogy ez minden alkalommal generálódik, amikor hozzáfér az ingatlanhoz, ezért óvatosan kell eljárni a használat során, mivel nagyon költséges lehet, ha ismételten hozzáfér. Általában akkor használatos, ha az űrlapon lévő összes adatot meg kell ismételni. Ha csak az ismert mezők adataihoz kell hozzáférnie, használja a form.<field>.data-t, ne ezt a proxy tulajdonságot.

> <a name="form-errors"></a>**errors**
   > Egy diktatúra, amely minden mezőhöz hibalistát tartalmaz. Üres, ha az űrlap nincs érvényesítve, vagy nem volt hiba.
   > Ha jelen van, a None kulcs a form_errors tartalmát tartalmazza.

> **form_errors**
   > Űrlapszintű hibák listája. Ezek olyan hibák, amelyek nem egy adott területet érintenek, hanem a teljes formai konzisztenciát. Ezeket a hibákat gyakran a validate() felülbírálásakor állítják be.

> **meta**
   > Ez egy olyan objektum, amely különféle konfigurációs lehetőségeket tartalmaz, valamint lehetőséget ad az űrlap viselkedésének testreszabására. Tekintse meg az osztály Meta dokumentumát, ha többet szeretne megtudni arról, hogy mit lehet személyre szabni az osztály Meta beállításaival.

##### Metódusok (Methods)

> **validate**(extra_validators=Nincs)
   > Érvényesítse az űrlapot úgy, hogy minden mezőben meghívja a validte parancsot. Igaz értéket ad vissza, ha az érvényesítés sikeres.
   > Ha az űrlap érvényesít_<mezőnév> metódust definiál, akkor az a mező érvényesítésének további érvényesítőjeként lesz hozzáfűzve.
   > **Paraméterek: extra_validators** – A mezőnevek leképezése a futtatandó extra érvényesítő metódusok listájára. A további érvényesítők a mező létrehozásakor átadott érvényesítők után futnak. Ha az űrlapon érvényes_<mezőnév> szerepel, akkor ez az utolsó extra érvényesítő.

##### populate_obj(obj)

> Feltölti az átadott obj attribútumait az űrlap mezőiből származó adatokkal.
   > Megjegyzés: Ez egy pusztító művelet; A mezővel azonos nevű attribútumok felülíródnak. Óvatosan használja.
   > Ennek egyik gyakori használata a profilnézet szerkesztése:

```
def edit_profile(request):
    user = User.objects.get(pk=request.session['userid'])
    form = EditProfileForm(request.POST, obj=user)

    if request.POST and form.validate():
        form.populate_obj(user)
        user.save()
        return redirect('/home')
    return render_to_response('edit_profile.html', form=form)
```

   > A fenti példában, mivel az űrlap nincs közvetlenül a felhasználói objektumhoz kötve, nem kell attól tartanod, hogy bármilyen piszkos adat kerül oda, amíg nem áll készen az áthelyezésre.
   
##### __iter__()

> Iterálja az űrlapmezőket a létrehozási sorrendben.

```
{% for field in form %}
    <tr>
        <th>{{ field.label }}</th>
        <td>{{ field }}</td>
    </tr>
{% endfor %}
```

##### __contains__(name)

> Igaz értéket ad vissza, ha a megnevezett mező tagja ennek az űrlapnak.

</details>

<details>
<summary>Meghatározó Form-ok (Defining Forms)</summary>

---

> Egy űrlap meghatározásához létre kell hozni a Form alosztályát, és deklaratív módon osztályattribútumként definiálni a mezőket:

```
class MyForm(Form):
    first_name = StringField('First Name', validators=[validators.input_required()])
    last_name  = StringField('Last Name', validators=[validators.optional()])
```

> A mezőnevek bármilyen érvényes python azonosítót tartalmazhatnak, a következő korlátozásokkal:

- A mezőnevek megkülönböztetik a kis- és nagybetűket.
- A mezőnevek nem kezdődhetnek „_” karakterrel (aláhúzás)
- A mezőnevek nem kezdődhetnek „validate” szóval

##### Űrlap öröklődés (Form Inheritance)

> Az űrlapok szükség szerint más űrlapokat is besorolhatnak. Az új űrlap tartalmazza a szülőűrlap összes mezőjét, valamint az alosztályban meghatározott új mezőket. Az alosztályon újra felhasznált mezőnév azt eredményezi, hogy az új definíció eltakarja az eredetit.

```
class PastebinEdit(Form):
    language = SelectField('Programming Language', choices=PASTEBIN_LANGUAGES)
    code     = TextAreaField()

class PastebinEntry(PastebinEdit):
    name = StringField('User Name')
```

##### Soron belüli érvényesítők és szűrők (In-line Validators and Filters)

> Annak érdekében, hogy egyéni érvényesítést biztosítson egyetlen mezőhöz anélkül, hogy egyszer használatos érvényesítőt kellene írnia, az érvényesítés soron belül definiálható egy metódus meghatározásával a validate_fieldname konvencióval:

```
class SignupForm(Form):
    age = IntegerField('Age')

    def validate_age(form, field):
        if field.data < 13:
            raise ValidationError("We're sorry, you must be 13 or older to register")
```

> Ugyanez az elv vonatkozik a filter_fieldname konvenciójú szűrőkre is:

```
class SignupForm(Form):
    name = StringField('name')

    def filter_name(form, field):
        return field.strip()

```

> Vegye figyelembe, hogy a szűrők az alapértelmezett és a bejövő adatok feldolgozása után, de az érvényesítés előtt kerülnek alkalmazásra.

</details>

<details>
<summary>Űrlapok használata (Using Forms)</summary>

---

> Egy űrlapot leggyakrabban a vezérlőkódban építenek fel egy művelet kezelésére, a keretrendszer űrlapadat-burkolójával a konstruktornak, és opcionálisan egy ORM-objektummal. Egy tipikus nézet így kezdődik:

```
def edit_article(request):
    article = Article.get(...)
    form = MyForm(request.POST, article)
```

> Egy tipikus CRUD nézetben a felhasználó olyan objektumot szerkeszt, amelynek különböző mezőinek frissítésére van szükség. Az űrlapon a frissítendő mezőket és az érvényesítési szabályokat leíró mezők szerepelnének, ahol a mezők attribútumnevei megegyeznek az objektumon lévő attribútumnevekkel. Az Űrlap második paramétere, az obj paraméter az űrlap alapértelmezéseinek kitöltésére szolgál a kezdeti nézetben.

---

> :memo: **Megjegyzés:**
   > Bár adatforrásként egy objektumot adtunk át, ezeket az objektumadatokat csak akkor használjuk fel, ha nincsenek POST adatok. Ha egyáltalán van POST adat, akkor az objektumadatok figyelmen kívül maradnak. Ez a biztonság és a következetesség érdekében történik.
   > Ez a minta többnyire kényelmi szempont, mivel a legtöbb alkalmazásvezérlő nem különíti el a GET és a POST kéréseket külön nézeti metódusokra.

---

> A megszerkesztett űrlap ezután bármilyen bemeneti adatot érvényesíthet, és hibákat generálhat, ha érvénytelen. Az érvényesítési minta a nézetben általában így néz ki:

```
if request.POST and form.validate():
    form.populate_obj(article)
    article.save()
    return redirect('/articles')
```

> Ne feledje, hogy a **validate()** csak akkor kerül meghívásra, ha vannak POST adatok. Az érvényesítési ellenőrzést azért végezzük így, mert ha nincs POST adat (például egy tipikus CRUD formában), akkor nem akarunk érvényesítési hibákat okozni.

> A kapuzott blokkon belül meghívjuk a **populate_obj()** függvényt, hogy az adatokat a „cikk” objektum mezőibe másoljuk. A sikeres befejezés után átirányítjuk. A bejegyzés utáni átirányítás oka a Post/Redirect/Get tervezési mintával kapcsolatos bevált gyakorlat.

> Ha nincs POST adat, vagy az adatok ellenőrzése sikertelen, akkor a nézet „átesik” a renderelési részhez. A Form objektum átadható a sablonba, és attribútumai használhatók a mezők renderelésére és a hibák megjelenítésére is:

```
return render('edit.html', form=form, article=article)
```

> Tehát van egy teljesen egyszerű "edit object" oldal, amely bemutatja a WTForms használatának legjobb gyakorlatát. Ez korántsem az egyetlen módja a WTForms használatának, hanem csak szemlélteti a különböző funkciók működését.

> Íme az imént készített nézet teljes kódja:

```
def edit_article(request):
    article = Article.get(...)
    form = MyForm(request.POST, article)

    if request.POST and form.validate():
        form.populate_obj(article)
        article.save()
        return redirect('/articles')

    return render('edit.html', form=form, article=article)
```

</details>

<details>
<summary>Alacsony szintű API (Low-Level API)</summary>

---

> :warning: **Figyelmeztetés:**
   > Ez a rész a teljesség kedvéért készült; és a kiegészítő könyvtárak szerzőinek és a nagyon különleges viselkedésmódot keresőknek szól. Ne használja a BaseForm-ot, hacsak nem tudja pontosan, miért használja.

---

> Azok számára, akik szeretnének testreszabni a WTForms működését, könyvtárak vagy speciális alkalmazások számára, érdemes lehet a **BaseForm** osztályt használni. A ***BaseForm*** a **Form** szülőosztálya, és a Formból származó implementációs logika nagy részét valójában a BaseForm kezeli.

> A fő különbség a BaseForm és a Form felületén az, hogy a mezők nincsenek deklaratívan meghatározva a BaseForm alosztályán. Ehelyett át kell adnia a mezőket a konstruktornak. Hasonlóképpen nem adhat hozzá mezőket öröklés útján. Ezenkívül a BaseForm nem biztosítja a mezők rendezési sorrendjét a definíciós sorrend szerint, illetve a beépített validate_foo érvényesítőket. Emiatt a felhasználások túlnyomó többségénél azt javasoljuk, hogy a kódban a Form-ot használja a BaseForm helyett.

> A BaseForm egy tárolót biztosít a mezők gyűjteményéhez, amelyet a példányosításkor össze fog kötni, és belső diktátumban tárol. A BaseForm-példány Dict-style hozzáférése lehetővé teszi a zárt mezők elérését (és módosítását).

> class wtforms.form.**BaseForm**
   > BaseForm osztály. Olyan alapvető viselkedést biztosít, mint a mezőépítés (field construction), érvényesítés (validation), valamint adat- és hibaproxy (error proxy).

##### Felépítés

> **__init__**(fields, prefix="", meta=<DefaultMeta)

##### Paraméterek:

- **fields** - Részlegesen felépített mezők 2 sorából álló dict vagy tuple.
- **prefix** - Ha meg van adva, akkor minden mező neve előtt az érték szerepel.
- **meta** - Egy metapéldány, amelyet a WTForms viselkedésének konfigurálására és testreszabására használnak.

```
form = BaseForm({
    'name': StringField(),
    'customer.age': IntegerField("Customer's Age")
})
```

> Mivel a BaseForm nem követeli meg, hogy a mezőnevek érvényes azonosítók legyenek, a legtöbb python karakterlánc lehet. Javasoljuk, hogy legyen egyszerű, hogy elkerülje a böngészőkkel és a különféle űrlapbeviteli keretrendszerekkel való összeférhetetlenséget, ahol lehetséges.

##### Tulajdonságok:

> **data**
   > Lásd: [From.data](#form-data)
   
> **errors**
   > Lásd: [From.errors](#form-errors)

##### Metódusok:

> **process**(formdata=None, obj=None, extra_filters=None, **kwargs)
   > Az alapértelmezett és bemeneti adatok feldolgozása minden mezővel.

   > **Paraméterek:**
   - **formdata** - Az ügyféltől származó bemeneti adatok, általában request.form vagy azzal egyenértékű. Egy „többszörös” felületet kell biztosítania egy adott kulcs értékeinek listájához, például a Werkzeug, a Django és a WebOb értékeinek listájához.
   - **obj** - A meglévő adatok gyűjtése az objektum attribútumaiból, amelyek megfelelnek az űrlapmező attribútumainak. Csak akkor használható, ha nem adják át a formátumadatokat.
   - **data** - Meglévő adatok vétele a kulcsokból ebben a dict-ben, amely megfelel az űrlapmező attribútumainak. Az obj elsőbbséget élvez, ha egyező attribútuma is van. Csak akkor használható, ha nem adják át a formátumadatokat.
   - **extra_filters** - Egy dict mapping leképezési mező attribútumneveket a futtatandó extra szűrőfüggvények listájához. Az extra szűrők a mező létrehozásakor átadott szűrők után futnak. Ha az űrlapon filter_<fieldname> szerepel, akkor ez az utolsó extra filter.
   - **kwargs** - Egyesített adatokkal, hogy lehetővé tegye a meglévő adatok paraméterként történő átadását. Felülír minden duplikált kulcsot az adatokban. Csak akkor használható, ha nem adják át a formátumadatokat.
   
   > Mivel a BaseForm nem veszi fel az adatait a példányosításkor, ezt meg kell hívnia, hogy űrlapadatokat adjon a zárt mezőkhöz. A mező adatainak elérése a hívási folyamat előtt nem javasolt.

> **validate**(extra_validators=None)
   > Validates the form by calling validate on each field.
   > **Parameters: extra_validators** – If provided, is a dict mapping field names to a sequence of callables which will be passed as extra validators to the field’s validate method.
   > Returns True if no errors occur.

> **__iter__**()
   > Iterate form fields in creation order.
   > Unlike Form, fields are not iterated in definition order, but rather in whatever order the dict decides to yield them.

> **__contains__**(name)
   > Returns True if the named field is a member of this form.

> **__getitem__**(name)
   > Dict-style access to this form’s fields.

> **__setitem__**(name, value)
   > Bind a field to this form.

```
    form['openid.name'] = StringField()
```

   > Fields can be added and replaced in this way, but this must be done before process() is called, or the fields will not have the opportunity to receive input data. Similarly, changing fields after validate() will have undesired effects.

> **__delitem__**(name)
   > Remove a field from this form.
   > The same caveats apply as with **__setitem__**().

</details>

</details>

<details>
<summary>Mezők (Fields)</summary>

---



</details>

</details>

---

[Vissza](./main.md)

---
