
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

# Helyi munka

## Új projekt
```bash
mkdir TesztProjekt
cd TesztProjekt
git init
```
A **git init** parancs létrehoz a TesztProjekt könyvtárban egy **.git** könyvtárat. Ez tulajdonképpen egy helyi adatbázis, ami eltárolja a projektünk verzióit, és minden azzal kapcsolatos információt.

Azt is mondhatjuk, hogy a projektünk, most már a Git része.

## Használat
Kérdezzük le a fájlok státuszát:
```bash
git status
```
Most hozzunk létre egy állományt:
```bash
touch readme.txt
```
Kérdezzük le újból a státuszt:
```bash
git status
```
A git add paranccsal a stage helyre tesszük a fájlokat, majd a commit paranccsal elkészítjük a pillanatképet.

![helyi-munka-001.png](../.pictures/git/helyi-munka-001.png)

Tegyük követett állapotba a readme.txt fájlt:
```bash
git add readme.txt
```
Innentől kezdve commit esetén ez az állomány is tárolásra kerül.

Most nézzük meg újra a státuszt:
```bash
git status
```

```bash
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#	new file:   readme.txt
#
```
A Changes to bi commited után felsorolt állományok staged állapotban vannak.

Változtassuk meg a readme.txt állományt:
```bash
echo "egy" > readme.txt
```
Ellenőrizzük a státuszt:
```bash
git status
```

```bash
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#	new file:   readme.txt
#
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#	modified:   readme.txt
#
```
Adjuk hozzá újra readme.txt fájlt:
```bash
git add readme.txt
```
Nézzük meg a státuszt:
```bash
git status
```

```bash
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#	new file:   readme.txt
#
```
Fűzzünk megint valamit readme.txt fájlhoz:
```bash
echo "ketto" >> readme.txt
```
Nézzük meg a változásokat a diff paranccsal:
```bash
git diff
```
A diff parancs csak akkor fog látni egy állományt ha az nincs staged állapotba.

Ha a staged állapotú állományokat is szeretnéd látni:
```bash
git diff --cached
```

## Commit
A staged állapotú állományok tárolásra kerülnek.
```bash
git commit
```
A git megnyitja egy szövegszerkesztőt a megjegyzés leírásához.

A szövegszerkesztő beállítása:
```bash
git config --global core.editor mcedit
```
Persze mi magunk is megadhatjuk a parancssorban a megjegyzéseket:
```bash
git commit -m "Egy és kettő hozzáadása"
```

---

Az utolsó commit módosítása:
```bash
git commit --amend
```
Ha szeretnénk a commit tulajdonosát és/vagy e-mail címét megváltoztatni:
```bash
git commit --amend --author="Vezetéknév Keresztnév <felhasznalonev@tartomanynev.hu>"
```
Ügyeljünk arra, hogy a beállított szövegszerkesztővel meg fog nyílni, a commit szövege. Az alapértelmezett szövegszerkesztő pedig Windowson is a **vim**. Állítsuk be a jegyzettömböt, ha nem megy a vim használata. Ha megnyílt a commit és azt nem akarjuk szerkeszteni (csak a nevet és az e-mail címet akartuk változtatni), akkor csak simán lépjünk ki belőle. Kilépés vimből mentés nélkül:
```bash
<Esc>:q!<Enter>
```
A név és az e-mail cím megváltozik.

Tegyük fel, hogy korábbi commitot szeretnénk változtatni. A következő commitok vannak:
- egy
- ketto
- harom
- negy
- ot
- hat

A HEAD a „hat” commitra mutat, mi pedig szeretnénk megváltoztatni a „harom” és a „negy” commitot. A következőket tegyük:

Adjuk meg, hogy a „ketto” után szeretnénk javítani:
```bash
git rebase -i ketto
```
A megadott szövegszerkesztőben a commitokat látjuk felsorolva. Jelöljük meg az „harom” és a „negy” commitokat szerkesztésre az „edit” szóval. Mentsünk, lépjünk ki a szerkesztőből. Végezzük el a változtatást:
```bash
git commit --amend --author="Vezetéknév Keresztnév <felhasznalonev@tartomanynev.hu>"
```
Lépjünk tovább:
```bash
git rebase --continue
```
Most a „negy” commitnál vagyunk. Végezzük el a változtatásokat:
```bash
git commit --amend --author="Vezetéknév Keresztnév <felhasznalonev@tartomanynev.hu>"
git rebase --continue
```
Elkészült.

A commit paranccsal a helyi tárolóba kerültek a fájlok. Nézzük meg mik vannak tárolva:
```bash
git ls-files
```
Esetleg:
```bash
git ls-tree --full-tree -r HEAD
```
A státusz rövidítése:
```bash
git status -s
```
Automatikus stage állapotba:
```bash
git commit -a -m 'Valami'
git commit --all --message 'Valami'
```
Próba:
```bash
git commit --dry-run
```

## Napló
```bash
git log
```
A commit-ok adatait tekinthetjük meg.

A git-log ha lapozóprogramot használ, a futás után nem adja vissza a várakozási jelet. Lebeszélhetjük a lapozó program használatáról a --no-pager:
```bash
git --no-pager log
```
Még több kapcsoló:
```bash
git log --abbrev-commit
```

```bash
git log --oneline
```

