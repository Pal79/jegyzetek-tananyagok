


# GitHub

## Webhely

[https://github.com](https://github.com)

A github.com egy git szerver, ami rendelkezik fejlett webes felülettel. Lehetőségek:
- Projekt létrehozása.
- Fájlok és könyvtárak fel és letöltése.
- Együttműködés beállítása más felhasználókkal.
- Szervezet létrehozása.
- Privát és publikus tárolók.
- Projektek létrehozása.
- Kiadások készítése.
- Weblap beállítása a tárolóhoz.
- Kulcs használata azonosításhoz.
- stb.

## Kezdés

### Szerver
A GitHub szerver használatához regisztrálni kell egy e-mail címmel.

### Tároló
Ha a GitHubon létrehozunk egy új tárolót, annak helyén néhány ajánlást látunk, amit elvégezhetünk a helyi gépünkön. Ha nincs még helyben git tároló:
```bash
echo "# app01" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/janos01/app01.git
git push -u origin main
```
A janos01 felhasználót feltelezzük, az app01 tároló névvel.

Ha a „git remote add” hatására azt mondja már be van állítva az origin távoli elérés, akkor javítsuk az „add” szót „set-url”-re.
```bash
git remote set-url origin https://github.com/janos01/app01.git
```

### README.md
A github.com szerverre érdemes feltenni egy README.md állományt is, A github kódnézetében, a forrásfájlok alatt a README.md állományt egy egyszerű weblapként látjuk viszont.

A Markdown fájlok formázásáról többet olvashatsz a Markdown fejezetben.

### Weblap
A Github három lehetőséget biztosít egy tárolóhoz weboldal készítésre:
- README.md fájl alapján
- docs/ könyvtár alapján
- gh-pages branch alapján

Eredetileg csak a gh-pages ággal működött. Mar már a master (vagy main) ágon is létrehozhatunk egy docs könyvtárat, és abban elhelyezhetjük a weblapot.

### gh-pages branch

Létrehozunk egy ágat, aminek nincs előtörténete gh-pages néven:
```bash
git checkout --orphan gh-pages
```
Töröljük tartalmat:
```bash
git rm -rf .
```
Töröljük ki a maradék tartalmat, majd hozzuk létre a weblapot:
```bash
index.html
```
A weblap itt látszik:

- [https://pendes.github.io/tenger/](https://pendes.github.io/tenger/)

[munka a távoli szerverrel](munka-a-tavoli-szerverrel.md)

---
