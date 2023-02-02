# Honfoglaló Legacy
A Honfoglaló Legacy egy webes implementációja a Honfoglaló játéknak.\
A forráskód megtalálható [itt](https://github.com/TomaSajt/honfoglalo-legacy)

## A játék

### játék-felállás
- kérdés-set kiválasztható az elején
- honfoglaló mintájára Magyarország vármegyéit kell elfoglalni
- 3 játékos
### játék menete
1. BÁZISTERÜLET SORSOLÁS (ez egy fázis)
  - minden játékos kiválasztja azt a vármegyét, ahonnan el szeretné kezdeni a játékot (ez a bázisvármegyéje)
    - a bázisvármegye értéke 1000 pont
    - a bázisvármegyén egy vár található, ennek 3 tornya van, ez három életet jelent
      - sorrend: pzk (piros zöld kék)
      - ! ha a támadó játékos ezt támadja és nyer egy várat támadó körben, ledől egy torony, valamint újra feleletválasztós kérdés következik
      - ! egy vagy kettő torony ledöntéséért nem jár pont
      - ! ha mindhárom torony ledőlt, a védő játékos minden pontja és területe a támadó játékoshoz kerül, számára vége a játéknak
2. TERJESZKEDÉS
  - feleletválasztós kérdések
  - egy kör menete
    - minden játékos kiválaszt egy a területeivel szomszédos vármegyét
    - fent írtak alapján a helyes válasz esetén megkapja a kiválasztott vármegyét
    - a képernyő alján van jelölve színekkel, hogy melyik játékos következik
  - hat kör van ebből maximum, a sorrend: pzk zkp kpz pkz zpk kzp
  - ha az ötödik kör befejezése után nem marad legalább három szabad vármegye, akkor a hatodik kör kimarad
3. FELOSZTÁS
  - tippelős kérdések
  - (ha van még szabad vármegye) egy kör menete
    - a kérdés nyertese elfoglalhat egy, az eddig elfoglalt területekkel szomszédos megyét
    - ha esetleg foglaláskor nincs szomszédos szabad vármegye, akkor tetszőleges szabad megye foglalható
    - következő kör kezdődik, amíg el nem fogy a szabad vármegye
    - maximum 16 kör, átlagosan 2-6
4. HÁBORÚ
  - egy kör menete
    - minden még aktív játékosnak végre kell hajtania támadást egy a területével szomszédos vármegye ellen
    - ha a támadó játékos nyer, megkapja a vármegyét
    - a képernyő alján van jelölve színekkel, hogy melyik játékos következik (ez ugyanaz, mint a terjeszkedés során, tehát: pzk zkp kpz pkz zpk kzp)
### pontozás
- a várak 1000 pontot érnek
  - egy torony ledöntése nem változtat a pontokon
  - a ledöntött torony értéke 1000 pont marad a várat elfoglaló játékos javára
- a TERJESZKEDÉS során szerzett vármegyék 200 pontot érnek
  - a FELOSZTÁS során szerzett vármegyék 300 pontot érnek
- a HÁBORÚ során szerzett területek értéke 400 pont

### nyertes
- a játékot az nyeri, aki a legtöbb pontot szerzi, a második a második legtöbb pontot szerző játékos, a harmadik pedig, aki maradt

### kérdések
- feleletválasztós
  - 1 helyes megoldás
  - 4 válaszlehetőség közül választanak a játékosok egyet-egyet (függetlenül egymástól)
  - nem számít a gyorsaság, csak a helyesség
- tippelős
  - a kérdésre a válasz egy szám
  - a játékosok egy-egy számot tippelnek
  - a választól való távolság alapján vannak sorrendbe állítva a játékosok
  - ha ugyanolyan távol vannak, akkor a gyorsaság is számít
- beállítható időlimit
### kérdés-set-ek
  - kérdéseket tartalmaznak
  - exportálható JSON-ba, mint kérdés-tömb

### játék mentése
  - in-memory + localstorage

## A kérdésszerkesztő
- a főmenüből érhető el
- itt lehet felvenni kérdéseket, amiket játék közben fog használni a program
- mindkét kérdéstípus létrehozható
- feleletválasztós kérdésnél zöld jelölőnégyzet jelöli a helyes megoldást, piros négyzetre kattintva áthelyezhető
