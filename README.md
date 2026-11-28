# Körillesztés Csebisev elve szerint, keresőmódszerekkel

A projekt célja: ponthalmazra kört illeszteni Csebisev elve szerint (két koncentrikus kör, a sugarak különbsége minimális), keresőmódszerekkel.

> Adott egy ponthalmaz, amelyre regressziós kört kell illeszteni. A ponthalmaz alak-, véletlen- és egyéb hibákat is tartalmaz, valamint lefedhet egy teljes kört vagy annak csak egy ívdarabját.

## Fájlok

| Fájl | Tartalom |
|---|---|
| `code_base/_main.py` | a program indítója: megnyitja a generátort, és összeköti a két ablakot |
| `code_base/generator/ponthalmaz_generator.py` | a ponthalmaz generálása (tkinter nélkül) |
| `code_base/generator/generator_gui.py` | a generátor ablaka, a „Vizsgálat indítása” gombbal |
| `code_base/kiertekelo/korillesztes.py` | a körillesztés: célfüggvény és a három keresőmódszer (tkinter és matplotlib nélkül) |
| `code_base/kiertekelo/vizsgalo_gui.py` | a vizsgáló ablak: grafikon és összehasonlító táblázat |
| `code_base/kiertekelo/futas_grafikon.py` | a három módszer futásának grafikonja (iterációnként az aktuális és a legjobb szélesség) |
| `tests/teszt_korillesztes.py` | rövid, nem grafikus ellenőrző szkript |

## Követelmények

- Python 3.9 vagy újabb (tkinter-rel)
- NumPy, matplotlib

## Telepítés és futtatás

```bash
git clone <a-repo-url-je>
cd <a-repo-mappaja>

python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python3 code_base/_main.py             # generátor -> "Vizsgálat indítása"
python3 tests/teszt_korillesztes.py    # ellenőrzés
```

A parancsokat a projekt gyökeréből kell kiadni. VS Code-ban a `code_base/_main.py` a ▶ gombbal is indítható.

A program macOS-en készült és ott lett kipróbálva. A kód nem használ operációsrendszer-függő részt, ezért Windowson is futnia kell, de ott nem lett tesztelve. Windowson a parancsokban `python3` helyett `python` (vagy `py`) kell, és a gombok, betűk kinézete kissé eltérhet.

## A generálás (generator_gui.py)

1. Egy névleges kör (középpont + sugár R) a kiindulás.
2. **Lefedettség:** teljes kör vagy ívdarab (kezdő- és végszög fokban, a 0°-on át is), a szögek véletlenek vagy egyenletes közűek.
3. **Alakhiba:** nincs / ellipszis (b/a arány; a nagytengely az x tengely mentén) / szabályos sokszög (oldalszám; a csúcsok a névleges körön, az első a 0°-os irányban).
4. **Véletlen hiba:** sugárirányú, egyenletes eloszlású zaj a ±e tartományban (egyetlen paraméter: e; 0 = nincs zaj).
5. **Egyéb hibák:** kiugró pontok (adott arányuk d..2d távolságra kerül a helyétől).
6. **Reprodukálhatóság:** seed; ugyanazzal a seeddel mindig pontosan ugyanaz a ponthalmaz jön ki.

Bármelyik mező módosításakor a ponthalmaz automatikusan újragenerálódik ugyanazzal a seeddel; az „Új véletlen halmaz” gomb új seedet sorsol. Minden hiba csak a pont sugárirányú távolságát változtatja, a szögét nem, így a pontok mindig a megadott íven belül maradnak.

A **„Vizsgálat indítása”** gomb bezárja (elrejti) a generátorablakot, és megnyitja a vizsgáló ablakot, átadva neki a ponthalmazt és a generálás adatait. A vizsgáló ablak **„← Vissza a generátorhoz”** gombja bezárja a vizsgáló ablakot, és újra megjeleníti a generátort a beállított mezőkkel és ponthalmazzal, így módosítás után új vizsgálat indítható. A két ablakot a `_main.py` köti össze; a vizsgáló ablak bezárásakor (X) a program kilép.

## A körillesztés (korillesztes.py)

**Célfüggvény:** egy (a, b) középpontra r a pontok legkisebb, R a legnagyobb távolsága a középponttól; a minimalizálandó hiba a gyűrű szélessége, R − r.

**A három keresőmódszer** (felületük: `f(points, max_iter, seed) -> FitResult`):

