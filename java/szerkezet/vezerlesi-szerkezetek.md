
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

# Vezérlési szerkezetek

## while

```java
while( feltétel ) {
	// utasítások
}
```

A ciklus először kiértékeli a feltételt, amely egy boolean értéket ad vissza. Ha a kifejezés értéke igaz, a while ciklus végrehajtja a blokkjában szereplő utasításokat. A while ciklus addig ismétli az utasításblokk végrehajtását, amíg a feltétel igaz.

## do-while

```java
do {
	// utasítások
} while( feltétel );
```

A do-while magjában szereplő utasítások minimum egyszer végrehajtódnak, majd a while
működésének megfelelően folytatódik a ciklus.

A while elől tesztelő, a do-while pedig hátul tesztelő ciklus, mert a feltétel kiértékelése első esetén megelőzi a végrehajtást, második esetén pedig első a végrehajtás, ezt követi a kiértékelés.

### do-while-false

Egy érdekes használata a do-while ciklusnak, ha a while feltétele definíció szerint már hamis.
Ezt a formát a C++ programozók előszeretettel használják a goto parancs kiváltására.

```java
do {
	// utasítások
} while( false );
```

## for

```java
for( inicializálás; feltétel; növekmény ) {
	// utasítások
}
```

Tulajdonképpen a for egy az alábbi while ciklushoz hasonló szerkezet:

```java
inicializálás

while( feltétel ) {
	// utasítások
	növekmény
}
```

Az inicializálás csak egyszer, a for ciklus végrehajtása előtt fut le, a növekmény pedig minden blokkvégrehajtás után. A nagy különbség, hogy az inicializáló változó érvényességi tartománya a for ciklus esetén a cikluson belül marad, a while esetén viszont azon kívül.

A for ciklus minden paramétere elhagyható, de a pontosvesszők nem. Végtelen ciklus könnyen előállítható az összes paraméter elhagyásával.

```java
for(;;) {
	// utasítások
}
```

A fenti do-while-false megoldáshoz hasonló az alábbi szerkezet:

```java
for(;;) {
	// utasítások
	break;
}
```

## foreach

A Java nyelvben nincs foreach nevű ciklus, viszont a Java 5.0 óta a for ciklusnak van foreach jellegű működése is.

```java
for( elemtípus elem : tároló ) {
	// utasítások
}
```

A tároló lehet például egy tömb, amelynek az elemeit egyenként a típus szerint létrehozott elembe másolja a ciklus. A ciklusmagban felhasználható így sorban minden elem. Az utolsó elem után a ciklus befejezi karrierjét.

A Java dokumentáció nagyon szereti ezt a ciklust és örömmel ajánlja használatra… J

Ezt a két példát mutatják a második hasznosságát és szépségét méltatva:

```java
void cancelAll( Collection<TimerTaskc ) {
	for( Iterator<TimerTaski = c.iterator(); i.hasNext();)
		i.next().cancel();
}
```

vs.:

```java
void cancelAll( Collection<TimerTaskc ) {
	for( TimerTask t : c )
		t.cancel();
}
```

Az újabb for megoldásnak nagy hátránya, hogy a tömbindexeket, iterátorokat elrejti, így nem tudunk azokkal is dolgozni.

## if

A programozási nyelvek egyik legegyszerűbb vezérlési szerkezete az egyszerű elágazások
létrehozására használt if szerkezetei. A Java nyelvben ennek szintaxisa az alábbi:

```java
if( feltétel ) {
	// utasítások
}
```

Az if nagyon hasonlít a while ciklusra, de ennek blokkja csak egyszer hajtódik végre. Az if tehát nem ciklus, hanem elágazás.

Ha a feltétel nem teljesülése esetén egy másik blokkot szeretnénk végrehajtani, erre az else ág szolgál (ilyen már nincs a while ciklusban):

```java
if( feltétel ) {
	// utasítások
} else {
	// utasítások
}
```

A szerkezet alkalmas többes (általunk megválasztott számú) elágazás létrehozására is:

```java
if( feltétel1 ) {
	// utasítások
} else if( feltétel2 ) {
	// utasítások
} else if( feltétel3 ) {
	// utasítások
} else {
	// utasítások
}
```

A Java else if utasítása megvalósítás szempontjából és logikailag is egyszerűbb, mint sok más nyelvben a bennük használható elseif vagy elsif. A PHP nyelvben például van else if és elseif is.

```java
if( feltétel1 ) {
	// PHP példakód
	// utasítások
} else if( feltétel2 ) { // else + if
	// utasítások
} elseif( feltétel3 ) {
	// elseif egyben
	// utasítások
} else {
	// utasítások
}
```

Logikailag a két megoldás nem azonos.

## if helyett ternáris operátor

A feltételes operátor egyszerű esetekben (például, ha az elágazás két felében azonos műveletet kívánunk elvégezni más-más paraméterekkel) elegánsan helyettesítheti az if használatát.

A Java nyelv egyetlen ternáris (háromoperandusú) operátora az alábbi szintaxis szerint használandó:

```java
logikai-kifejezés ? utasítás-ha-igaz : utasítás-ha-hamis
```

