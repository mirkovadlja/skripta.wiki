### INSERT INTO
Za unos podataka, novih zapisa u tablicu koristi se naredba `INSERT INTO` i to na naćin da kažemo u koju tablicu unosimo, koje atribute(polja), te vrijednosti. 
```mysql
INSERT INTO ime_tablice(atribut1, atribut2, atribut3) 
VALUES(vrijednost1, vrijednost2, vrijednost3);
```

Ukoliko želimo unjeti više zapisa jednim upitom u bazu tada nakon naredbe VALUES samo nadodamo nove zagrade s novim vrijednostima razmaknute zarezom
```mysql
INSERT INTO ime_tablice(atribut1, atribut2, atribut3)
VALUES(vrijednost1, vrijednost2, vrijednost3),
(vrijednost4, vrijednost5, vrijdnost6);
```

Primjer unosa korisnika u tablicu korisnik definiranu ranije ([tablica](https://github.com/mirkovadlja/skripta/wiki/Kreiranje-tablica-i-strukture-baze-podataka))
```mysql
INSERT INTO korisnik(ime, prezime) 
VALUES('Pero', 'Perić'),
('Marko', 'Markić'),
('Ivo', 'Ivić');
```

Više o načinima unosa pojedinih tipova podataka možete naći [ovdje](https://github.com/mirkovadlja/skripta/wiki/Tipovi-podataka)

NAPOMENA: U insert naredbi moraju biti zadani svi atributi i njihove vrijednosti koji imaju NOT NULL svojstvo, odnosno koji ne smiju biti bez vrijednosti.