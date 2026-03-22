## 1.UVOD
 ### 1.1.Svrha

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namjenjen upravljanju radnim nalozima u servisnoj firmi za popravak veš mašina. Specifikacija zahtjeva je izrađena na temelju korisničkih zahtjeva dostavljenih od strane vlasnika firme TurboServis. Ovaj dokument je namjenjen projekt menadžerima koji će upravljati dinamikom izrade rješenja, dizajnerima i programerima koji trebaju smisliti i implementirati softversko rješenje, te testerima koji če provjeriti da rješenje ispunjava postavljene zahtjeve. Osim koa podloga za razvoj programskog rješenja, ovaj dokument ima i svrhu ugovora između naručitelja i izvođača, pa je još i namjenjen naručitelju.

Struktura dokumenta se temelji na predlošku definiranom u dokumentu _IEE 830-1998_

### 1.2.Opseg

Firma TurboServis koja se bavi servisiranjem veš mašina trenutno ručno izdaje fizičke radne naloge svojim serviserima. U radnim nalozima voditelj navodi servisera koji če obaviti popravak, voditelja koji je izdao nalog i vozilo kojim se serviser koristio. Osim tih stavki navode se i zamjesnki dijelovi za veš mašinu. Pored svake stavke zamjenskog dijela nalazi se napomena koja označava radnju s tim dijelom. Napomena "OK" znači da je obavljen pregled na zahtjev klijenta ili preporuku firme i utvrđena je ispravnost, "ZAMJENA" znači da je klijent imao svoj rezervni dio koji je kupio, a serviser ga je zamijeio (ugradio), a "NOVO + ZAMJENA" znači serviser je sa sobom donio rezervni dio te ga zamijenio. Trenutno serviser prilikom dovršavanja servisa daje nalog klijentu na potpis i vraća ga u firmu, predaje nalog voditelji i voditelj tek onda pokrene proces fakturiranja.

Voditelji trenutno ručno ispunjavanju stavke radnog naloga, međutim zbog niza nedostataka i problema koji se javljaju, željeli bi preći na za to namjenjen softver. Neki od problema su: spor proces obrade, mogućnost grešaka, nedostatak automatizacije, čekanje na predaju radnog naloga kako bi se započelo fakturiranje, fizičko provjeravanje dostupnosti resursa i sl.

S obzirom na opisani problem i očekivanja korisnika, predlaže se izrada novog softverskog rješenja nazvanog URN, koji bi zamjenilo postojeći način izdavanja radnih naloga. URN če omogučiti lakšu i bržu izradu radnih naloga, kao i upravljanje i pračenje radnih naloga. Softver neče imati funkcijonalnost plačanja niti če zamjeniti bilo kakve vanjse računovodstvene sustave.

### 1.3.Definicije, akronimi i skračenice
