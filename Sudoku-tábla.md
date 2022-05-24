# Sudoku tábla

***

Több komponensből épül fel, így spórolván a kóddal. Az alap verzióban nem volt ennyire
túlkomplikált, mint amilyen lett, viszont sokkal átláthatóbb és konfigurálhatóbb a
különböző komponensekben.

***

Automatikusan tölti fel a program a sütikben eltárolt adatok alapján, ez az első induláskor
egy 9x9 csupa nulla mátrix, később a megoldást követően az elmentett megoldott 9x9-es mátrixot
jeleníti meg.

***

## A táblát felépítő komponensek

| Komponens | Feladat |
| --------- | ------- |
| SudokuInput | A beviteli mezőket tartalmazza, 3 db-ot egymás mellett |
| SudokuFields | A SudokuInput komponenst tartalmazza 3-szor, így alakul ki egy 3x3-mas négyzet |
| SudokuPart | A SudokuFields komponenst tartalmazza 3-szor, így kialakítva egy 3x9-es oszlopot |
| SudokuTable | A SudokuPart komponenst tartalmazza 3-szor, így kialakítva a teljes 9x9-es táblát |

> Algoritmussal lett volna eredetileg megoldva, ami megfelelő html formát adott vissza, de nem tudta JSX elementként megjeleníteni, ezért folyamodtam ilyen eszközökhöz, az egyes komponensek kérnek x és y értékeket hogy megfelelően ellegyenek helyezve, és feltöltve.

> A felépítés célja az, hogy a megfelelő design-ot amit terveztem rá tudjam illeszteni

> A feltöltése is a komponensben történik, első alkalommal megnézi hogy üres-e a megadott süti, vagy létezik-e egyáltalán, ha nem, akkor csupa 0 mátrixot ad, és üres táblát jelenít meg, különben nem generál. Amikor az input fieldekig jut jön szóba a feltöltés.

> A feltöltés során beolvassa sütiből a táblát, amin a 0 értékeket üres stringgé alakítja megjelenítésben, különben megjeleníti a megfelelő számot a megfelelő helyen. setValue metódus intézi.

***

| Visszalépés |
| ----------- |
| [Home](https://github.com/KDMashy/sudoku-frontend/wiki) |