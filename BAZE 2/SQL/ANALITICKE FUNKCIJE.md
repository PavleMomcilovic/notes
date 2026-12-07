# Funkcije za izvestavanje
**ROLLUP** - sadrzi agregatne vrednosti po grupama, medju zbirove (po prvom kriterijumu iz *GROUP BY*, po prva dva itd.) i ukupan zbir.

**CUBE** - prosiruje skup podataka koji se dobijaju primenom ROLLUP-a i dodaje i medju zbirove po svakom od kriterijuma iz GROUP BY-a.
```sql
SELECT [kolona/izraz], agregatne_funkcije
FROM ...
[WHERE ...]
GROUP BY [ROLLUP/CUBE] (kriterijum/lista_kriterijuma)
[HAVING ...]
[ORDER BY ...];
```

Glavna razlika izmedju ROLLUP i CUBE je to sto za na primer listu kriterijuma (kol1, kol2, kol3), ROLLUP grupise po svim kriterijumima, pa po prva dva, pa po prvom i na kraju nijednom, dok CUBE grupise po svakoj mogucoj kombinaciji zadatih kriterijuma.
Tj. **ROLLUP** za n kriterijuma ima *n+1* skupova grupisanja dok **CUBE** za n kriterijuma ima *2^n* skupova grupisanja.

**GROUPING** - funkcija koja se koristi sa ROLLUP i CUBE operatorima da bi se oznacilo poreklo NULL vrednosti. Ova funkcija moze vratiti vrednosti *{0, 1}*.
1. **Vrednost "0"** - odredjeni kriterijum je koriscen za izracunavanje agregatne vrednosti i NULL predstavlja *vrednost koju ta kolona ima u izabranom redu*.
2. **Vrednost "1"** - odredjeni kriterijum NIJE koriscen za izracunavanje agregatne vrednosti i NULL je *vrednost kreirana od strane ROLLUP ili CUBE operatora*, kao rezultat grupisanja.

**GROUPING SETS** - funkcija koja nam omogucava definisanje visestrukog grupisanja u istom upitu. Rezultati svih grupisanja su spojeni sa *UNION ALL* operatorom.
```sql
GROUP BY ROLLUP(kol1, kol2)
<=>
GROUP BY GROUPING SETS (
	(kol1, kol2),
	(kol1),
	()
)
```

**Kompozitne kolone** - tretiranje grupe kolona kao celine; zagradama se objedinjuju kolone koje ulaze u sastav kompozitne kolone.
```sql
GROUP BY ROLLUP (kol1, (kol2, kol3))
```

**PIVOT/UNPIVOT** - omogucava transformaciju velikog broja redova u manji broj, tipicno sa vise kolona.
Upotreba **PIVOT** operatora unutar SELECT naredbe omogucava *prikazivanje podataka kolona u novim kolonama*, uz istovremeno agregiranje.
Operator **UNPIVOT** ne vraca tabelu na "prvobitno stanje", vec *rotira podatke pronadjene u vise kolona jednog reda u jednu kolonu*. Prebacuje kolone u redove.

## Skladiste podataka
**Skladiste podataka** je integrisana, nepromenljiva, vremenski zavisna kolekcija podataka orijentisana na teme koja pruza podrsku procesima odlucivanja menadzmenta.

U skladistu podataka se cuvaju velike kolicine podataka iz razlicitih izvora, organizovane tako da omogucavaju analizu, izvestavanje i donosenje odluka.

Sadrzi istorijske podatke, optimizovano je za citanje i analitiku, a podaci su stabilni, integrisani i struktuirani.

# Sintaksa analitickih funkcija
```sql
analiticka_funkcija (argumenti)
OVER (analiticka klauzula)
```
**OVER** analiticka klauzula *oznacava da se funkcija izvrsava nad rezultatom upita*.

**PARTITION BY** analiticka klauzula *deli rezultate upita u grupe, na osnovu jednog ili vise izraza*. Ukoliko se izostavi uslov, svi redovi rezultata se tretiraju kao jedna grupa.
U upitu se moze naci vise analitickih funkcija, sa istim ili razlicitim PARTITION BY uslovima.

**ORDER BY** analiticka klauzula definise nacin sortiranja unutar particije. Za sortiranje celokupnog rezultata potrebno je koristiti ORDER BY na nivou upita.