## # A honfoglalo-legacy egy implementálása a Honfoglaló játéknak.\
A forráskód megtalálható [itt](https://github.com/TomaSajt/honfoglalo-legacy)

## Dokumentáció
- adatok tárolása
  - localstorage?
  - menthető játékállás
- kérdések
  - feleletválasztós
    - 4 lehetőség közül választ a két csapat függetlenül egymástól egyet-egyet
    - nem számít a gyorsaság, csak a helyesség
  - ha mindkettő csapat helyesen válaszolt, akkor tippelős kérdés következik
tippelős
    - a kérdésre a válasz egy szám
    - mindkét csapat egy-egy számot tippel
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
  - honfoglaló mintájára magyarország megyéit kell elfoglalni
  - 3 csapat
- játék menete
  - a várak területének kiválasztása (bázisterület sorsolás)
    - minden játékos kiválasztja azt a vármegyét, ahonnan el szeretné kezdeni a játékot (itt lesz a vára)
      - a vár 1000 pontot ér
      - a várnak 3 tornya van, ez három életet jelent
        - ha a támadó játékos nyer egy várat támadó körben, ledől egy torony, valamint újra feleletválasztós kérdés következik 
        - egy vagy kettő torony ledöntéséért nem jár pont
        - HA MINDHÁROM TORONY LEDŐLT, A VÉDŐ JÁTÉKOS MINDEN PONTJA ÉS TERÜLETE A TÁMADÓ JÁTÉKOSHOZ KERÜL
  - maradék vármegyék felosztása
    - egy kör menete
      - tippelős kérdések
      - a kérdés nyertese elfoglalhat egy, az eddig elfoglalt területtel szomszédos megyét
      - ezután a 2. helyezett foglal ugyanígy
      - majd az 1. helyezett foglal mégegyet
      - ha esetleg foglaláskor nincs szomszédos szabad megye, akkor tetszőleges szabad megye foglalható
      - következő kör kezdődik, amíg el nem fogy a szabad megye
    - támadás
      - véletlenül sorsolt sorrendben jönnek a játékosok
      - képernyő alján van jelölve színekkel, hogy melyik csapat következik
      - ha ezt a színes sávot felosztanánk 3-kör hosszú darabokra, akkor mindegyik darabban mindhárom szín szerepel pontosan egyszer (3-permutáció)


