### USE DATABASE
Nakon kreiranja baze podatka za sve daljnje akcije kao što su kreiranje tablica, unos ili čitanje podataka i sl potrebno je na samom serveru reći koju bazu podataka ćemo koristiti. Naredba koju koristimo je _USE ime-baze_ gdje je ime-baze ime baze podataka koju želimo koristiti. Primjer: ako se baza koju smo kreirali zove _farma_ tada naredba glasi _USE farma_ . 

### CREATE TABLE 
Baza podataka nakon samog kreiranja ne sadrži nikakve tablice, podatke niti bilo što te je portrebno na početku kreirati tablice u koje ćemo spremati naš podatke. Tablica se kreira naredbom _CREATE TABLE ime-tablice ()_ gdje je ime-tablice ime tablice koju kreiramo te se u zagradi definiraju polja koja će ta tablica imati te dodatna svojstva samog polja.

### Polja tablice
Unutar zagrada naredbe _CREATE TABLE ime-tablice()_ se definiraju polja te njihova svojstva i to na naćin da prvo napišemo ime polja, tip podatka polja te dodatne informacije kao što su dopuštamo li NULL vrijednosti unutar tog polja, primarne ključeve i sl. 
Primjer :`CREATE TABLE korisnik(`

`sifra INT NOT NULL AUTO_INCREMENT PRIMARY KEY,`

`ime varchar(50) NOT NULL,`

`prezime varchar(50)`
`)`
```
function test() {
  console.log("notice the blank line before this function?");
}
```