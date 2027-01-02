# Árapály-előrejelző – oktatóoldal

Magyar nyelvű, interaktív oktatóoldal az apályról és a dagályról. Önálló HTML-fájlok (`index.html`, `laplace.html`), szerver és build nélkül.

## Mit tud?
- 20 kikötő választása világtérképen vagy listából, Google Térkép-hivatkozással
- Levezetés lépésről lépésre: Newton gravitációs törvénye, az árapályerő, harmonikus összetevők, holdfogyatkozás
- Az összetevők (M2, S2, N2, K2, K1, O1, P1, Q1) magyarázata a kiválasztott kikötőre
- Szizígia és kvadratúra (nagy- és kisdagály) animáció
- Föld–Hold–Nap animáció holdfázisokkal, a Hold földközelségével és az ekliptikától való eltérésével
- Szuperhold-jelölés az animációban, és egy számszerű blokk: a Hold és a Nap árapályhatása az animáció pillanatában, alapképletekkel
- Teljes holdfogyatkozások jelölése, kikötőnkénti láthatósággal
- Opcionális 3D nézet (three.js)
- Aloldal (`laplace.html`): a Laplace-féle árapály-egyenletek három animációval (öböl-rezonancia, amfidromikus pont, nemlineáris torzulás)

## Közzététel GitHub Pages-szel
1. Hozz létre egy új repót a GitHubon.
2. Töltsd fel a fájlokat (`index.html`, `laplace.html`, `README.md`, `.nojekyll`) az *Add file → Upload files* menüvel.
3. *Settings → Pages* → *Deploy from a branch* → a `main` ág, `/ (root)` mappa → *Save*.
4. Pár perc múlva az oldal a `https://<felhasználónév>.github.io/<repónév>/` címen elérhető.

Beágyazás másik oldalba:

```html
<iframe src="https://<felhasználónév>.github.io/<repónév>/" title="Árapály-előrejelző"
  style="width:100%;height:3200px;border:0" loading="lazy"></iframe>
```

## Adatforrások és korlátok
- **Oktatási modell, nem navigációs előrejelzés.**
- Hivatalos harmonikus állandók (NOAA CO-OPS) csak két kikötőhöz vannak beépítve: New York (The Battery, állomás 8518750) és San Francisco (állomás 9414290). A többi 18 kikötő állandói **szemléltető becslések**.
- Teljes holdfogyatkozások: NASA GSFC, Five Millennium Catalog of Lunar Eclipses (F. Espenak, J. Meeus), 2026–2033.
- A Hold és a Nap helyzete egyszerűsített csillagászati képletekből számolódik (a Hold hosszúsága kb. ±0,3° pontosságú), a holdfázisok időpontja ±1 óra.
- A térkép egyszerűsített, kézzel rajzolt körvonal.
- A 3D nézet a three.js r128 verzióját (MIT licenc) a cdnjs-ről tölti be, csak ha rákattintasz a 3D gombra.
- Az oldal nem használ sütit, nem gyűjt adatot, és nem hív külső API-t (a 3D nézet betöltésén kívül).
