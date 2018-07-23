# 1. Uvod

Ovo poglavlje sadrži specifikaciju softverskih zahtjeva prema IEEE Std 830-1998 standardu. Specifikacija softverskih zahtjeva opisuje se kroz sljedeća podpoglavlja: svrh, opseg, definicije, reference i pregled.

## 1.1 Svrha

Svrha ovog dokumenta je opisati funkcionalnosti aplikacije i uloga koje aplikacija podržava. Dokumentacija je namijenjena kao pomoć budućim korisnicima.

## 1.2 Opseg

Aplikacija „WoodYou“ namijenjena je da omogući praćenje poslovanja tvrtkama drvne industrije, točnije stolarskim obrtima koji izrađuju namještaj po mjeri. Radnici će moći dodavati klijente za koje će se nešto raditi, te se tim klijentima onda dodijeljuju projekti. Tim projektima će sami klijenti moći pratiti postotak završenosti. Radnici će morati skenirati kodove gotovih djelova da se ažurira stanje projekta. Projekti će uzmati materijal koji će se ažurirati na skladištu i postoji potpora za naručivanje robe, te ispis statističkih podataka.

## 1.3 Definicije, akronimi, kratice

Obrt: stolaski obrt koji se bavi izradom namještaja po mjeri

## 1.4 Reference

IEEE Software Engineering Standards Committee, “IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications”, October 20, 1998.

## 1.5 Pregled

Nastavak dokumentacije sadrži opis aplikacije koji je detaljnije opisan kroz sljedeća poglavlja: prespektiva proizvoda, funkcionalnosti aplikacije, korisnički zahtjevi, ograničenja

# 2. Opis aplikacije

## 2.1 Perspektiva proizvoda

Naše skromno iskustvo vezano uz rad drvne industrije, točnije obrta nam je pokazalo da trenutno nema programa za praćenje rada tih obrta, te smo tu vidili priliku popuniti tu prazninu. Naša aplikacija će biti samosatalna i neće ovisiti o drugim apliakcijama, te će sa svojim funkcionalnostima  poboljšati rad tih obrta na način da će omogućiti praćenje skladišta, kijenta, projekta u tijeku, te izdavanje računa i narudžbenica preko aplikacije. Zbog manjka sličnih aplikacija ova će aplikacija definitivno biti korisna za ciljano tržište. Ovo je početna osnovna verzija aplikacije koja će, u slučaju veće zainteresiranosti biti unaprijeđena u sljedećim verzijama.

## 2.2 Funkcije proizvoda

* **Prijava i registracija novih korisnika** - Prilikom pokretanja aplikacije zaposlenik (korisnik aplikacije) se prijavljuje sa svojim korisničkim imenom i lozinkom kako bi započeo s radom. Ukoliko zaposlenik nema korisnički račun, administrator ga treba registrirati. U slučaju pogrešnog unosa pojavljuje se odgovarajuća poruka. 

* **Upravljanje klijentima** - Ova funkcionalnost ostvaruje kroz formu za upravljanje klijentima koja nudi mogućnosti unosa, ažuriranja i brisanja klijenata. Podaci o klijentima se unose u bazu podataka. Ti podaci će se kasnije koristiti za dodijeliti projekt kupcu.

* **Upravljanje projektima** – kroz formu za upravljanje projektima unose se novi projekti kojima se dodijeljuje klijent, faze i izračunava procijenjeno potrebno vrijeme za završiti projekt. Faze se za pojedini projekt uređuju preko forme za faze gdje se one dodaju, brišu ili mijenjaju, uz uvjet da za pokrenuti projekt samo šef (administrator) može mijenjati ili brisati faze. Faze može samo administrator definirati preko forme za definiranje faza gdje se unosi materijal i procijenjeno potrebno vrijeme za završiti fazu.  Preko unesenih faza izračunava se potrebni materijal za projekt i u slučaju procijenjenog eventualnog manjka materijala, javlja se odgovarajuća poruka. Projekt sa ispravnim unosom može se pokrenuti što rezervira materijal na skladištu i zabranjuje izmjene faza običnim korisnicima.

