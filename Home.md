SVEUČILIŠTE U ZAGREBU
FAKULTET ORGANIZACIJE I INFORMATIKE
V A R A Ž D I N
Karlo Pepelnik
Upravljanje baze podataka hotela
SEMINARSKI RAD
Varaždin, 2021.
SVEUČILIŠTE U ZAGREBU
FAKULTET ORGANIZACIJE I INFORMATIKE
V A R A Ž D I N
Karlo Pepelnik
JMBAG: 0016135265
Studij: Poslovni sustavi
Upravljanje baze podataka hotela
SEMINARSKI RAD
Mentorica:
mag.inf. Snježana Križanić
Varaždin, siječanj 2021.
iii
Karlo Pepelnik
Izjava o izvornosti
Izjavljujem da je moj završni/diplomski rad izvorni rezultat mojeg rada te da se u izradi istoga
nisam koristio drugim izvorima osim onima koji su u njemu navedeni. Za izradu rada su
korištene etički prikladne i prihvatljive metode i tehnike rada.
 Autor potvrdio prihvaćanjem odredbi u sustavu FOI-radovi
_______________________________________________________________________
iv
Sadržaj
Uvod...................................................................................................................................... 1
Baza podataka ...................................................................................................................... 2
Aplikacijska domena.............................................................................................................10
Zaključak..............................................................................................................................14
1
Uvod
U svakom poslovnom sustavu se nalazi veći ili manji broj podataka koji zahtjevaju pohranu,
obradu ili prosljeđivanje. Iznimka tome nije niti hotelski sustav, koji od svojih početaka zahtjeva
pamćenje velikog broja podataka i njihovo obrađivanje. U početku se sve radilo ručno, pisano
na papiru i spremano u registratore, ali se modernizacijom taj zapis prenosi na osobna
računala, u baze podataka i na udaljene servere. Zahvaljujući tome, rezervacije je moguće
obavljati na daljinu, bez potrebe prethodnog dolaska u hotel, a baš time se bavimo u ovom
projektnom zadatku. Upoznati ćemo se sa programskim alatima koji su omogućili realizaciju
ovog projekta, kao i sustavom za upravljanje bazom podataka i na poslijetku razvojnim
sučeljem koji je omogućio izradu aplikacije za lakše korištenje bazom podataka.
Aplikacija preko koje je stvorena baza podataka jest Microsoft Visual studio, u kojoj su također
napravljene i tablice, stvoreni primarni i vanjski ključevi kao i pogledi i ograničenja.
Sustav za upravljanje bazama podataka jest Microsoft Azure SQL Server, iako je na početku
trebao biti PhpMyAdmin MySQL, ali je zbog problema u povezivanju sa razvojnim alatom u
dogovoru sa profesoricom promjenjen u MS Azure. Zahvaljujući tome se ostvarila odlična
interakcija između razvojnog alata i SQL servera, pošto su oboje u vlasništvu kompanije
Microsoft.
Programski alat korišten za izradu aplikacije jest IntelliJ IDEA Ultimate od kompanije JetBrains,
čiju licencu sam iskoristio u sklopu njihovog studentskog paketa, u kojem dolazi i DataGrip
korišten na laboratorijskim vježbama. Aplikacija je izrađena u programskom jeziku Java.
2
Baza podataka
Za početak pogledajmo ERA model, odnosno model entiteta, relacija i atributa, koji je generiran
unutar Microsoft Visual Studio programa pomoću posebnog inserta u dodatku za SQL
naredbe. Zapravo se radi o jednostavnoj konzolnoj aplikaciji preko .NET Frameworka u
programskom jeziku C#. Nasreću, od korisnika se ne zahtjeva nikakvo znanje tog jezika, pošto
se radi o gotovoj aplikaciji. Item iz kataloga Visual C#-a koji koristimo jest ADO.NET Entitiy
Data Model, kojeg odaberemo i zatim uzmemo shemu, server ili pojedine tablice koje želimo
generirati u svoj ERA model.
3
Prvenstveno je za potrebe prototipa projekta ERA model napravljen u draw.io alatu.
Radi lakše preglednosti, sve tablice i njihove atribute ćemo uvesti u jednu grafičku tablicu ovdje
u wordu.
Naziv tablice Atributi i tip podatka
koristi gost_id(int), usluga_id(int)
gost gost_id(int), ime(varchar(50)),
prezime(varchar(50)), OIB(bigint),
kontakt(varchar(100)),
vrsta_placanja_id(int)
vrsta_placanja vrsta_placanja_id(int),
naziv_placanja(varchar (50)), popust(int)
usluga usluga_id(int), opis_usluge(varchar(50)),
cijena_usluge(int), zaposlenik_id(int)
rezervira gost_id(int), soba_id(int),
rezervira_od(date), rezervira_do(date),
zaposlenik_id(int)
soba soba_id(int), kat(int), vrsta_sobe_id(int)
vrsta_sobe vrsta_sobe_id(int), opis_sobe(varchar(50)),
cijena_sobe(int)
hotel hotel_id(int), naziv_hotela(varchar(50)),
adresa(varchar(50)), kontakt(varchar(50)), 
4
web_stranica(varchar(50)),
broj_zvjezdica(int)
zaposlenik zaposlenik_id(int), ime(varchar(50)),
prezime(varchar(50)), OIB(bigint),
hotel_id(int), vrsta_zaposlenika_id(int)
vrsta_zaposlenika vrsta_zaposlenika_id(int),
opis_vrste(varchar(50)), plaća(int)
ERA model se sastoji od 10 tablica koje su povezane na različite načine, a u nastavku ćemo
svaku pobliže proučiti i pojasniti njezinu funkciju u samom konačnom modelu.
Prva tablica koju promatramo jest tablica Hotel. Entitete ove tablice ćemo radi bolje
preglednosti, kao i sve naredne tablice, prikazati u obliku tablice.
Hotel
hotel_id jedinstveni identifikator hotela, koji ujedno
predstavlja i primarni ključ, ali i vanjski ključ
za pojedine tablice
naziv_hotela predstavlja ime hotela
adresa sadrži adresu lokacije hotela
kontakt prikazuje telefonski kontakt broj
web_stranica web mjesto hotela radi dobivanja informacija
broj_zvjezdica rating hotela po raznim web stranicama
U slučaju ovog projekta, u tablici Hotel se nalazi samo jedan hotel, pošto se radi o rezervaciji
za samo jedan hotel, ali je baza tako napravljena da može bez problema funkcionirati sa više
različitih hotela.
Sljedećih nekoliko tablica jesu pomoćne tablice za neke glavne, koje su povezana vezama 1:M
i služe isključivo za dopunjavanje glavnih tablica dodatnim podacima, koji su kategorizirani. U
nastavku ćemo iste proanalizirati.
Vrsta zaposlenika
vrsta_zaposlenika_id primarni ključ tablice vrsta zaposlenika, koja
ujedino i numerira vrste zaposlenika
serijskim načinom, počevši od 1 i čija
vrijednost mora biti unikatna
5
opis_vrste u ovom redu tablice se opisuje koja je vrsta
zaposlenika s obzirom na radno mjesto koje
obavlja i neke beneficije i dopuštenja koja se
dobivaju sa određenom vrstom
plaća ova stavka prikazuje kolika je plaća
pojedinog zaposlenika ovisno o vrsti posla
Sljedeća pomoćna tablica jest tablica vrsta_sobe, u kojoj se za pojedinu sobu specificira opis
i cijena.
Vrsta sobe
vrsta_sobe_id predstavlja primarni ključ tablice vrsta_sobe,
gdje se vrste sobe numeriraju inkrementalno
i svaka vrsta ima svoj jedinstveni broj,
odnosno šifru
opis_sobe u ovom retku tablice se ukratko opisuje vrsta
sobe u smislu je li ona jednokrevetna,
dvokrevetna, da li ima u sklopu sebe balkon
i slično
cijena_sobe u ovome retku se specificira cijena određene
sobe
Posljednja tablica ovakve vrste jest tablica vrsta_placanja, u kojoj su navedene sve metode
plaćanja usluga hotela kojima korisnik plaća iste.
Vrsta plaćanja
vrsta_placanja_id primarni ključ ove tablice, unikatna vrijednost
za svaku metodu naplate usluga koja je
vezana uz jedinstvenu šifru
naziv_placanja ukratko se opisuje pojedini način plaćanja, u
glavnom su to gotovinsko plaćanje, te 
6
plaćanje kreditnom ili bankovnom karticom
tekućeg računa
popust popust na pojedini način plaćanja se
ostvaruje primjerice kod plaćanja gotovinom
Zatim u nastavku slijede ostale glavne tablice ovog modela, a koje se prvenstveno odnose na
osobe koje imaju neku vrstu interakcije sa hotelom, bili to zaposlenici ili gosti. Pogledajmo prvo
tablicu zaposlenika.
Zaposlenik
zaposlenik_id predstavlja primarni ključ ove tablice, kod
koje se svakome zaposleniku dodjeljuje
jedinstveni broj, odnosno šifra po kojoj se oni
mogu referencirati u drugim tablicama
ime red u kojem je zapisano ime zaposlenika
prezime red u kojem je zapisano prezime zaposlenika
OIB red koji sadrži osobni identifikacijski broj
zaposlenika, koji ne predstavlja važnu
funkciju u referenciranju na druge tablice,
već je tu samo zbog detaljnosti samog
projekta
hotel_id predstavlja vanjski ključ na tablicu hotel, sa
kojom se vezom 1:M zaposlenik povezuje sa
hotelom, pošto postoji mogućnost da jedan
radnik radi u više različitih hotela, ako je
primjerice sobar ili čistač
vrsta_zaposlenika_id ovaj red predstavlja drugi vanjski ključ ove
tablice, koji se referencira na tablicu
vrsta_zaposlenika, a u kojoj se pojedinom
zaposleniku dodjeljuje njegova vlastita vrsta,
odnosno radno mjesto koje će obavljati
Druga grupa osoba koji su potrebni za interakciju sa ovim modelom jesu gosti.
Gost
gost_id primarni ključ ove tablice, pomoću kojeg se
svakome gostu dodjeljuje posebna šifra po
kojoj se korisnik na jednostavniji način dalje 
7
prati kroz samu bazu podataka u nekim
drugim tablicama
ime redak u kojem je zapisano ime gosta
prezime redak u kojem je zapisano prezime gosta
OIB redak koji prikazuje OIB pojedinog gosta,
najčešće se uzima iz sigurnosnih razloga,
ako bi došlo do nekih neugodnosti ili
problema sa određenim gostom da se na
jednostavniji način rješi, ali i za osiguranje
plaćanja
kontakt redak koji sadrži ili kontakt broj mobitela od
gosta ili njegov e-mail za potrebe
kontaktiranja vezanih za rezervacije ili ostalo
vrsta_placanja_id ovaj redak predstavlja vanjski ključ na tablicu
vrsta_placanja, pomoću koje se pojedinom
gostu definira njegov način plaćanja usluge
Sljedeće dvije tablice vezane su za različite usluge koje pruža hotel i jedna tablica vezana za
sobe koja specificira osnovne informacije o pojedinoj sobi.
Usluga
usluga_id predstavlja primarni ključ ove tablice i
dodjeljuje svakoj usluzi jedinstvenu šifru,
odnosno broj po kojom se usluga lakše
povezuje sa pojedinim korisnikom, odnosno
gostom u drugim tablicama
8
opis_usluge u ovome retku se specificira pojedina usluga,
njezin naziv i eventualni kratki opis iste
cijena_usluge ovaj redak sadrži cijenu pojedine uslge
zaposlenik_id ovaj redak predstavlja vanjski ključ na tablicu
zaposlenik, pomoću koje se za određenu
uslugu definira koji radnik ju obavlja, a pošto
je veza 1:M, znači da više radnika može
obavljati jednu uslugu
Sljedeća tablica jest tablica soba, koja povezuje pojedinu sobu, odnosno šifru sobe, sa vrstom
sobe koja to jest i na kojem se katu hotela nalazi.
Soba
soba_id predstavlja primarni ključ ove tablice, gdje se
svakoj sobi dodjeljuje njezina šifra, odnosno
broj, radi lakše evidencije u nekim vanjskim
tablicama gdje se sobe povezuju sa gostima
kat u ovome retku se samo informativno nalazi
broj kata na kojem se pojedina soba nalazi
vrsta_sobe_id ovaj redak predstavlja vanjski ključ na tablicu
vrsta_sobe, gdje se pomoću ovog vanjskog
ključa dodjeljuje pojedinoj sobi njezina vrsta,
a samim time i cijena
Na poslijetku su nam ostale dvije tablice koje zapravo čine opterećenu tablicu na M:N veze
unutar ERA modela, a to su tablica koristi, gdje se jednostavno povezuju gosti sa uslugom koju
koriste unutar hotela i tablica rezervira, koja je zapravo glavna tablica cijele ove baze podataka,
pošto se u njoj izvršava glavni zadatak samog hotela, a to su unosi rezervacija.
Koristi
9
gost_id predstavlja primarni ključ ove tablice, ali i
ujedno je također i vanjski ključ na tablicu
gost, čime se povezuje gost sa uslugom koju
koristi u sklopu hotela
usluga_id također je primarni ključ ove tablice, ali i
vanjski ključ na tablicu usluga, čime se
usluga povezuje sa pojedinim gostom
Rezervira
gost_id primarni ključ ove tablice, ali i ujedno vanjski
ključ na tablicu gost, gdje se pojedini gost
unaša kao rezervator pojedine sobe
soba_id također primarni ključ ove tablice, ali i vanjski
ključ na tablicu soba, gdje se gost povezuje
sa sobom koju je rezervirao
rezervira_od datumski format reda u kojem se unaša
početni datum rezervacije pojedinog gosta
rezervira_do predstavlja red sa završnim datumom
rezervacije sobe
zaposlenik_id predstavlja vanjski ključ na tablicu
zaposlenik, pomoću koje se osigurava da
rezervaciju može unijeti samo zaposlenik čija
vrsta je „Voditelj“
10
Aplikacijska domena
Aplikacijski dio je napravljen u IntelliJ IDEA Ultimate 2020.3 u programskom jeziku Java. Zbog
jednostavnosti zadatka, cijeli je kod napisan u istoj klasi, kroz više metoda. Najvažnija metoda
jest createUI, u kojoj se stvara prvi frame, odnosno okvir koji se pojavljuje prilikom otvaranja
aplikacije.
11
Na vrhu prozora vidimo padajući izbornik, u kojem se nalaze sve tablice baze podataka, i
odabirom pojedine možemo prikazati sadržaj tablice.
Nakon odabira tablice, klikom na gumb Prikaz tablice, otvara se novi prozor sa prikazom
podataka iz odabrane tablice.
12
Prilikom klika na Unos rezervacije, otvara se novi prozor u koji možemo unositi podatke za
novu rezervaciju sobe.
Nakon unosa mogu se javiti dva scenarija: ili je unos uspješan, ili se javlja greška koja upućuje
da je pogrešan zaposlenik pokušao unijeti rezervaciju, točnije zaposlenik koji nema kao
vrstu_zaposlenika šifru voditelja, a drugi slučaj je da se u pogrešnom formatu unese datum
pijave i odjave, u ovome slučaju polja od i do.
Ograničenje vezano za voditelja u ovome slučaju nije napravljeno na klasični način kroz SQL
pomoću triggera i funkcije, već je to ograničenje implementirano u samoj aplikaciji.
Ograničenje u Javi za ovaj slučaj izgleda ovako:
if(zaposlenik_id.getText().equals("1"){}
Ako se ne pojavi nikakva greška, u tablicu rezervira se upisuju podaci uneseni u formi iznad
na sljedeći način:
13
sql = "INSERT INTO rezervira (gost_id, soba_id, rezervira_od, rezervira_do,
zaposlenik_id) VALUES (" + gost_id.getText() + ","+ soba_id.getText() +
",'" + rezervira_od.getText() + "','" + rezervira_do.getText() + "'," +
zaposlenik_id.getText() + ")";
Gumbi sa nazivom Pregled zaposlenika, Pregled gostiju i Pregled soba zapravo predstavljaju
poglede, odnosno složene upite koji vraćaju podatke vezane za zaposlenike, goste i sobe.
Klikom na gumb Pregled zaposlenika izvršava se upit koji vraća imena i prezimena zaposlenika
i imena njihovih radnih mjesta.
SELECT CONCAT(z.ime, ' ', z.prezime) as 'zaposlenik', opis_vrste as 'r_m'
from zaposlenik z inner join vrsta_zaposlenika vz on
vz.vrsta_zaposlenika_id=z.vrsta_zaposlenika_id";
Pritiskom na Pregled gostiju, kao rezultat se vraća izvršeni upit koji ispisuje sve goste, zajedno
sa njihovim načinom plaćanja.
SELECT CONCAT(g.ime,' ',g.prezime) as Gost, naziv_placanja as 'n_p' FROM
gost g inner join vrsta_placanja vp on vp.vrsta_placanja_id =
g.vrsta_placanja_id;
Pregled soba kao upit vraća sve vrste soba koje postoje i koje su unešene u tablicu soba, kao
i kat na kojem se nalaze zajedno sa njihovom cijenom.
SELECT v.opis_sobe, kat, v.cijena_sobe from vrsta_sobe v inner join soba s
on v.vrsta_sobe_id = s.vrsta_sobe_id;
14
Zaključak
Smatram da je ovaj projekt, barem za mene, bio jako koristan, jer sam prvi puta zapravo nešto
izradio i da to zapravo priliči na korisnu aplikaciju, pošto je većina toga praktično naučenog na
fakultetu ili zastarjelo ili beskorisno u današnjem programerskom svijetu. Jedna od rijetkih
iznimki na fakultetu jesu baze podataka, koje su u meni probudile jako veliku želju za učenjem
novih stvari, jer je ovo nešto što je danas vrlo važno u poslovnom svijetu. Iako relativno
trivijalan i mali projekt, zasigurno je vrlo dobar početak za kretanje u programerske „vode“
upravljanja bazama podataka, što mi je i želja jednog dana po završetku fakulteta. Drago mi
je što sam prvi puta na ovome fakultetu napravio nešto samostalno, a da to ima funkciju, a ne
samo da izračuava razne površine, opsege ili ispisuje brojeve, na što se, nažalost u mojim
očima svelo programiranje, umjesto da se ovakve korisne stvari impliciraju. Vrlo mi je drago
što je obaveza studenata na ovom kolegiju izrada samostalnog projetka, jer sam ovdje, uz to
što sam praktično iskoristio znanja stečena na laboratorijskim vježbama, uz samostalno učenje
Jave i upoznavanja sa novim IDE-ima za programiranje uvidio kako je zapravo programiranje
i stvaranje nečeg vlastitog kreativno i zanimljivo. Također vjerujem da će mi ovaj projekt biti
dobar primjer ako ću ikad slati zahtjeve za posao ovakve struke.