# SolverPage

***

Ezen az oldalon történik a varázslat, látható alapvetően egy 9x9-es beviteli tábla,
amibe be lehet adni a feladványt. Ha nem megoldható, értesíti a felhasználót, ha megoldható,
akkor megoldja a feladványt egy lehetséges feltöltéssel. A felhasználó által megadott adatok
zöld háttérrel lesznek feltüntetve a megoldás után.

***

## Metódusok

| Metódus | Feladat |
| ------- | ------- |
| checkMtx | Megnézi és átszinezi a felhasználó által kitöltött négyzetek hátterét |
| setMtx | onClick event a megoldás gombra kattintva, beolvassa a Sudoku táblán található adatokat, és megoldja, majd újratölti az oldalt ( ekkor már megjelenik a megoldás is) |
| delMtx | Kiüríti, és alaphelyzetbe állítja a Sudoku táblát, és a sütikben tárolt adatait, frissíti az oldalt hogy újratöltse a táblát |

> useEffect volt használva a checkMtx metódus működéséhez

***

| Visszalépés |
| ----------- |
| [Home](https://github.com/KDMashy/sudoku-frontend/wiki) |