Nézzünk egy példát!

```java
if( Character.isUpperCase( aChar ) ) {
	System.out.println( "The character " + aChar + " is upper case." );
} else {
	System.out.println( "The character " + aChar + " is lower case." );
}
```

Egyszerűsítve:

```java
System.out.println( "The character " + aChar + " is " + ( Character.isUpperCase( aChar ) ? "upper" : "lower" ) + "case." );
```

A zárójelezés nem mindig szükséges, de általában pontosítja a kifejezést és sokkal átláthatóbbá is teszi a kódot.

## switch

Olyan elágazásokhoz, amelyeket meg lehet oldani egy változó értékének vizsgálatával és több ágra kell szednünk a programunkat, ideális lehet a switch használata. A switch szintaxisa az alábbi:

```java
switch( vizsgálandó-változó ) {
	case érték1:
		// utasítások
	break;
	case érték2:
		// utasítások
	break;
	default:
		// utasítások
	break;
}
```

A case utasításból bármennyi szerepelhet bármilyen sorrendben. Két egyforma case nem lehet egy switch utasításon belül. A feltétel mindegyik esetében az egyezés, az érték pedig csak konstans lehet. Bonyolultabb feltétel használatára a swich nem ad módot. A felhasznált változó lehet az egészszámtípusok egyikébe tartozó, vagy enum (ezt a Java 5.0 vezette be).

A break használata nem kötelező, de elhagyása jelentősen befolyásolja a működést.

## A kivételkezelés vezérlési szerkezete

A nyelvek kivételkezelése egy olyan szolgáltatás, amely hibák felderítésében és kezelésében hasznos segédeszköze a programozónak.

Hiba esetén a fordító a normális végrehajtás megszakítása mellett kivételt dob. Ilyenkor megkísérel egy kivételkezelőt használni a hiba kezelésére. A kivételkezelő dolga, hogy barátságos környezetet biztosítson a program hibajavításához, vagy szabályosan leállítsa a futásra alkalmatlan programot.

A Java esetén a hibakezelést végző utasítás-rendszer az alábbiak szerint épül fel:

```java
try {
	// utasítások
	// ebben a blokkban lehet a hibás utasítás, amely hibát dob
} catch ( kivételtípus kivételobjektum ) {
	// utasítások
	// itt lehet kezelni a kivételeket
	// fontos, hogy a megfelelő kivételtípusú legyen a try-ban kiváltott k.
} finally {
	// utasítások
	// akár sikeres volt a try-beli futtatás, akár nem, ez a blokk lefut
}
```

A catch ágból minden hibatípusnak készíthetünk egyet. Java SE 7-től pedig megadható egy catch ág kívételtípusa a „vagy” logikai kifejezéssel is:

```java
catch( IOException|SQLException ex ) {
	logger.log( ex );
	throw ex;
}
```

### Feltétel nélküli vezérlésátadás

A Java programnyelv háromféle feltétel nélküli vezérlésátadást támogat:
- a break utasítást
- a continue utasítást
- a return (visszatérés) utasítást

Mindhárom utasítást használhatjuk címke nélkül, a break és a continue utasításokat használhatjuk címkével is. A címke egy az utasítást megelőző azonosító, amelyet egy kettőspont követ.

Példa a címke használatára:

```java
címke: valamiJavaUtasítás;
```

## break

Alkalmazható ezekben a ciklusokban: for, while, do-while, switch.

Ahol a címke nélküli break utasítást használjuk, ott az aktuális (legbelső) ciklus befejezi működését, és átadja a vezérlést az őt követő utasításnak.

A címkézéssel azonosítható, hogy egymásba ágyazott ciklusok esetén melyikre vonatkozik a break.

A címkézést ne keverjük a goto paranccsal, nem olyan. J

## continue

Alkalmazható ezekben a ciklusokban: for, while, do-while.

Ahol a címke nélküli continue utasítást használjuk, ott az aktuális (legbelső) ciklus épp futó ciklusmagjának hátralévő része nem fut le, hanem a végrehajtás a kiértékelésre ugrik és folytatja a ciklus futását a következő ciklusütemmel.

A címkézéssel azonosítható, hogy egymásba ágyazott ciklusok esetén melyikre vonatkozik a continue.

A címke nélküli continue szinte mindig kiváltható a ciklus átszervezésével, így ritkán alkalmazzuk. Aki gyakran használja, azzal ne barátkozzunk!

## return

Az aktuális függvényből (metódusból vagy konstruktorból) kiléphetünk a return segítségével.

void metódusból szimplán a return utasítással lépünk ki.

```java
return;
```

Mivel a void utasításokat nem használhatjuk közvetlen értékadásra, így a return az eredeti függvényhívás utáni utasításnak adja át a vezérlést.

Ha a metódusunknak van visszatérési értéke, akkor annak típusát deklarálnunk kellett és ezzel a típussal egyező visszatérési értéket kell a return segítségével beállítanunk.

A visszatérési értéket literállal, változóval, vagy kifejezéssel is megadhatjuk:

```java
return ++count;
return 34;
return alma;
```

A függvények return utáni része nem fog soha lefutni.

---

[Vissza](../main.md)

---
