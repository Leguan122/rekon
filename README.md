# Dom v 3D – editor rozvodov a rekonštrukcie

Webová aplikácia na virtuálnu rekonštrukciu domu. Naimportuješ 3D model domu, prezeráš si ho, kreslíš do neho trasy elektriny, vody, kúrenia a odpadu, pridávaš stavebné prvky a nábytok a zapisuješ opravy. Časová os ukáže, ako dom vyzeral k zvolenému dátumu.

Celá aplikácia je jeden súbor `index.html`. Nič sa neinštaluje a beží v každom modernom prehliadači.

## Spustenie

- **GitHub Pages:** v repozitári otvor *Settings → Pages*, ako zdroj nastav vetvu `main` a priečinok `/ (root)`. O chvíľu bude aplikácia na adrese `https://<tvoje-meno>.github.io/<názov-repozitára>/`.
- **Lokálne:** stačí otvoriť `index.html` v prehliadači. Pri prvom spustení treba internet, lebo knižnica Three.js sa načítava z CDN (jsDelivr).

## Čo vie

- Import 3D modelu: GLB/GLTF, OBJ, STL, FBX, DAE (Collada) a PLY, aj presunutím súboru do okna. Vie prepnúť jednotky (m, cm, mm, palce) a os nahor (Y alebo Z).
- Ovládanie ako v hernom editore:
  - pás nástrojov hore, Toolbox vľavo, Explorer a Vlastnosti vpravo,
  - gizmo na posun, mierku a otočenie s prichytávaním.
- Rozvody: elektrina, slaboprúd, studená a teplá voda, kúrenie, odpad, plyn.
  - Kreslíš ich klikaním po stenách, predvolene pravouhlo.
  - Dĺžka sa ráta automaticky.
- Objekty z katalógu:
  - hrubá stavba: steny, priečky, trámy, …
  - nábytok,
  - vybavenie a sanita.
- Filtrovanie podľa kategórií. Časti importovaného modelu sa dajú zaradiť do kategórie, skryť alebo posunúť.
- Svetlá: stropné, bodové (spot), nástenné, stojacia lampa a reflektor. Nastavíš svietivosť v lúmenoch, teplotu farby, dosah, uhol kužeľa a tiene. Osvetlenie scény má režimy Deň, Podvečer a Noc a nastaviteľný smer slnka a tiene.
- Značky opráv s dátumom, stavom (hotové alebo plánované), nákladmi a poznámkou. Denník ich sčíta.
- Časová os s prehrávaním histórie.
- Prechádzka po dome vo výške očí s kolíziou so stenami.
- Späť a Znova, export a import zálohy v JSON.
- **Nový projekt** (tlačidlo Nový): zmaže všetko a začne odznova, voliteľne ponechá model domu.

## Ovládanie

| Kláves | Akcia |
|---|---|
| `1` `2` `3` `4` | Výber, Posun, Mierka, Otočenie |
| `W` `A` `S` `D`, `Q` / `E` | pohyb kamery, dole / hore (`Shift` rýchlejšie) |
| ľavá myš | rozhliadanie (ako v hre) a výber |
| pravá myš, koliesko | posun pohľadu, priblíženie k miestu pod kurzorom |
| `F` | zamerať vybraný objekt |
| `R` | otočiť objekt o 90° |
| `Ctrl+D` | duplikovať |
| `Delete` | zmazať |
| `Ctrl+Z` / `Ctrl+Y` | späť / znova |
| `Enter`, `Backspace`, `Esc` | pri kreslení trasy: dokončiť, zmazať posledný bod, zrušiť |
| `Shift` pri kreslení | dočasne vypne pravouhlé kreslenie |

## Kde sa ukladajú dáta

Mimo Claude sa všetko ukladá **iba v prehliadači** (localStorage a IndexedDB), na tom jednom zariadení. Ak chceš dáta preniesť alebo zálohovať, použi **Export**, ktorý stiahne súbor JSON, a na inom zariadení **Import**. 3D model sa ukladá v IndexedDB, na novom zariadení ho treba naimportovať znova.

## Ako získať 3D model domu

- **SketchUp Free** alebo **Sweet Home 3D**: nakresli dom a exportuj ho ako OBJ alebo DAE.
- **Blender**: export do GLB.
- **Sken mobilom**, napríklad Polycam alebo iná LiDAR či fotogrametrická aplikácia: export do GLB.

## Technológie

- [Three.js](https://threejs.org/) 0.160: WebGL vykresľovanie, OrbitControls, TransformControls a loadery formátov.
- Čisté HTML, CSS a JavaScript, bez build krokov.
