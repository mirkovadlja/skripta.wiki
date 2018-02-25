### DELETE

Naredba za brisanje je jedna od jednostavnijih i potrebno je samo navesti iz koje tablice brišemo zapise.
Naredba `DELETE FROM korisnik` briše sve zapise iz tablice korisnik. Ukoliko želimo obrisati pojedinačni zapis odnosno set neke zapise ali ne i sve tada koristimo uvijet `WHERE` o kojem više možete pročitati na Where naredba. 
Primjer brisanja svih zapisa iz tablice automobil 
```mysql
DELETE FROM automobil;
```
Primjer brisanja svih automobila naziva Opel
```mysql
DELETE FROM automobil WHERE naziv = 'Opel'; 
```
Primjer brisanja automobila kojemu je sifra 4
```mysql
DELETE FROM automobil WHERE sifra = 4;
```