* **Praćenje projekta** – Mobilna aplikacija u koju se radnik prijavi sa svojim korisničkim imenom i lozinkom omogućava radniku da skeniranjem QR koda na djelu proizvoda koji se dobiva krajem jedne faze, označi tu fazu kao gotovu i to se ažurira u bazi podataka. Klijent može preko web-servisa može upisati referentni kod preko kojeg se dobave podaci o njegovom projektu.

* **Upravljanje narudžbama** – Preko forme za naručivanje bira se dobavljač za kojeg se izrađuje narudžbenica i unose se materijali koji se naručuju. Postoji forma za materijale kojima se dodaju, ažuriraju i brišu materijali. Nakon ispravnog unosa podataka u narudžbenicu, generira se pdf datoteka narudžbenice koja se može spremiti ili isprintati.

* **Upravljanje skladištem** – Forma skladište služi za pregled materijala i njihovu količinu na skladištu uključujući pretragu prema nazivu. Sadrži formu za zaprimanje koja se koristi za unos podataka sa primke, te se time mijenja količina materijala na skladištu.

* **Izdavanje računa** – Kroz formu za izdavanje računa odabire se klijent iz baze, te mu se onda na račun stavaljaju obavljanje usluge ili prodani artikli, a za projekt se cijena sama izračunava prema fazama koje uključuje. Kroz ukupnu cijenu izračunava se PDV i može se dodati eventualni rabat na račun.

* **Prikaz statističkih podataka** – Statistički podaci se prikazuju na grafikonima, a korisnik bira prema čemu se filtriraju.

## 2.3 Karakteristike korisnika

Za pravilno korištenje aplikacije korisnici moraju imati opće poznavanje način rada računala i preporučljivo je da imaju priješnje iskustvo u radu s računalom.

## 2.4 Ograničenja

Za rad na aplikaciji potrebno je računalo na koje je instalirana aplikacija i .NET Framework 4.0, te miš i tipkovnica za upravljanje s računalom.

# 3. Specifični zahtjevi

Ovo poglavlje sadrži detaljan opis funkcionalnosti aplikacije koji uključuje dijagrame.

## 3.1 Arhitektura sustava

Sustav se sastoji od korisnika koji koriste računala na kojima je instalirana aplikacija. Ta računala moraju imati vezu s internetom da aplikacija može pristupiti poslužitelju na kojem je uspostavljena baza podataka i u koju se spremaju podaci. Tim podacima i poslužiteljem se upravlja preko Microsoft MySQL Server aplikacije. 

