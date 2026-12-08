# Insert i update
1. Uneti žanr 7 „Esej“ (`insertOne`) i dva nova autora odjednom (`insertMany`).
```mongodb
db.Zanr.insertOne({
  _id:7, Naziv:"Esej"
})

db.Autor.insertMany([
  {_id:9, Ime:"Pavle", Prezime:"Momcilovic", Drzava:"Srbija", GodinaRodjenja:2004},
  {_id:10, Ime:"Angelina", Prezime:"Spasic", Drzava:"Srbija", GodinaRodjenja:2005}
])
```
2. Povećati cenu svih knjiga žanra 5 za 10% (`updateMany`, `$mul`).
```mongodb
db.Knjiga.updateMany(
  {ZanrId:5},
  [{$set: {Cena: {$round: {$multiply: ["$Cena", 1.1]}}}}]
)
```
3. Članu 3 dodati telefon u ugnježdeni `Kontakt` (`$set` sa dot notacijom).
```mongodb
db.Clan.updateOne(
  {_id:3},
  {$set: {"Kontakt.telefon": "0641231234"}}}
)
```
4. Obezbediti da žanr sa `_id` 8 ima naziv „Drama“. Ako se kreira, upisati i `createdAt` (`upsert`, `$setOnInsert`).
```mongodb
db.Zanr.updateOne(
  {_id:8},
  {
    $set: {Naziv:"Drama"},
  	$setOnInsert: {createdAt:new Date()}
  },
  {upsert: true}
)
```
5. Knjizi 15 dodati tag „preporuka“ bez dupliranja (`$addToSet`).
```mongodb
db.Knjiga.updateOne(
  {_id:15},
  {$addToSet: {tagovi: "preporuka"}}
)
```

# Find
6. Prikazati knjige koje imaju tag „svemir“ ili „mongodb“.
```mongodb
db.Knjiga.find({tagovi: {$in: ["svemir", "mongodb"]}})
```
7. Prikazati knjige koje imaju i tag „svemir“ i tag „kolonizacija“.
```mongodb
db.Knjiga.find({tagovi: {$all: ["svemir", "kolonizacija"]}})
```
8. Prikazati knjige bez podatka o izdavaču.  
```mongodb
db.Knjiga.find({},{Izdavac:0})
```
9. Prikazati pozajmice koje imaju bar jednu stavku sa kaznom većom od 0 i kreirane su posle 1.1.2026.  
```mongodb
db.Pozajmica.find({
  "StavkaPozajmice.Kazna.iznos": {$gt: 0},
  datum: {$gt: new Date("2026-01-01")}
})
```
10. Prikazati pozajmice kod kojih sve stavke imaju 0 dana kašnjenja (`$not` + `$elemMatch`).  
```mongodb
db.Pozajmica.find(
  {StavkaPozajmice: {
    $not: {$elemMatch: {"Kazna.dana": {$eq: 0}}}
  }}
)
```
11. Prikazati pozajmice sa tačno 3 stavke.  
```mongodb
db.Pozajmica.find(
  {StavkaPozajmice: {$size: 3}}
)
```
12. Prikazati članove iz Beograda ili Niša koji nemaju telefon.  
```mongodb
db.Clan.find({
  Grad: {$in: ["Beograd", "Nis"]},
  "Kontakt.telefon": null
})
```
13. Knjige sortirati po ceni opadajuće, preskočiti prve 3 i prikazati sledećih 5. Posebno prebrojati knjige sa više od 400 strana.
```mongodb
db.Knjiga.find().sort({Cena:-1}).skip(3).limit(5)

db.Knjiga.countDocuments({BrojStrana: {$gt: 400}})
```

# Agregatni tok
## Lakse
14. Koliko knjiga ima po žanru?  
```mongodb
db.Knjiga.aggregate(
  {$group: {
    _id: "$ZanrId",
    brojKnjiga: {$sum: 1}
  }}
)
```
15. Prikazati prosečnu cenu i prosečan broj strana po žanru. 
```mongodb
db.Knjiga.aggregate(
  {$group: {
    _id: "$ZanrId",
    prosecnaCena: {$avg: "$Cena"},
    prosecanBrojStrana: {$avg: "$BrojStrana"}
  }}
)
```
16. Za svaku pozajmicu prikazati broj, broj stavki i ukupnu kaznu (`$project` sa `$size` i `$sum` nad nizom).  
```mongodb
db.Pozajmica.aggregate([
  {$project: {
    broj:1,
    brojStavki: {$size: "$StavkaPozajmice"},
    ukupnaKazna: {$sum: "$StavkaPozajmice.Kazna.iznos"}
  }}
])
```
17. Koliko je pozajmica napravljeno po filijali, godini i mesecu?  
```mongodb
db.Pozajmica.aggregate([
  {$project: {
    Filijala:1,
    Godina: {$year: "$datum"},
    Mesec: {$month: "$datum"}
  }},
  {$group: {
    _id: ["$Filijala", "$Godina", "$Mesec"],
    brojPozajmica: {$sum: 1}
  }}
])
```
18. Koliko članova ima po gradu i kategoriji?  
```mongodb
db.Clan.aggregate([
  {$group: {
    _id: ["$Grad", "$Kategorija"],
    brojClanova: {$sum: 1}
  }}
])
```
19. Prikazati knjige sa nazivom žanra i prezimenom autora (dva `$lookup`-a).  
```mongodb
db.Knjiga.aggregate([
  {$lookup: {
    from:"Zanr",
    localField:"ZanrId",
    foreignField:"_id",
    as:"Zanr"
  }},
  {$lookup: {
    from:"Autor",
    localField:"AutorId",
    foreignField:"_id",
    as:"Autor"
  }},
  {$project: {
    Naziv:1,
    nazivZanra:"$Zanr.Naziv",
    prezimeAutora:"$Autor.Prezime"
  }}
])
```
20. Prikazati sve žanrove sa brojem knjiga, uključujući one bez knjiga.  
```mongodb
	db.Zanr.aggregate([
  {$lookup: {
    from:"Knjiga",
    localField:"_id",
    foreignField:"ZanrId",
    as:"Knjiga"
  }},
  {$project: {
    _id: 0,
    Naziv: 1,
    brojKnjiga: {$size: "$Knjiga"}
  }}
])
```
21. Prikazati sve knjige u jednom „spljoštenom“ dokumentu sa nazivom izdavača. Ako ga nema, upisati „NEPOZNAT IZDAVAC“ (`$replaceWith`, `$ifNull`).
```mongodb
db.Knjiga.aggregate([
  {$project: {
    _id:0,
    Naslov:1,
    Izdavac: {$ifNull: ["$Izdavac.Naziv", "NEPOZNAT IZDAVAC"]}
  }}
])
```

