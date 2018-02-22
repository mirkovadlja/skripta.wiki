### CREATE DATABASE
Za početak rada svakako je potrebno prvo kreirati bazu podataka. Nakon što se odlučimo za ime baze podataka koje je usko povezano sa samim imenom projekta/aplikacije, najčešće je isto kao i samo ime projekta/aplikacije kreira se baza podataka na našem MySQL(MariaDB) serveru. Bazu kreiramo s naredbom _CREATE DATABASE ime-baze_ , gdje je ime-baze ime koje smo odabrali. 
### CHARACTER SET
Prilikom kreiranja baze podataka osim samog imena u početku je potrebno definirati standard odnosno koji skup znakova će baza koristiti, točnije potrebno je omogučiti unos hrvatskh znakova poput ć,č,đ,š i sl. Odmah nakon naredbe _CREATE DATABASE_ se dodaje naredba _DEFAULT CHARACTER SET ime-standarda_  koji je u našem slučaju utf8.

### Napomena
Prilikom kreiranja naše skripte za kreiranje baze i njeno korištenje za izmjene na samoj bazi kao i unos inicijalnih testnih podataka koristi se prije samog kreiranja i naredba za brisanje "stare" baze tako da bismo kreirali našu novu s novom strukturom i podacima. Naredba za brisanje baze podataka je _DROP DATABASE ime-baze_