# Honfoglaló Legacy
A Honfoglaló Legacy egy webes implementációja a Honfoglaló játéknak.\
A forráskód megtalálható [itt](https://github.com/TomaSajt/honfoglalo-legacy)

## Játék létrehozása, folytatása
- a főmenüben a `Játék` gombra kattintva a megkezdett játékok listáját láthatjuk
- a megkezdett játékok listája alatti részben hozhatunk létre egy újabb játékot
- egy korábban elindított játékot a `Folytatás` gombbal lehet folytatni
- egy korábban elindított játékot a `Törlés` gombbal lehet törölni

## A játék

### A játék célja
- a Honfoglaló mintájára Magyarország vármegyéit kell elfoglalni

### A játék menete
- 3 játékos játszik egymás ellen (piros, zöld és kék)
#### 1. fázis - BÁZISTERÜLET SORSOLÁS
  - minden játékos kiválasztja azt a vármegyét, ahonnan el szeretné kezdeni a játékot (ez a bázisvármegyéje)
    - a bázisvármegye értéke 1000 pont
    - a bázisvármegyén egy vár található, ennek 3 tornya van, ez három életet jelent
      - sorrend: pzk (piros zöld kék)
      - ha a támadó játékos ezt támadja és nyer egy várat támadó körben, ledől egy torony, valamint újra feleletválasztós kérdés következik
      - egy vagy kettő torony ledöntéséért nem jár pont
      - ha mindhárom torony ledőlt, a védő játékos minden pontja és területe a támadó játékoshoz kerül, számára vége a játéknak
#### 2. fázis - TERJESZKEDÉS
  - feleletválasztós kérdések
  - egy kör menete
    - minden játékos kiválaszt egy a területeivel szomszédos vármegyét
    - fent írtak alapján a helyes válasz esetén megkapja a kiválasztott vármegyét
    - a képernyő alján van jelölve színekkel, hogy melyik játékos következik
  - hat kör van ebből maximum, a sorrend: pzk zkp kpz pkz zpk kzp
  - ha az ötödik kör befejezése után nem marad legalább három szabad vármegye, akkor a hatodik kör kimarad
#### 3. fázis - FELOSZTÁS
  - tippelős kérdések
  - (ha van még szabad vármegye) egy kör menete
    - a kérdés nyertese elfoglalhat egy, az eddig elfoglalt területekkel szomszédos megyét
    - ha esetleg foglaláskor nincs szomszédos szabad vármegye, akkor tetszőleges szabad megye foglalható
    - következő kör kezdődik, amíg el nem fogy a szabad vármegye
    - maximum 16 kör, átlagosan 2-6
#### 4. fázis - HÁBORÚ
  - egy kör menete
    - minden még aktív játékosnak végre kell hajtania támadást egy a területével szomszédos vármegye ellen
    - ha a támadó játékos nyer, megkapja a vármegyét
    - a képernyő alján van jelölve színekkel, hogy melyik játékos következik (ez ugyanaz, mint a terjeszkedés során, tehát: pzk zkp kpz pkz zpk kzp)

### Pontozás
- a várak 1000 pontot érnek
  - egy torony ledöntése nem változtat a pontokon
  - a ledöntött torony értéke 1000 pont marad a várat elfoglaló játékos javára
- a TERJESZKEDÉS során szerzett vármegyék 200 pontot érnek
  - a FELOSZTÁS során szerzett vármegyék 300 pontot érnek
- a HÁBORÚ során szerzett területek értéke 400 pont

### A játék nyertese
- a játékot az nyeri, aki a legtöbb pontot szerzi, a második a második legtöbb pontot szerző játékos, a harmadik pedig, aki maradt

## További információk

### Kérdések
- a jelenlegi implementációban nincsenek beépítve még kérdések
  - a kérdések eredményét élőben tartott vetélkedő során ajánljuk eldönteni
  - csak az eredményt kell betáplálni a programnak
- feleletválasztós
  - 1 helyes megoldás
  - 4 válaszlehetőség közül választanak a játékosok egyet-egyet (függetlenül egymástól)
  - nem számít a gyorsaság, csak a helyesség
- tippelős
  - a kérdésre a válasz egy szám
  - a játékosok egy-egy számot tippelnek
  - a választól való távolság alapján vannak sorrendbe állítva a játékosok
  - ha ugyanolyan távol vannak, akkor a gyorsaság is számít

### A játékállások tárolása
  - minden lépés után a böngésző memóriáában van mentve a játékállás
    - ez azt jelenti, hogy ha a böngésző adatai tölődnek, akkor a megkezdett játékok is törlődnek