![Arhitektura sustava](https://github.com/foivz/r18040/blob/master/wiki/arhitektura.jpg)
<p align="center">Slika 4. Arhitketura sustava</p>

## 3.2 ERA model

ERA model na slici označava stanje baze podataka, gdje je svak tablica u modelu tablica u bazi podataka sa istim stupcima iogrničenjima. Model se sastoji od 11 tablica: Račun, Korisnik, Projekt, Projekt_ima_fazu, Faza, Faza_ima_materijal, Materijal, Narudzbenica, Stavka_narudzbenice, Klijent i Tip_klijenta. Tablica Korisnik sadrži podatke o korisniku: korisničko ime, lozinka, razinu prava, ime i prezime. Korisničko ime i lozinka moraju biti jedinstveni kako se korisnici ne bi miješali. Tablica Račun sadrži podatke koji stoje na računu: datum izdavanja, cijena sa i bez pdv-a, te iznos pdv-a, korisnik koji je izdao račun i projekta kojeg se račun radi. Jedan korisnik može izdati više računa, a račun se izdaje samo za jedan projekt. Tablica Projekt sadrži ime, datum početka, potrebno vrijeme i datum završetka. Potrebno vrijeme se računa prema trajanju faza koje su dodijeljene projektu, te se tako dobiva i datum završetka. Korisnik može pokrenuti više projekta, ali projekt je pokrenut od samo jednog korisnika, a važnije je da projekt može imati više faza, a pojedina faza može biti na više projekata. Projekt također ima samo jednog klijenta za koje se izvodi, ali klijent može imati više projekata vezano na sebe. Faza ima svoje ime, trajanje i cijenu, te sadrži više materijala, a materijal može biti na više faza. Materijal ima svoje ime i trenutnu kolicinu. Pojedina vrsta materijala se nabavlja od jednog klijenta, a klijent može dobavljati više vrsta materijala. Tablica Klijent koristi se za vođenje evidencije o dobavljačima i kupcima. Sama tablica ima polja ime, oib i adresa, te je određena pomoćnom tablicom Tip_klijenta koja pokazuje koji je to tip klijenta. Narudžbenica ima datum izdavanja i sastoji se od više stavki materijala gdje piše naručena količina materijala. Narudžbenicu može napraviti samo jedan korisnik, ali korisnik može izraditi više narudžbenica, te ista pravila vrijedi za klijenta(dobavljača).

![ERA model](https://github.com/foivz/r18040/blob/master/wiki/era_dijagram.jpg)
<p align="center">Slika 5. ERA model</p>

## 3.3 Slučajevi korištenja

Za aplikaciju "WoodYou" prikazati ćemo tri slučaja korištenja putem opisa i dijagrama slijeda.

### 3.3.1 Slučaj korištenja Upravljanje klijentima

![Tablica slučaja korištenja Upravljanje klijentima](https://github.com/foivz/r18040/blob/master/wiki/uc1.png)

„Upravljanje klijentima“ je slučaj korištenja koji ima par opcija. Prva opcija je unos novih klijenata. Svi podaci o klijentu dohvaćaju se i unose kroz bazu podataka. Druga opcija je da se novi i stari klijenti mogu ažužirati. Također postoji i opcija brisanja klijenata, za slučaj da klijent odustane od projekta.

![Dijagram aktivnosti Upravljanje klijentima](https://github.com/foivz/r18040/blob/master/wiki/Upravljanje_klijentima.jpg)
<p align="center">Slika 6. Dijagram aktivnosti Upravljanje klijentima</p>

Korisnik se prvo mora prijaviti sa svojim korisničkim imenom i lozinkom. Nakon što je korisnik prijavljen nudi mu se opcija pregleda klijenata. Korisnik otvara opciju pregleda klijenata te ju može urediti ili obrisati. Također može i dodati novog klijenta gdje je potrebno unijeti ime, oib, adresu i tip klijenta. Nakon unosa podataka za novog klijenta korisnik potvrđuje unos. Ukoliko se klijenti samo uređuju, te vrijednosti se ažuriraju u bazi, a ako se dodaju novi klijenti, podaci se spremaju u bazu i forma se zatvara.

### 3.3.2 Slučaj korištenja Upravljanje projektima

![Tablica slučaja korištenja Upravljanje projektima](https://github.com/foivz/r18040/blob/master/wiki/uc2.png)

Za ovaj slučaj prethodno je bilo potrebno da se korisnik prijavi u sustav, te je odabrao opciju upravljanje projektima u izborniku. Ova funkcionalnost za običnog korisnika(radnika) nudi mogućnosti otvaranje novog projekta i dodavanja faza u projekt. Faze su već definirane i korisnik ih samo biram prema potrebama koje je kupac odredio. Korisnik može i brisati faze dok je projekt u stanju pripreme. Projekt se treba staviti u stanje izrade da bi se zaključale faze i da bi se na skladištu rezervirao materijal, u slučaju manjaka materijala prikazati će se odgovarajuća poruka. Administrator(šef) sa većim ovlastima može odrediti nove faze sa njihovim atributima i mijenjati atribute faza, te može mijenjati aktivne projekte. Na aktivnim projektima može brisati i dodavati faze. Funkcionalnost naravno omogućuje pregled svih projekata i njihovih faza.

![Dijagram aktivnosti Upravljanje projektima](https://github.com/foivz/r18040/blob/master/wiki/Upravljanje_projektima.jpg)
<p align="center">Slika 7. Dijagram aktivnosti Upravljanje projektima</p>

Korisnik pristiskom na gumb za upravljanje projektima radi zahtjev za otvaranje forme za upravljanje projektima. Prethodno je bilo potrebno prijaviti se u aplikaciju. Na formi za upravljanje projektima nalazi se gumb za dodavanje novog projekta koji otvara formu projekta, gumb za pretraživanje koje omogućuje pretraživanje prema nazivu projekta ili nazivu kupca, gumb za brisanje projekta koji je vidljiv samo administratoru i gumb za zaključavanje projekta tj. prebacivanje projekta u aktivno stanje. Dvoklikom na projekt u listi otvara se forma za projekt u kojoj se nalaze u odgovarajućim poljima ispisani podaci o projektu. Na formi za projekt nalaze se gumbi za dodavanje nove faze i brisanje faze, te gumb za stvaranje nove faze koji je dostupan samo administratoru. Brisanje faze je u slučaju aktivnog projekta vidljiv samo administratoru. Gumb za dodavanje faze i stvaranje faze vode na formu za faze gdje se faze mogu pretraživati prema nazivu i ispisuju se podaci označene faze. Razlika je između mogućnosti prema gumbu koji se koristi za ući na formu za faze. Gumb za stvaranje faze onda omogućuje da se ispisani atributi faza mijenjaju ili da se u ta mjesta upisuju novi atributi za novu fazu. Pretraživanjem se dohvaćaju podaci iz baze podataka, a zapisuju se tek potvrđivanjem i zatvaranjem forme.

### 3.3.3 Slučaj korištenja Praćenje projekata (Radnici)

Slučaj korištenja "Praćenje projekta (Radnici)" odnosi se samo na Android aplikaciju. Kako bi korisnik koristio ovu funkcionalnost mora posjedovati pametni telefon sa sustavom Android minimalne verzije 6.0 te instaliranu aplikaciju "WoodYou" i korisnički račun.

![Tablica slučaja korištenja Praćenje projekata (Radnici)](https://github.com/foivz/r18040/blob/master/wiki/uc3.png)

U ovom slučaju korištenja korisniku se prikazuje popis aktivnih projekta te može odabrati jednog od njih. Kada je korisnik odabrao željeni projekt, otvara se opcija skeniranja QR koda. Ukoliko je skeniranje bilo uspješno, korisniku se ispisuju detalji skenirane faze te korisnik može zaključati fazu ili odustati.

![Dijagram aktivnosti Praćenje projekata (Radnici)](https://github.com/foivz/r18040/blob/master/wiki/uc_pracenje_projekata_radnici.jpg)
<p align="center">Slika 8. Dijagram aktivnosti Praćenje projekata</p>

Prilikom pokretanja aplikacije, otvara se aktivnost s aktivnim projektima, koje aplikacija dohvaća iz baze podataka. Pritiskom na neki od aktivnih projekata otvara se aktivnost za skeniranje QR koda. Ukoliko je skeniranje uspješno, odnosno QR kod odgovara nekoj od faza, otvara se nova aktivnost s prikazom detalja skenirane faze, koje dohvaća putem baze podataka. Na toj aktivnosti nalazi se i gumb za zaključavanje faze, kojim se izmjenjuje zapis u bazi, te skenirana faza u odabranom projektu postaje zaključana. Nakon toga se aktivnost uništava, te se nastavlja aktivnost glavnog izbornika.

## 3.4 Dijagram klasa

![Dijagram klasa](https://github.com/foivz/r18040/blob/master/wiki/dijagram_klasa.jpg)
<p align="center">Slika 9. Dijagram klasa desktop aplikacije</p>

![Dijagram klasa - Android](https://github.com/foivz/r18040/blob/master/wiki/dijagram_klasa_android.jpg)
<p align="center">Slika 10. Dijagram klasa android aplikacije</p>
