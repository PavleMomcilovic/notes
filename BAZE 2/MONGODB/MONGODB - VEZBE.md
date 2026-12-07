# Dodavanje
Sitaksa za insert:
```mongodb
<field1>: <value1>...
ili Dokument: {<field1>: <value1>, <field2>: <value2>}
```

Vecinu komandi radimo preko basha, tj. mongosh-a. Mongo predstavlja bazu koja koristi dokumenta za cuvanje podataka i u njoj imamo kolekcije, koje mozemo da uporedimo sa klasama u SQL-u.
```mongodb
vezbe> db.TipProizvoda.insertOne({_id:1, Naziv:"Laptop"})
```

Izmedju viticastih zagrada se nalaze dokumenti, tj objekti. U sustini MongoDB koristi JSON notaciju.

# Azuriranje
Ukoliko koristimo update bez $set, onda ce se sva polja koja nisu prosledjena *obrisati iz postojeceg dokumenta*. Ukoliko koristimo update sa $set onda ce polja koja nisu prosledjena ostati zadrzana.

**replaceOne** - identicno kao update bez $set
**updateOne** - identicno kao update sa $set
**updateOne sa upsert opcijom** - isto kao updateOne, s tim sto ako objekat nije pronadjen, dodaje se novi u kolekciju
**updateMany** - azurira sva polja koja su prosledjena u listi i sva prosledjena polja ce imati istu vrednost 

Ukoliko zelimo u MongoDB da pozovemo trenutni datum koristimo *new Date()*.
```mongodb
db.Otpremnica.updateOne(
  {broj:111},
  {$set: {datum:new Date()}}
)
```

Ukoliko zelimo da kada upsert-ujemo neko polje dodamo drugacija polja, onda mozemo za to da koristimo komandu **$setOnInsert**.
```mongodb
db.TipProizvoda.updateOne(
 { _id: 11 },
 { $set: { Naziv: "Tablet" }, $setOnInsert: { createdAt: new Date() }},
 { upsert: true }
);
```

# Pretraga
Za pretragu u MongoDb koristimo funkciju find().

*Prikazati sve TIpove Proizvoda:*
```mongodb
db.TipProizvoda.find()
```

*Prikazati Tipove Proizvoda s id-jem 1:*
```mongodb
db.TipProizvoda.findOne({_id:1})
```

*Za sve proizvode prikazati sve razlicite ID-jeve tipova proizvoda:*
```mongodb
db.Proizvod.distinct("TipProizvodaId")
```

## Operatori poredjenja
- **$cmp** - vraca razlicite vrednosti u zavisnosti od odnosa poredjenih ulaza:
	- 0 - ako su jednaki
	- -1  - ako je vrednost prvog izraza manja od vrednosti drugog izraza
	- 1 - ako je vrednost prvog izraza veca od vrednosti drugog izraza
- **$eq** - vraca true ako su vrednosti dva izraza jednake
- **$gt** - greater than (>)
- **$gte** - greater than or equal (>=)
- **$in** - vraca true ako je vrednost posmatranog polja jednaka nekoj od vrednosti iz navedenog niza
- **$lt** - less than (<)
- **$lte** - less than or equal (<=)
- **$ne** - not equal (!=)
- **$nin** - not in, suprotno od in jelte
```mongodb
db.Otpremnica.find({
  "StavkaOtpremnice.otpremljenaKolicina": {$lt: 4},
  datum: {$gt: new Date("2015-01-01")}
})
```
- **$all** - vraca true ukoliko polje koje sadrzi niz obuhvata sve vrednosti navedene u zadatom nizu, bez obzira na njihov redosled
```mongodb
db.Proizvod.find({ Boja: { $all: [ "zlatna", "bela" ] }})
```

## Logicki operatori
- **$and**
- **$not**
- **$nor**
- **$or**
```mongodb
db.Otpremnica.find({$or: [{broj:111}, {MestoIsporuke:"Novi Sad"}]})
```