```bash
git log --no-notes
```

```bash
git log --pretty="format:%h %s %d"
```
A kimenet hasonló lehet:
```bash
5345711 Első sor beírva  (HEAD, master)
d78adf3 Kezdés
```
Kimenet díszítve, ágak mutatása:
```bash
git log --oneline --decorate --graph --all
```
Az adott ágból elhagyott commitok is jelenjenek meg:
```bash
git log --reflog
```

## Hivatkozásnapló
Ha elhagytunk egy commitot, például egy hard reset miatt, az nem veszett el. Ha tudjuk a commit azonosítóját (vagy az első négy számot), vissza tudunk állni rá. A commit azonosítója kideríthető az előző fejezetben látott, --reflog kapcsolóval, vagy:
```bash
git reflog show
```
Lehetséges kimenet:
```bash
b634470 (HEAD -> master) HEAD@{0}: reset: moving to b634
024a96d HEAD@{1}: reset: moving to 024a
b634470 (HEAD -> master) HEAD@{2}: reset: moving to b634
024a96d HEAD@{3}: commit: Szilva hozzáadása
b634470 (HEAD -> master) HEAD@{4}: commit: Körte hozzáadása
a029c66 HEAD@{5}: commit (initial): Init
```

## Fájlok törlése
```bash
git rm readme.txt
```
Ezzel a paranccsal töröljük fizikailag az állományt, töröljük a stage-ről és a tracedek közül.

Ha nem szeretnénk törölni a stage-ről és a tracedek közül, akkor használjuk a --cached kapcsolót.
```bash
git rm --cached readme.txt
```
Utolsó két commit:
```bash
git log -2
```
Commit-ok közötti különbségek:
```bash
git log -p
```
Utolsó változtatás:
```bash
git log -p -1
```

## Fájlok, könyvtárak átnevezése
Úgy szeretnénk átnevezni, hogy az verziókezelve legyen. Az mv parancsot nem szükséges önmagában használni, a git mv parancs megoldja a fizikai átnevezést is. A git rm után csak egy commit szükséges:
```bash
git mv eredetiNev ujNev
git commit -m "Átnevezve"
```

## Fájlok kizárása a Gitből
Néhány állományt szeretnénk majd kizárni a Git tárolónkból. Ez úgy tehetjük meg, ha felvesszük a következő állományba:
```bash
.gitignore
```
Ezek nem jelölhetők meg untraced állapotúként és nem lehetnek commitólni sem.

Példa:
```bash
.gitignore

    *.class
     
    # Csomagfájlok #
    *.jar
    *.war
    *.ear
     
    *.old
```
Linux alatt több információ:
```bash
man gitignore
```
A .gitignore állományt adjuk hozzá a tárolóhoz.
```bash
git add .gitignore
```

## Módosítás különbségei
Nézzük meg az utolsó és az utolsó előtti commit különbségét. Commit után már csak a commitok azonosítójának megadásával tudjuk megtenni.
```bash
git log -2
git diff 2343..3432
```
Ha még nem volt commit, akkor elég a git diff:
```bash
git add fajlnev.txt
git diff
```
Ha csak egy behúzás volt a módosítása, de soron belül egyébként semmi nem változott, akkor is változásnak fogja fel:
```bash
-eredeti sor
+     eredeti sor
```
A -w kapcsolóval, kizárhatjuk a whitespace karakterek figyelését:
```bash
git diff -w 2343..3432
```
Két külön ág közötti különbség:

git diff master..devel-1

## Ki változtatott
Lekérdezhetjük, az adott fájlban adott sort ki változtatta meg. Ezt a blame alparanccsal tehetjük meg.
```bash
git blame readme.txt
```
Néhány kapcsoló:
```bash
git blame -w  # whitespace elutasítása
git blame -M  # szöveg mozgatás elutasítása
git blame -C  # szöveg mozgatása másik fájlba elutasítva
```

## Visszaállítás

![helyi-munka-002.png](../pictures/git/helyi-munka-002.png)

Unstaged local changes (before you commit)

Nézzük, hogyan tudunk visszaállni az utolsó commit állapotába. Még commit előtt vagyunk és a fájlok még nincsennek a staged állapotban.

Kérdezzünk le egy státuszt:
```bash
git status
```
Így láthatjuk milyen fájlokról lehet szó, pontos útvonallal.

Egy fájl visszaállítása:
```bash
git checkout -- <fájl>
```
Az összes változtatás visszaállítása (még nem volt git add):
```bash
git reset --hard
```
Az összes változás visszaállítása, a jelenlegi mentésével, későbbi felhasználás esetére.
```bash
git stash
```
Ha már volt git add, vagyis staged helyen van, akkor a visszavonás:
```bash
git reset --hard HEAD
```
Az **összes verzió** mutatása, ami már nem szerepel commitként, azt is:
```bash
git log --reflog
```
Visszaállás egy végleges mentésre:
```bash
git checkout aa761
```
Vagy:
```bash
git reset --hard aa761
```
Ezt megtehetjük ha már változtattunk, de megtehetjük, ha éppen egy commit után vagyunk.

![helyi-munka-003.png](../pictures/git/helyi-munka-003.png)

A --no-pager és a --reflog alkalmazása együtt:
```bash
git --no-pager log --reflog
```

---

[Vissza](./main.md)

---
