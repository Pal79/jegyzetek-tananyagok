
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

# Működés

## Helyi működés
A gitben, amikor fájlokon és más erőforrásokon dolgozunk, minden helyben történik, **nincs** szükség **hálózati kapcsolatra**. Így a munkánk gyors és offline lehet. A munkánkat bármikor szinkronizálhatjuk egy központi tárolóval.

## Fogalmak

### Commit
A commit, a fájlokról elmentett pillanatkép. Érdemes úgy megválasztani a commitjainkat, hogy az logikailag összetartozó egységeket együtt commitoljuk. A git rendszerben commit alparanccsal használjuk. A commit a legelemibb tárolandó egység. Érdemes minél sűrűbben commitolni.

### Branch
Fejlesztés egy ága. Amikor készítünk egy projektet és azt a Git-be helyezzük, lesz egy fő (master) baranch-ünk. Ebből újabb branchokat hozhatunk létre. A háttérben egy branch létrehozása egy mutató az utolsó állapotra. Egy branch tulajdonképpen commitok összessége.

### Clone
Távoli gépről másolatot készíthetünk egy branch-ről.

### Checkout
A branchek közötti váltásra használható.

### Push
Ha kiadok egy commit parancsot, akkor az csak helyben történik – nem úgy mint az SVN-ben. A központi szerverrel való szinkronizáláshoz szükségünk van a Push műveletre a push paranccsal.

### Head
Egy mutató, ami a munkánk során az aktuális branch-ra mutat.

### Munkakönyvtár
A munkakönyvtár az a könyvtár, amelyben létrehozzuk a forrásállományainkat, és ahol dolgozunk rajtuk. Ez tulajdonképpen a projekt könyvtára.

### Stage
A stage egy átmeneti hely. Azokat az állományokat, amelyeket most hoztunk létre vagy módosítottuk a stage helyre kell tenni, ha szeretnénk követett állapotba tenni.

### Repository
Tároló, ahol a fájlok tárolásra kerülnek. A helyi gépen a tároló valójában a .git könyvtárban van. A távolig szerveren, egy .git kiterjesztésű könyvtár a szokásos tárolási hely.

### Helyi tároló
A helyi tároló a munkakönyvtár, a stage hely és a repository helyek együttese.

![mukodes-001.png](../../.pictures/mukodes-001.png)

### upstream
A távoli tároló, ahova mindenki feltölt.

### downstream
A helye tároló ahol dolgozol.

### Kliens-szerver felépítés
A git szerver-kliens alapú, de használható szerver nélkül is, mivel kliens oldalon is tárolódik az összes állomány. Alapvetően egy helyi tárolóban dolgozunk, a szerverre egy push művelettel töltjük fel az adatainkat.

![mukodes-002.png](../../.pictures/mukodes-002.png)

A letöltés, clone, pull és fecth műveletekkel lehetséges.

## Fájlok állapota
A fájlok a munkakönyvtárunkban alapvetően két állapota lehet:
- untracked - nem követett
- tracked - követett
   - modified - módosult a commit óta
   - unmodified - a commit óta nem módosult
   - staged - a legközelebbi commit esetén tárolásra kerül

## Pillanatképek
A git segítségével a munkánkról pillanatfelvételeket készítünk. Minden felvétel kap egy azonosítót.

![mukodes-003.png](../../.pictures/mukodes-003.png)

Amikor elindítjuk a fejlesztések pillanatfelvételeit egy úgynevezett master ágat, vagy angolosan branch-et hozunk létre. Később más ágakat is fogunk használni, és mindig a HEAD mondja meg éppen melyik ággal dolgozunk.

Minden pillanatkép tartalmaz egy mutatót az előző pillanatképre.

---

[Vissza](./main.md)

---