## Srednje
22. Prikazati ukupnu kaznu po članu, samo za članove sa kaznom većom od 50, sa imenom i prezimenom.  
```mongodb
db.Clan.aggregate([
  {$lookup: {
    from:"Pozajmica",
    localField:"_id",
    foreignField:"ClanId",
    as:"Pozajmica"
  }},
  {$unwind: "$Pozajmica"},
  {$unwind: "$Pozajmica.StavkaPozajmice"},
  {$group: {
    _id:"$_id",
    Ime: {$first: "$Ime"},
    Prezime: {$first: "$Prezime"},
    ukupnaKazna: {$sum: "$Pozajmica.StavkaPozajmice.Kazna.iznos"}
  }},
  {$project: {
    _id:0,
    Ime:1,
    Prezime:1,
    ukupnaKazna:1
  }}
])
```
23. Prikazati TOP 3 najčešće pozajmljivane knjige u 2025. sa naslovom. Uzeti sve stavke.  
```mongodb
db.Knjiga.aggregate([
  {$lookup: {
    from:"Pozajmica",
    localField:"_id",
    foreignField:"StavkaPozajmice.Knjiga_id",
    as:"Pozajmica"
  }},
  {$unwind:"$Pozajmica"},
  {$match: {"Pozajmica.datum": {$gte: new Date("2025-01-01"), $lte: new Date("2025-12-31")}}},
  {$group: {
    _id:"$Naslov",
    brojPozajmljivanja: {$sum: 1}
  }},
  {$sort: {brojPozajmljivanja:-1}},
  {$limit:3},
  {$project: {
    Naslov:1,
    brojPozajmljivanja:1
  }}
])
```
24. Prikazati prosečnu ocenu po knjizi, samo za knjige sa bar 2 ocene, sa naslovom.  
```mongodb
db.Knjiga.aggregate([
  {$lookup: {
    from:"Recenzija",
    localField:"_id",
    foreignField:"KnjigaId",
    as:"Recenzija"
  }},
  {$unwind:"$Recenzija"},
  {$group: {
    _id:"$Naslov",
    brojOcena: {$sum:1},
    prosecnaOcena: {$avg: "$Recenzija.Ocena"}
  }},
  {$match: {brojOcena: {$gte:2}}},
  {$project: {
    Naslov:1,
    prosecnaOcena:1
  }}
])
```
25. Prikazati broj knjiga po tagu, sortirano opadajuće (`$unwind` nad `tagovi`).  
```mongodb
db.Knjiga.aggregate([
  {$unwind: "$tagovi"},
  {$group: {
    _id:"$tagovi",
    brojKnjiga: {$sum:1}
  }},
  {$sort: {brojKnjiga:-1}}
])
```
26. Prikazati ukupnu zaradu od kazni po godini i mesecu pozajmice, samo za stavke sa kaznom većom od 0.  
```mongodb
db.Pozajmica.aggregate([
  {$unwind: "$StavkaPozajmice"},
  {$match: {"StavkaPozajmice.Kazna.iznos": {$gt: 0}}},
  {$project: {
    godina: {$year: "$datum"},
    mesec: {$month: "$datum"},
    StavkaPozajmice: 1
  }},
  {$group: {
    _id: ["$godina", "$mesec"],
    zaradaOdKazne: {$sum: "$StavkaPozajmice.Kazna.iznos"}
  }}
])
```
28. Prikazati za svakog člana broj različitih pozajmljenih knjiga i listu njihovih naslova (`$addToSet`).  
```mongodb
db.Clan.aggregate([
  {$lookup: {
    from:"Pozajmica",
    localField:"_id",
    foreignField:"ClanId",
    as:"Pozajmica"
  }},
  {$unwind: "$Pozajmica"},
  {$unwind: "$Pozajmica.StavkaPozajmice"},
  {$lookup: {
    from:"Knjiga",
    localField:"Pozajmica.StavkaPozajmice.Knjiga_id",
    foreignField:"_id",
    as:"Knjiga"
  }},
  {$unwind: "$Knjiga"},
  {$group: {
    _id:"$_id",
    Ime: {$first: "$Ime"},
    Prezime: {$first: "$Prezime"},
    naslovi: {$addToSet: "$Knjiga.Naslov"}
  }},
  {$project: {
    Ime:1,
    Prezime:1,
    brojNaslova: {$size: "$naslovi"},
    naslovi:1
  }}
])
```

# Brisanje
36. Obrisati sve recenzije starije od 1.1.2026 (`deleteMany`).  
37. Obrisati jednu pozajmicu iz filijale „Zemun“ i objasniti zašto `deleteOne` briše samo jednu, iako ih ima više.