| Módszer | Egy iteráció | Kiértékelés / iteráció | Előadás |
|---|---|---|---|
| Hegymászó véletlen újraindítással | a 8 szomszéd megvizsgálása, lépés a legjobbra | 8 | Keresés II., 45. és 50. dia |
| Szimulált hűtés | egy véletlen szomszéd kipróbálása | 1 | Keresés II., 51–53. dia |
| Genetikus algoritmus | egy generáció (véletlen szülők, súlyozott kereszteződés a szülőket összekötő szakaszon, mutáció, a legrosszabbak eldobása) | 40 | Keresés II., 60–66. dia |

A módszerek az előadásokban megadott lépéseket követik, egyszerű ciklusokkal megírva (a lépések számozása a kódban is az előadásét követi). Mivel itt minimalizálunk, az előadás „f(s′) ≥ f(s)” feltétele „f(s′) < f(s)” lesz. A leállási feltétel az iterációk száma, mert a legkisebb szélességet előre nem ismerjük.

Mivel egy iteráció módszerenként más munka, a táblázat a célfüggvény-kiértékelések számát is mutatja. A `fit_all(points, max_iter, seed)` mindhárom módszert lefuttatja ugyanarra a ponthalmazra, ugyanazzal a max_iter értékkel és seeddel. A keresési tartomány a ponthalmaz befoglaló téglalapjának közepe körüli négyzet, amelynek oldala a hosszabbik oldal kétszerese.

## A vizsgáló ablak (vizsgalo_gui.py)

- Megnyitáskor a három módszer egyszer automatikusan lefut (max_iter = 50, seed = 1).
- **Iterációk száma** mező és **Futtatás** gomb: ugyanarra a ponthalmazra más iterációszámmal újra lefuttathatók.
- **Grafikon:** a ponthalmaz (a kiugró pontok pirossal), a névleges (várt) kör és középpont szürkével, a kiválasztott módszer két koncentrikus köre (r és R sugárral) és az illesztett kör ((r + R) / 2 sugárral, ugyanazzal a középponttal).
- **Táblázat:** Módszer, Szélesség (R − r), r, R, Sugár (r + R) / 2, Középpont a, Középpont b, Eltérés a névleges középponttól, Futásidő (s), Célfüggvény-kiértékelések száma. A legkisebb szélességű módszer sora ki van emelve; egy sorra kattintva annak az eredménye látszik a grafikonon.
- **Névleges (várt) sor** (a táblázat első, szürke sora): a generálás középpontja és sugara. A szélesség, r és R ennél a sornál a névleges középpontból mérve értendő, vagyis ekkora gyűrűt okoznak a generált hibák (pl. 0,9-es ellipszisnél kb. a két féltengely különbsége, ±e zajnál kb. 2e). Egy jó módszer ennél nem ad nagyobb szélességet. A kiugró pontok viszont a Csebisev-illesztést elhúzhatják a névleges középponttól.

## A futás grafikonjai (futas_grafikon.py)

A vizsgáló ablak **„Futás grafikonjai”** gombja külön ablakban, ugyanarra a ponthalmazra és a megadott iterációszámmal lefuttatja a három módszert. Futás közben eltárolja, hogy iterációnként hol tart a keresés, és az iterációk végigfutása után kirajzolja. Mindhárom módszer külön grafikont kap:

- vízszintesen az iteráció, függőlegesen a szélesség (R − r), logaritmikus skálán,
- **kék:** az aktuális állapot szélessége (genetikus algoritmusnál a populáció átlaga),
- **zöld:** az eddig talált legjobb szélesség,
- **szürke szaggatott:** a névleges (várt) szélesség.

A grafikonok címe a módszer neve. Az adatokat a `korillesztes.py` módszerei adják: az eredmény `history` listájába a kezdőállapot után és minden iteráció után beírják az (aktuális, legjobb) szélességet. Ez a keresést nem befolyásolja.


## Használat a kódból

A `code_base` mappából futtatva (vagy ha a `code_base` mappa a Python keresési útvonalán van):

```python
from generator.ponthalmaz_generator import generate_points
from kiertekelo import korillesztes as kor

pontok, generation_info = generate_points(
    n=200, radius=100, full_circle=False, arc_start=30, arc_end=200,
    shape="ellipszis", ellipse_ratio=0.9,
    noise=1.5, outlier_percent=5, seed=42)

for eredmeny in kor.fit_all(pontok, max_iter=200, seed=1):
    print(eredmeny.method_name, eredmeny.width, eredmeny.a, eredmeny.b,
          eredmeny.evaluations, eredmeny.run_time)
```
