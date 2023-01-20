# Honfoglaló Legacy
A Honfoglaló Legacy egy webes implementációja a Honfoglaló játéknak.\
A forráskód megtalálható [itt](https://github.com/TomaSajt/honfoglalo-legacy)

## Dokumentáció
- adatok tárolása
  - localstorage?
  - menthető játékállás
- kérdések
  - feleletválasztós
    - 4 lehetőség közül választ a két játékos függetlenül egymástól egyet-egyet
    - nem számít a gyorsaság, csak a helyesség
  - ha mindkettő játékos helyesen válaszolt, akkor tippelős kérdés következik
tippelős
    - a kérdésre a válasz egy szám
    - mindkét játékos egy-egy számot tippel
    - amelyik közelebb van az nyert
    - ha ugyan olyan távol vannak, akkor a gyorsaság is számít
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
    - minden játékos kiválasztja azt a vármegyét, ahonnan el szeretné kezdeni a játékot (ez a bázismegyéje)
      - a bázismegye értéke 1000 pont
      - a bázismegyén egy vár található, ennek 3 tornya van, ez három életet jelent
        - sorrend: pzk zkp kzp 
        -! ha a támadó játékos nyer egy várat támadó körben, ledől egy torony, valamint újra feleletválasztós kérdés következik
        -! egy vagy kettő torony ledöntéséért nem jár pont
        -! ha mindhárom torony ledőlt, a védő játékos minden pontja és területe a támadó játékoshoz kerül, számára vége a játéknak
  - TERJESZKEDÉS
    - minden játékos kiválaszt egy a területeivel szomszédos vármegyét
    - feleletválasztós kérdés dönt arról, hogy megkaphatja-e
    - képernyő alján van jelölve színekkel, hogy melyik játékos következik
    - ha ezt a színes sávot felosztanánk 3-kör hosszú darabokra, akkor mindegyik darabban mindhárom szín szerepel pontosan egyszer (3-permutáció)
  - FELOSZTÁS
    - egy kör menete
      - tippelős kérdések
      - a kérdés nyertese elfoglalhat egy, az eddig elfoglalt területtel szomszédos megyét
      - ezután a 2. helyezett foglal ugyanígy
      - majd az 1. helyezett foglal még egyet
      - ha esetleg foglaláskor nincs szomszédos szabad megye, akkor tetszőleges szabad megye foglalható
      - következő kör kezdődik, amíg el nem fogy a szabad megye
   - HÁBORÚ
      - véletlenül sorsolt sorrendben jönnek a játékosok
      - képernyő alján van jelölve színekkel, hogy melyik játékos következik
      - ha ezt a színes sávot felosztanánk 3-kör hosszú darabokra, akkor mindegyik darabban mindhárom szín szerepel pontosan egyszer (3-permutáció)


egy csík (színes sáv): egy fázis
egy 3-kör hosszú darab: egy kör
egy kör: (Háború esetén) egy csata, más fázisokban szerintem lényegtelen az elnevezése