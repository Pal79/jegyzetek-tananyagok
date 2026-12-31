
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

# Kifejezések, utasítások és blokkok

A változók, literálok, operátorok, objektumok és metódusok szabályos rendszerbe szervezése kifejezések alkotására teszi alkalmassá a Java nyelvet. Ezek a kifejezések értéket adnak vissza.

Kifejezés például egy operátoros művelet vagy értékadás.

Kifejezés utasításnak, vagy röviden csak utasításnak nevezzük azt a viszonylag egyszerű nyelvi szerkezetet, amely az alábbi listában látható műveletek egyikét valósítja meg és pontosvesszővel van lezárva. A deklarációs utasítás egy minimum típussal és névvel rendelkező változót hoz létre. A végrehajtásvezérlő-utasítás egy speciális, az utasítások végrehajtási sorrendjét szabályozó és meghatározó programblokkot takar, más néven ezeket vezérlési szerkezeteknek (vezérlőszerkezeteknek) is hívjuk.

Kifejezés utasítások:
- értékadás (deklarálás után),
- értéket megváltoztató unáris operátoros (jellemzően postfix) műveletek,
- objektum létrehozása (new operátorral),
- metódusok hívása.

Deklarációs utasítás:
- deklarálás (akár értékadással).

Végrehajtásvezérlő-utasítások:
- ciklusok (while, do-while, for),
- elágazások (if-else, switch-case),
- kivételkezelés (try-catch-finally).

A blokkok utasítások kötegelt kezelésére szolgáló programszervezési struktúrák. Kapcsos zárójelekkel határoljuk ezeket. Felhasználási területük jellemzően a ciklusok és elágazások egybe tartozó utasításainak csoportosítása. Ahol utasítást használhatunk, ott jellemzően blokkot is.

Az egy blokkban található utasítások száma nem szabályozott (lehet nulla, egy vagy több).

Ciklusoknál és elágazásoknál a blokkok használata akkor is ajánlott, ha csak egy utasítás tartozik az adott nyelvi elemhez, mert áttekinthetővé és utólag is jól alakíthatóvá teszi a szerkezetet.

---

[Vissza](../main.md)

---
