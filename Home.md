# Honfoglaló Legacy
A Honfoglaló Legacy egy webes implementációja a Honfoglaló játéknak.\
A forráskód megtalálható [itt](https://github.com/TomaSajt/honfoglalo-legacy)

## Dokumentáció
- adatok tárolása
  - localstorage?
  - menthető játékállás
- kérdések
  - feleletválasztós
    - 4 válaszlehetőség közül választ a két játékos függetlenül egymástól egyet-egyet
    - nem számít a gyorsaság, csak a helyesség
  - ha mindkettő játékos helyesen válaszolt, akkor tippelős kérdés következik
tippelős
    - a kérdésre a válasz egy szám
    - mindkét játékos egy-egy számot tippel
    - amelyik közelebb van az nyert
    - ha ugyanolyan távol vannak, akkor a gyorsaság is számít
  - beállítható időlimit
- kérdés formátum
```ts
type Question = GuessQuestion | ChoiceQuestion
type GuessQuestion = {
    type: "guess",
    solution: number
}
type ChoiceQuestion = {
    type: "choice",
    options: [string, string, string, string],
    solution: 1 | 2 | 3 | 4 
}
```
- kérdés-set-ek
  - kérdéseket tartalmaznak
  - exportálható JSON-ba, mint kérdés-tömb
- játék-felállás
  - kérdés-set kiválasztható az elején
  - honfoglaló mintájára Magyarország vármegyéit kell elfoglalni
  - 3 játékos
- játék menete
  - BÁZISTERÜLET SORSOLÁS (ez egy fázis)
    - minden játékos kiválasztja azt a vármegyét, ahonnan el szeretné kezdeni a játékot (ez a bázisvármegyéje)
      - a bázisvármegye értéke 1000 pont
      - a bázisvármegyén egy vár található, ennek 3 tornya van, ez három életet jelent
        - sorrend: pzk (piros zöld kék)
        -! ha a támadó játékos ezt támadja és nyer egy várat támadó körben, ledől egy torony, valamint újra feleletválasztós kérdés következik
        -! egy vagy kettő torony ledöntéséért nem jár pont
        -! ha mindhárom torony ledőlt, a védő játékos minden pontja és területe a támadó játékoshoz kerül, számára vége a játéknak
  - TERJESZKEDÉS
    - feleletválasztós kérdések
    - egy kör menete
      - minden játékos kiválaszt egy a területeivel szomszédos vármegyét
      - fent írtak alapján a helyes válasz esetén megkapja a kiválasztott vármegyét
      - a képernyő alján van jelölve színekkel, hogy melyik játékos következik
    - hat kör van ebből maximum, a sorrend: pzk zkp kpz pkz zpk kzp
    - ha az ötödik kör befejezése után nem marad legalább három szabad vármegye, akkor a hatodik kör kimarad
  - FELOSZTÁS
    - tippelős kérdések
    - (ha van még szabad vármegye) egy kör menete
      - a kérdés nyertese elfoglalhat egy, az eddig elfoglalt területekkel szomszédos megyét
      - ha esetleg foglaláskor nincs szomszédos szabad megye, akkor tetszőleges szabad megye foglalható
      - következő kör kezdődik, amíg el nem fogy a szabad vármegye
      - maximum 16 kör, átlagosan 2-6
   - HÁBORÚ
      - egy kör menete
        - minden még aktív játékosnak végre kell hajtania támadást egy a területével szomszédos vármegye ellen
        - ha a támadó játékos nyer, megkapja a vármegyét
      - a képernyő alján van jelölve színekkel, hogy melyik játékos következik (ez ugyanaz, mint a terjeszkedés során, tehát: pzk zkp kpz pkz zpk kzp)
- pontozás
  - a várak 1000 pontot érnek
    - egy torony ledöntése nem változtat a pontokon
    - a ledöntött torony értéke 1000 pont marad a megszerő játékos javára
  - a TERJESZKEDÉS során szerzett vármegyék 200 pontot érnek
  - a FELOSZTÁS során szerzett vármegyék 300 pontot érnek
  - a HÁBORÚ során szerzett területek értéke 400 pont




egy csík (színes sáv): egy fázis
egy 3-kör hosszú darab: egy kör
egy kör: (Háború esetén) egy csata, más fázisokban szerintem lényegtelen az elnevezése