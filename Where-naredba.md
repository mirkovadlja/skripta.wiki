### WHERE
Kada se rade akcije na bazi bilo da se radi o čitanju podataka, unosu ili brisanju istih potrebno je definirati na koje podatke se te akcije odnose. Najlakši scenarij je onaj kada se akcije odnose na sve zapise i tada nam `WHERE` nije niti potreban, ali kada želimo akcije primjeniti samo na određene zapise tada pomoću `WHERE` definiramo uvijete po kojima se akcije izvršavaju. 
Primjerice da želimo obrisati zapis s šifrom 3 tada jednostavno nakon `DELETE` naredbe i definiranja iz koje tablice brišemo dodajemo uvijet `WHERE sifra = 3`
```mysql
DELETE FROM korisnik WHERE sifra = 3;
```
Dakako bilo bi prejednostavno da je sve tako. Često nam treba više uvjeta, recimo u pretragama ili čitanju zapisa baze. Kada želimo spojiti više uvjeta koristimo `OR` (ili) i `AND` (i) , te ih spajamo kao logičke operatore. Primjer da nam želimo iz tablice sve korisnike koji se zovu Ivan i žive u Osijeku. Tada bi naš upit izgledao ovako
```mysql
SELECT * 
FROM korisnik
WHERE ime = 'Ivan'
AND grad = 'Osijek';
```
ako želimo slučajno sve korisnike koji se **ili** zovu Ivan **ili** žive u Osijeku tada upit izgleda ovako
```mysql
SELECT *
FROM korisnik
WHERE ime = 'Ivan'
OR grad = 'Osijek'
```

### LIKE
Osim zadavanja uvjeta tako da točno znamo što tražimo i koristimo = za pronalaženje zapisa nekada želimo zapise koji sadrže određenu riječ ili određenu rečenicu, naravno kada govorimo o tekstualnom tipu podatka. Za tu svrhu koristimo `LIKE`. Ukoliko ne znamo nastavak ili ono što prethodi našem izrazu pretrage tada koristimo znak `%`.
Primjer kada znamo kako počinje zapis koji tražimo ali ne i kako završava upit glasi `polje LIKE 'izraz%'`, obratno ako znamo kako završava li ne i počinje tada upit glasi `polje LIKE '%izraz'` i za kraj ako ne znamo gdje se unutar zapisa(teksta) nalazi koristimo `polje LIKE '%izraz%'`
```mysql
SELECT *
FROM posts
WHERE sadržaj LIKE '%pada kiša%'
```
Ovakav uput nam daje sve zapise koji negdje u tekstu imaju izraz "pada kiša" bez obzira gdje se u tekstu nalazi.

