# Utils osztály

***

Egy olyan osztály, amiben alap funkciók vannak, amiket külön ki lehetett szervezni
egy osztályba hogy kényelmesen elérhetőek legyenek, illetve nem játszottak olyan
szerepet, hogy az egyes komponensekben legyenek.

***

## Változók/tulajdonságok

| Változó/tulajdonság | Leírás |
| ------------------- | ------ |
| emailRegex | Email ellenőrzésére használható reguláris kifejezés |

## Metódusok

| Metódus | Feladat |
| ------- | ------- |
| checkEmail | Az email cím ellenőrzésére szolgál Regex segítségével |
| sendSubscribe | Feliratkozás elküldését szolgáló async metódus ami Axios segítségével hívna meg egy endpointot a szerver oldalán, de csak imitálva van szerver nélkül jelen esetben, így a response null a példa kedvéért |

***

| Visszalépés |
| ----------- |
| [Home](https://github.com/KDMashy/sudoku-frontend/wiki) |