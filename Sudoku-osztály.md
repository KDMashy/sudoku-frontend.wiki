# Sudoku class

***

A sudoku kezelésére szánt objektum. Rendelkezik egy konstruktorral, létrehozáskor 9x9 csupa nulla mátrixot ad.
A megoldás egy metódusa, az objektumnak a mátrixát állítja át ami később lekérhető.

***

## Változók/tulajdonságok

| Változó/tulajdonság | Leírás |
| ------------------- | ------ |
| sudokuMtx | Alapértékekkel(0) feltöltött 9x9-es tömb, mátrix |

## Metódusok

| Metódus | Feladat |
| ------- | ------- |
| constructor | Fixen 9x9-es 0-kból álló mátrixot ad vissza mint az objektum tulajdonsága |
| solve | A feladat megoldására szolgál, magában foglalja a safe metódust is, és folyamatosan ellenőrzi, hogy megfelelő adat kerül e be a mátrixba a folyamat során, illetve hogy a végére ért e a beadott mátrixnak, vissza kell adnia hogy megoldható, vagy nem (Ezen része nemtudom mennyire működött megfelelően, mivel elméletileg jó, viszont az alkalmazásban rákényszerültem a safe függvény máshol való használatára hogy megfelelően működjön) |
| safe | Megnézi a megadott mátrix megadott koordinátáin található megadott számmal, hogy a Sudoku szabályainak megfelelően elhelyezhető-e az adott helyen, ha nem, akkor visszaad egy false értéket és másik számot néz meg következőnek a solve metódusban |

***

| Visszalépés |
| ----------- |
| [Home](https://github.com/KDMashy/sudoku-frontend/wiki) |