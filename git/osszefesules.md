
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

# Összefésülés

## merge
Legyen egy háromszög kerület, területszámító program, amelyet eddig fejlesztünk:
```bash
Program01.java

    class Program01 {
    	public static void szamitHaromszog() {
    		int 3 + 4 + 5;
    	}
    	public static void main(String[] args) {
    		System.out.println("Hi");
    	}
    }
```
Ekkor csinálunk rá egy elágazást. Legyen a neve: devel.
```bash
git branch devel
```
Ezt az ágat azonban nem fejlesztjük tovább. A master ágat azonban tovább fejlesztjük. Lesz egy jegy() metódus, majd commit. Lesz egy ertek() metódus, majd commit.
```bash
Program01.java

    class Program01 {
    	public static void szamitHaromszog() {
    		int 3 + 4 + 5;
    	}
    	public static void jegy() {
    		System.out.println("Nevem jön ide");
    	}
    	public static void ertek() {
    		System.out.println("Értéke ez.");
    	}
    	public static void main(String[] args) {
    		System.out.println("Hi");
    	}
    }
```
Rájövünk, hogy nem is így kellett volna. Áttérünk a devel változatra:
```bash
git checkout devel
```
Először írunk egy getTriangleRange() metódust. Majd írunk egy getTriangleArea() metódust.
```bash
Program01.java

    class Program01 {
    	public static double getTriangleRange(double a, double b, double c) {
    		return a + b + c;
    	}
    	public static doubel getTriangleArea() {
    		double s = (a + b + c) /2;
    		return Math.sqrt(s*(s-a)*(s-b)*(s-c));
    	}
    	public static void main(String[] args) {
    		System.out.println("Hi");
    	}
    }
```
Ellenőrizzük a gitk paranccsal hol tartunk:
```bash
gitk --all
```

![osszefesules-001.png](../pictures/git/osszefesules-001.png)

A devel ág kódja teljesen jó. A master ág kódja viszont teljesen rossz amióta lett egy új branch. Átváltunk a master ágra:
```bash
git checkout master
```
Majd a merge paranccsal összefésülést kezdeményezünk:
```bash
git merge devel
```
A kimeneten kiíródik a konfliktus ténye:
```bash
Auto-merging Program01.java
CONFLICT (content): Merge conflict in Program01.java
Automatic merge failed; fix conflicts and then commit the result.
```
Az egyik megoldás lehet kézi javítás.

Ha most megnyitjuk a Program01.java állományt, akkor ezt látjuk:
```bash
Program01.java

    class Program01 {
    <<<<<<< HEAD
    	public static void szamitHaromszog() {
    		int 3 + 4 + 5;
    	}
    	public static void jegy() {
    		System.out.println("Nevem jön ide");
    	}
    	public static void ertek() {
    		System.out.println("Értéke ez.");
    =======
    	public static double getTriangleRange(double a, double b, double c) {
    		return a + b + c;
    	}
    	public static doubel getTriangleArea() {
    		double s = (a + b + c) /2;
    		return Math.sqrt(s*(s-a)*(s-b)*(s-c));
    >>>>>>> devel
    	}
    	public static void main(String[] args) {
    		System.out.println("Hi");
    	}
    }
```
Kitöröljük ettől: «««< HEAD az egyenlőség jelekig, majd a végéről töröljük a »»»> devel sort. Elkészült.

A második, hogy visszavonjuk az összefésülést:

![osszefesules-002.png](../pictures/git/osszefesules-002.png)

Majd törölhetjük a devel ágat:
```bash
git checkout master
git reset --hard devel
```

Ellenőrizzük a gitk paranccsal hol tartunk:
```bash
gitk
git merge --abort
```
A harmadik lehetőség, hogy átvegyük a develágból az összes módosítást:
```bash
git checkout MERGE_HEAD -- .
```
Ez után jöhet a commit:
```bash
git commit
```
Ellenőrizzük a gitk paranccsal hol tartunk:
```bash
gitk
```

![osszefesules-003.png](../pictures/git/osszefesules-003.png)

Ezen a ponton a devel és a master ág megegyezik.

## rebase
A példa kedvéért vegyünk egy egyszerű példát: Feladatunk egy szamok.txt állomány fejlesztése, amely soronként tartalmaz a számokat. Az első sor egyeseket, a következő ketteseket, stb.

Indulás
```bash
echo 11111 > szamok.txt
git init
git add szamok.txt
git commit -m "Kezdés"
```

```bash
echo 222222 >> szamok.txt
git add szamok.txt
git commit -m "Kettesek"
```
Elágaztatunk, és a devel-1-et fejlesztjük tovább:
```bash
git branch devel-1
git checkout devel-1
echo "III III III III III" >> szamok.txt
git add szamok.txt
git commit -m "Hármasok"
```

```bash
echo "IV IV IV IV IV" >> szamok.txt
git add szamok.txt
git commit -m "Négyesek"
```
Egyesítjük a master és a devel-1 ágat:
```bash
git checkout master
git rebase devel-1
```

## Fájlok kódolása
Így nem akarja a az LF bájtokat CRLF-re cserélni:
```bash
git config --global core.autocrlf false
```

---

[Vissza](./main.md)

---
