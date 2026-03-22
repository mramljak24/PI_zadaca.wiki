## 1.UVOD
 ### 1.1.Svrha

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namjenjen upravljanju radnim nalozima u servisnoj firmi za popravak veš mašina. Specifikacija zahtjeva je izrađena na temelju korisničkih zahtjeva dostavljenih od strane vlasnika firme TurboServis. Ovaj dokument je namjenjen projekt menadžerima koji će upravljati dinamikom izrade rješenja, dizajnerima i programerima koji trebaju smisliti i implementirati softversko rješenje, te testerima koji če provjeriti da rješenje ispunjava postavljene zahtjeve. Osim koa podloga za razvoj programskog rješenja, ovaj dokument ima i svrhu ugovora između naručitelja i izvođača, pa je još i namjenjen naručitelju.

Struktura dokumenta se temelji na predlošku definiranom u dokumentu _IEE 830-1998_

### 1.2.Opseg

Firma TurboServis koja se bavi servisiranjem veš mašina trenutno ručno izdaje fizičke radne naloge svojim serviserima. U radnim nalozima voditelj navodi servisera koji če obaviti popravak, voditelja koji je izdao nalog i vozilo kojim se serviser koristio. Osim tih stavki navode se i zamjesnki dijelovi za veš mašinu. Pored svake stavke zamjenskog dijela nalazi se napomena koja označava radnju s tim dijelom. Napomena "OK" znači da je obavljen pregled na zahtjev klijenta ili preporuku firme i utvrđena je ispravnost, "ZAMJENA" znači da je klijent imao svoj rezervni dio koji je kupio, a serviser ga je zamijeio (ugradio), a "NOVO + ZAMJENA" znači serviser je sa sobom donio rezervni dio te ga zamijenio. Trenutno serviser prilikom dovršavanja servisa daje nalog klijentu na potpis i vraća ga u firmu, predaje nalog voditelji i voditelj tek onda pokrene proces fakturiranja.

Voditelji trenutno ručno ispunjavanju stavke radnog naloga, međutim zbog niza nedostataka i problema koji se javljaju, željeli bi preći na za to namjenjen softver. Neki od problema su: spor proces obrade, mogućnost grešaka, nedostatak automatizacije, čekanje na predaju radnog naloga kako bi se započelo fakturiranje, fizičko provjeravanje dostupnosti resursa i sl.

S obzirom na opisani problem i očekivanja korisnika, predlaže se izrada novog softverskog rješenja nazvanog URN, koji bi zamjenilo postojeći način izdavanja radnih naloga. URN če omogučiti lakšu i bržu izradu radnih naloga, kao i upravljanje i pračenje radnih naloga. Softver neče imati funkcijonalnost plačanja niti če zamjeniti bilo kakve vanjse računovodstvene sustave.

### 1.3.Definicije, akronimi i skračenice
- **URN**- naziv sofvtera koji je skračenica od "Upravljač radnih naloga"
- **Radni nalog**- dokument koji odobrava, opisuje i prati izvršenje specifičnih radnih zadataka
- **Serviser**- zaposlenik koji obavlja popravak
- **Fakturiranje**- proces izdavanja računa

### 1.4.Reference

### 1.5.Struktura dokumenta

U **poglavlju 2** opisujemo osnovne funkcije koje če URN izvršavati, karakteristike korisnika koji će koristiti softver, te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.

U **poglavlju 3** definiramo funkcionalne zahtjeve na razini koja je dovoljna dizajnerima i programerima da započnu sa osmišljavanjem i implementacijom rješenja, te testerima da osmisle testne slučajeve.

U **poglavlju 4** definiramo nefunkcionalne zahtjeve koje dizajneri i programeri trebaju uzeti u obzir.

U **poglavlju 5** prikazujemo skice grafičkog sučelja.

## 2. OPĆENITI OPIS
### 2.1.Perspektiva proizvoda

URN je zamišljen kao samostalno softversko rješenje koje zamjenjuje fizičke radne naloge. Softversko rješenje bi trebalo sadržavati klijentsku aplikaciju koja će se izvoditi na računalu krajnjeg korisnika, a baza podataka bi bila centralizirana zbog potrebe dijeljena podataka između voditelja. Izravna interakcija sa drugim sustavima koji nisu sastavni dio URN-a nije predviđena.

### 2.2.Funkcije proizvoda

Budući korisnici softverskog rješenja URN očekuju od softvera sljedeče mogučnosti:
- prijava korisnika
- upravljanje korisnicima (serviseri, voditelji)
- unos podataka o dijelovima veš mašine i službenim vozilima
- izrada radnih naloga 
- dodjela naloga serviserima
- pračenje statusa naloga

### 2.3.Karakteristike korisnika

Korisnici koji če koristit URN su voditelji i serviseri. Voditelji če kosristiti softver kako bi izrađivali i dodjeljivali radne naloge serviserima. Također oni če unositi sve potrebne podatke za izradu ranih naloga i moči če upravljati serviserima, dijelovima i vozilima. Serviseri če prilikom otvaranja softvera vidjeti sve radne naloge koji su im svakome individualno namjenjeni. Voditelji posjeduju osnovnu razinu računalne pismenosti a voditelji višu.

### 2.4.Ograničenja

S obzirom da URN podrazumjeva rad s privatnim podatcima tvrtke potrebno je osigurati da samo prijavljeni voditelji imaju pristup podatcima. Također osoba ne može napraviti samostaln sebi korisnički račun s ulogom voditelja u sustavu, nego če postojati već jedan korisnički račun voditelja u sustavu od početka koji će onda moči dodavati druge voditelje. S obzirom na problemsku domenu i karakteristike rješenja nije uočeno postojanje još nekih drugih ograničenja. 

### 2.5.Pretpostavke i ovisnosti

U vremenskom periodu izrade softverskog rješenja URN se ne očekuju takve izmjene u odabranoj tehnologiji kakve bi izazvale promjene na razini softverskih zahtjeva.

### 2.6.Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. SPECIFIČNI FUNKCIONALNI ZAHTJEVI

identifikator | FZ-1
- 
Zahtjev | Sustav če omogučiti prijavu u sustav
Obrazloženje | 