## Dodatne funkcije
- **sort()** - sortira dokument prema jednom ili vise polja, 1 oznacava rastuci, a -1 opadajuci redosled sortiranja
- **skip()** - omogucava preskakanje zadatog broja dokumenata u rezultatu upita, uzimajuci u obzir njihov redosled
- **limit()** - omogucava ogranicavanje broja dokumenata koji ce biti prikazani u rezultatu upita
- **$exists** - ukoliko je vrednost ovog polja *true*, operator vraca sva dokumenta koja sadrze ovo polje i gde je vrednost ovog polja null, dok ako je *false*, vraca sva dokumenta koja ne sadrze dato polje (*polje: {\$exists: false}*)
```mongodb
db.Proizvod.find({dimenzije: {$exists:false}})
```
- **countDocuments()** - vraca broj dokumenata koji zadovoljavaju dati uslov pretrage
- **$size** - omogucava pretragu dokumenata kod kojih niz sadrzi tacno zadati broj elemenata
```mongodb
db.Otpremnica.find({StavkaOtpremnice: {$size:2}})
```
- **$slice** - omogucava ogranicenje broja elemenata koji ce biti prikazani u rezultatu upita. Moze se definisati broj elemenata za prikaz, ako i broj elemenata koji ce biti preskoceni
- **$elemMatch** - omogucava da se uslov primeni na pojedinacni element niza tako da svi navedeni kriterijumi vaze za isti element tog niza, tj. *postoji element niza koji zadovoljava uslov*
```mongodb
db.Otpremnica.find({
  StavkaOtpremnice: {
    $elemMatch: {otpremljenaKolicina: {$lt:6}}
  },
  datum: {$gt: new Date("2015-01-01")}
})
```

# Agregiranje podataka
**Agregatni tok** omogucava obradu i transformaciju dokumenata kroz niz medjusobno povezanih faza. Svaka faza obradjuje dokumente dobijene iz prethodne faze i prosledjuje rezultat narednoj fazi.

Opsta sintaksa:
```mongodb
db.naziv_kolekcije.aggregatre([
  { $tipFaze1: {kriterijumi}},
  { $tipFaze2: {kriterijumi, izracunavanja}},
  ...
])
```

Faze:
- **$addFields** - dodajte nova polja u dokumente, dodaje nova polja u izlazne dokumente, koji sadrze i postojeca polja iz ulazinih dokumenata i novododata polja
- **$collStats** - vraca statisticke pokazatelje nad pozvanom kolekcijom ili pogledom
- **$count** - vraca broj dokumenata
- **$densify** - kreira nove dokumente u nizu dokumenata gde nedostaju odredjene vrednosti u polju
- **$documents** - vraca dokumenta koja zadovoljavaju ulazni izraz
- **$fill** - popunjava null vrednosti i vrednosti polja koje nedostaju u dokumentima
- **$group** - grupise ulazne dokumente pomocu specificnog izraza za identifikaciju grupa i primenjuje izraze za izracunavanje, na svaku grupu. Izlazni dokumenti sadrze samo polje identifikatora i, ako je navedeno, akumulirana polja
- **$indexStats** - vraca statistiku u vezi sa upotrebom svakog indeksa za kolekciju
- **$limit** - prosledjuje prvih n neizmenjenih dokumenata u agregirani tok gde je n navedeno ogranicenje. Za svaki ulazni dokument pre n dokumenata izlazi 1, a posle n dokumenata 0
- **$lookup** - sprovodi levo spoljno spajanje sa drugom kolekcijom u istoj bazi podataka u cilju filtriranja dokumenata iz "spojene" kolekcije za obradu.
	- *from* - kolekcija s kojom spajamo
	- *localField* - polje ulaznog dokumenta
	- *foreignField* - polje druge kolekcije
	- *as* - naziv izlaznog niza
- **$match** - filtrira tok dokumenata da bi dozvolio da samo odgovarajuci dokumenti prodju neizmenjeni u sledecu fazu toka. Funkcionise kao WHERE u SQL-u. Ako je nakon grupisanja onda kao HAVING.
- **$merge** - Upisuje rezultujuce dokumente agregatnog toka u kolekciju. Ova faza moze da inkorporira rezultate u izlaznu kolekciju. Neophodno je da bude poslednja faza u agregatnom toku.
- **$out** - Upisuje rezultujuce dokumente agregatnog toka u kolekciju. Neophodno je da bude poslednja faza u agregatnom toku.
- **$project** - preoblikuje svaki dokument u toku, na primer dodavanjem novih ili uklanjanjem postojecih polja. Za uklanjanje postojecih polja moze se koristiti i faza *\$unset*
- **$replaceRoot/\$replaceWith** - menja dokument navedenim ugnjezdenim dokumentom. Vrsi zamenu svih postojecih polja u ulaznom dokumentu. 
- **$sample** - nasumicno bira odredjen broj dokumenata iz datog unosa
- **$unwind** - sluzi za rasclanjivanje niza unutar dokumenta, tako sto se svaki element niza prikazuje u obliku zasebnog dokumenta
	- *path* - naziv niza cije elemente je potrebno rasclaniti
	- *includeArrayIndex* - opcioni parametar koji omogucava prikazivanje indeksa elemenata izvornog niza
	- *preserveNullAndEmptyArrays* - odredjuje da li ce elementi sa null ili praznim sadrzajem biti zadrzani u rezultatu

# Brisanje
Za brisanje mozemo koristiti **deleteOne()** i **deleteMany()**.