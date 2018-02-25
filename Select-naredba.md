### Odabir svih zapisa iz tablice

Za odabir, čitanje podataka tablice koristi se naredba `SELECT`. Ukoliko želimo odabrati sve zapise iz neke tablice koristimo naredbu `SELECT * FROM ime_tablice;`. U upitu znak * označava da želimo odabrati sve atribute iz tablice, dok `FROM ime_tablice` nam govori iz koje tablice uzimamo podatke. Dakle ako želimo sve podatke iz tablice korisnik koju smo definirali ranije ([Kreiranje tablica i strukture baze podataka](https://github.com/mirkovadlja/skripta/wiki/Kreiranje-tablica-i-strukture-baze-podataka)) korisimo naredbu 
```mysql
SELECT * FROM korisnik;
```
Ovaj upit nam vraća sve zapise sa svim atributima, u ovom slučaju sve korisnike s njihovom šifrom, imenom i prezimenom.
Ukoliko nam je potrebanm samo određen set atributa dakle ne svi atributi jednostavno unutar upita napišemo koje atribute želimo. Pa tako ako iz gore navedene tablice želimo samo ime i prezime ali ne i šifru tada upit glasi 
```mysql
SELECT ime, prezime FROM korisnik;
```
Još jedna korisna opcija za koju će se pokazati potreba kasnije prilikom čitanja podataka iz više tablica je "davanje nadimaka" atributima odnosno definiranje kako će nam se u rezultatu upita nazivati koje polje i ključna riječ je `AS`. Izrazito korisna funkcionalnost kada imamo podatke iz 2 tablice s istim imenom. Npr imamo tablicu automobila koja ima atribut naziv i imamo proizvođača koji ima atribut naziv, tada prilikom selecta iz te dvije tablice bismo dobili rezultat s 2 stributa s istim imenom te je tada korisno koristiti gore navedenu funksionalnost tako da nam se naziv automobila prikazuje kao naziv_automobila, a naziv proizvođača kao naziv_proizvođača. Na našoj tablici tu funkcionalnost bismo mogli iskoristiti na slijedeći način
```mysql
SELECT 
ime AS ime_korisnika
prezime AS prezime_korisnika
FROM korisnik;
```

### LIMIT

Naredba koja se koristi kada nam je potreban određeni broj podataka iz tablice. Koristi se prilikom paginacija stranica prilikom prikaza rezultata i sl. U naredbi `LIMIT start , count` definiramo od kojeg zapisa počinjemo(start) te koliko zapisa želimo(count). 
Primjer: ako želimo prvih 10 zapisa iz tablice tada tada upit glasi
```mysql
SELECT * FROM korisnik LIMIT 0,10;
```  
Primjer: ako želimo 20 zapisa počevši od 12. zapisa u bazi tada upit glasi
```mysql
SELECT * FROM korisnik LIMIT 12,20; 
```