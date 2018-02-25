### USE DATABASE
Nakon kreiranja baze podatka za sve daljnje akcije kao što su kreiranje tablica, unos ili čitanje podataka i sl potrebno je na samom serveru reći koju bazu podataka ćemo koristiti. Naredba koju koristimo je `USE ime-baze;` gdje je ime-baze ime baze podataka koju želimo koristiti. Primjer: ako se baza koju smo kreirali zove _farma_ tada naredba glasi `USE farma;` . 

### CREATE TABLE 
Baza podataka nakon samog kreiranja ne sadrži nikakve tablice, podatke niti bilo što te je portrebno na početku kreirati tablice u koje ćemo spremati naš podatke. Tablica se kreira naredbom `CREATE TABLE ime-tablice ()` gdje je ime-tablice ime tablice koju kreiramo te se u zagradi definiraju polja koja će ta tablica imati te dodatna svojstva samog polja.

### Polja tablice
Unutar zagrada naredbe `CREATE TABLE ime-tablice()` se definiraju polja te njihova svojstva i to na naćin da prvo napišemo ime polja, tip podatka polja te dodatne informacije kao što su dopuštamo li NULL vrijednosti unutar tog polja, primarne ključeve i sl. 
Primjer:
```mysql
CREATE TABLE korisnik(
sifra INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
ime varchar(50) NOT NULL,
prezime varchar(50)
)
```
Tip podatka atributa odabirete sami po porterbi, pa će tako atribut ime biti `VRACHAR(50)` i sl. Više o tipovima podataka možete naći [ovdje](https://github.com/mirkovadlja/skripta/wiki/Tipovi-podataka).
Naredba koju smo koristili pri kreiranju tablice `NOT NULL` znaći da atribut ne smije biti prazno, odnosno prilikom unosa novog zapisa u bazu taj atribut je obavezno popuniti tj mora imati vrijednost. Naredba `AUTO_INCREMENT` obično se koristi za identifikacijske atribute ali moguće je i u drugim sulučajevima. Naredba se koristi za atribut ekojima želimo povećati vrijednost za 1 prilikom svakog novog upisa u bazu bez da mi sami moramo brinuti o prijašnjim upisima tako da se ne može dogoditi da imamo 2 zapisa s istom vrijednosti gdje je atribut postavljen s `AUTO_INCREMENT`. 

### PRIMARY KEY
Primarni ključ je atribut koji služi za identifikaciju zapisa, on je jedinstven, odnosno nema 2 zapisa u tablici s istim primarnim kjučem. Atribut koji je primarni kljuć koristimo za povezivanje s drugim tablicama, dohvat određenog zapisa se također radi pomoću primarnog ključa a definira se s `PRIMARY KEY`. Za usporedbu primarni ključ osobe u hrvatskoj je OIB te je on za svaku osobu jedinstven a koristi se pri identifikaciji, tako da bi naš "PRIMARY KEY" bio oib.