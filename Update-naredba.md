### UPDATE

Naredba s kojom se mjenjaju podaci koji su već zapisani u tablici je `UPDATE`. Naredba se koristi na način da se nakon naredbe kaže u kojoj tablici mjenjamo zapis te koje kojim atriutima dodajemo koje vrijednosti.
```mysql
UPDATE ime_tablice SET atribut1 = vrijednost1, atribut2 = vrijednost2;
```
U gore navedenom upitu se mijenja više vrijednosti i to na način da ih se samo nabroji razmaknuto zarezom, a sami upit mijenja sve zapise u bazi tj svim zapisima u bazi postavlje zadane vrijednosti na zadane atribute.
Ukoliko želimo izmjeniti vrijednost samo jednom zapisu izmjeniti vrijednosti tada koristimo `WHERE` uvijet.
Primjer izmjene atributa zapisa u tablici korisnik kojemu je šifra jednaka 1¸.
```mysql
UPDATE korisnik SET ime = 'Pero', prezime = 'Perić' WHERE sifra = 1;
```