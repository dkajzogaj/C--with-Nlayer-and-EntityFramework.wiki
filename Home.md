[Instalacijska datoteka](https://drive.google.com/file/d/1PGaBKpQCevpkGN4BZf348Lb6O969CWDI/view?usp=sharing)
[Instalacijska datoteka s browserom](https://drive.google.com/drive/folders/1alGHTL1fox7DcwSZFvH0o7dT88MTMopx?usp=sharing)

# 1. O projektu
Autor: Noa Midžić

StoryWatch - Sustav za upravljanje sadržajem o medijima (filmovi, igre i knjige). Ideja je proizašla iz toga da većina mlađih generacija prati razni sadržaj iz popularne kulture i zabave, tj. knjige, filmove, igre, serije, anime itd. Osobe koje konzumiraju puno sadržaja mogu imati neke svoje vlastite popise toga što bi još htjeli odgledati/odigrati/pročitati, ali i onoga što su već konzumirali radi toga da se podsjete što im se sviđalo odnosno što im je najdraže, kako bi se tome mogli jednom vratiti u budućnosti ili opet pogledati/odigrati/itd. kad su u raspoloženju za to. Za to da korisnik može upravljati takvim sadržajem na praktičan način bi poslužila desktop aplikacija koja ima tri grupe (igre, knjige, filmove + eventualno custom grupe) unutar kojih korisnik može po kategorijama (TODO, odgledano/odigrano/pročitano, favoriti + custom definirane kategorije) unositi naslov filma, knjige ili igre preko kratke forme, pretraživati, ažurirati i brisati uneseni sadržaj. Aplikacija bi kod prikaza nekog naslova koristila informacije s IMDb-a i drugih portala s otvorenim API za detaljne informacije i imala bi sustav preporuke (Recommend) koji bi na temelju raznih faktora korisniku na zahtjev izbacivao preporuku sadržaja za danas, i imala bi opciju generiranja izvještaja o nečemu (npr. koji žanr korisnik najviše preferira na temelju unesenih naslova). Namijenjeno filmofilima, gamerima i svakom drugom tko misli da bi mu ovakva aplikacija dobro došla da prati sav svoj sadržaj koji su već konzumirali i koji planiraju konzumirati.
# 2. Projektni tim

Ime i prezime | E-mail adresa (FOI) | JMBAG | Github korisničko ime
------------  | ------------------- | ----- | ---------------------
Hrvoje Lukšić | hluksic20@student.foi.hr | 0016148613 | HLuksic
David Kajzogaj | dkajzogaj20@student.foi.hr | 0016146827 | davidkajzogaj
Noa Midžić | nmidzic20@student.foi.hr | 0108082571 | nmidzic20

Hrvoje Lukšić - domena za igre

David Kajzogaj - domena za knjige

Noa Midžić - domena za filmove

# 3. Plan projekta
## 3.1. Metodološki pristup
Autor: Hrvoje Lukšić

U širem smislu, za razvoj projekta koristit ćemo vodopadni pristup jer će važni funkcionalni zahtjevi ovisiti o prethodno implementiranim značajkama. Dakle bit će potrebno prije svega ispravno povezati softver s vanjskim servisima te omogućiti registraciju i prijavu. Tek onda se mogu implementirati daljnje funkcionalnosti. Unutar pojedinih cjelina primijenit ćemo iterativni pristup s redovitim testiranjem i iteracijama radi aktivnog poboljšanja softvera. Također smo za dizajn djelomično koristili top down pristup gdje smo identificirali tri kategorije po medijima za koje bi trebale postojati odvojene odgovornosti, a djelomično bottom up pristup gdje smo krenuli s identificiranjem klasa pa do veće slike.

Faze razvoja:

1. Definiranje koncepta, planiranje, analiza

2. Dizajn sustava

3. Implementacija sustava

4. Testiranje

5. Isporuka

6. Podrška i održavanje

## 3.2. Terminski plan projekta
Autor: Hrvoje Lukšić

Definiranje koncepta, planiranje, analiza - druga polovica studenog 2022.

Dizajn sustava - druga polovica studenog 2022., prilagodbe tijekom cjelokupnog razvojnog ciklusa

Implementacija sustava - siječanj 2023.

Testiranje - kraj siječnja 2023.

Isporuka - 30.1.2023.

Podrška i održavanje - veljača 2023. i nadalje

[[https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/master-docs/Documentation/plan.png]]
Slika 1. Dijagram vremenskog slijeda razvoja
## 3.3. Zaduženja članova tima
Hrvoje Lukšić - Login i registracija, CRUD funkcionalnost za igre, Sustav preporuke za igre, Generiranje izvještaja za igre

David Kajzogaj - CRUD funkcionalnost za knjige, E-book preview unutar aplikacije, Sustav preporuke za knjige, Generiranje izvještaja za knjige

Noa Midžić - CRUD funkcionalnost za filmove, Trailer za film unutar aplikacije, Sustav preporuke za filmove, Generiranje izvještaja za filmove
## 3.4. Izračun troškova

Autor: Noa Midžić

Računat ćemo troškove tako da množimo studentsku satnicu od 30 kn s količinom sati koju procjenjujemo da će nam trebati za realizaciju projekta. Ako pretpostavimo da će svakom članu za ostvarenje svih zahtjeva trebati 150 sati, vremenski trošak će biti 450 sati i 450 h * 30 kn = 13.500 kn, pa to možemo zaokružiti na novčani trošak od 14.000 kn radi nepredviđenih zapinjanja. Koristimo dostupne tehnologije za koje nisu potrebne licence pa nema predviđenih dodatnih troškova u tom smislu. Predviđamo da će projekt biti gotov do kraja semestra odnosno do kraja siječnja.
## 3.5. Ponuda naručitelju
Izradio: David Kajzogaj  

Za budžet 14.000 kn i 2 mjeseca nudimo aplikaciju koju će naručitelj moći koristiti da personalizira svoje praćenje raznog medijskog sadržaja.  

[Ponuda naručitelju](https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/ac6c0bf2a37643e2bb26a6b1daa134820ce6e0aa/Documentation/RPP22_12%20Ponuda-1.pdf)
# 4. Izvješća o provedbi
Nakon registracije i prijave, svi funkcionalni zahtjevi su implementirani paralelno po vremenskoj mogućnosti članova tima. Povijest je vidljiva u commitovima.
# 5. Specifikacija softverskih zahtjeva

Autor: David Kajzogaj
## 5.1. Uvod
### 5.1.1. Svrha
Dokument predstavlja specifikaciju zahtjeva koje StoryWatch softver mora ispuniti. Specifikacija je izrađena na temelju korisničkih zahtjeva. Korisnici specifikacije zahtjeva su naručitelj koji će koristiti, ali i ponuditi softver na tržište kako bi se ponajviše mlađa generacija mogla služiti, programeri koji će implementirati softversko rješenje te testeri koji će testirati ispunjuje li softver sve zahtjeve te izvršava li se sve savršeno.
### 5.1.2. Opseg
Domena kojom se rješenje bavi je upravljanje sadržajem o medijima kao što su filmovi, igre i knjige koje možemo smatrati grupama.  Unutar navedenih grupa softver će omogućiti razne operacije koje će biti pridodane kategorijama, a neke kategorije su TODO, odgledano, favoriti, a zatim i mogućnost unošenja naslova filma, knjiga ili igre te na temelju toga pretraživati ažurirati i brisati sadržaj. Za komunikacija softver će koristiti informacije sa raznih portala s otvorenim API kako bi dobila neke informacije kao što je naslov veza za određenu odabranu kategoriju. Također sustav će sadržavati sustav preporuke, odnosno poznati Recommend koji će na zahtjev korisniku izbacivati preporuku sadržaja. Jedna od također ne manje važnih opcija bila bi generiranje izvještaja.   StoryWatch će biti potpuno novo programsko rješenje. Neke prednosti su: organizacija samo vlastitih podataka i želja vezano uz određenu kategoriju, pristup samo podacima koje želimo.

Naziv: StoryWatch  
Verzija: v1.0

### 5.1.3. Definicije, akronimi, skraćenice
TODO – Nešto što treba napraviti, u kontekstu aplikacije koristi se za nešto što treba pogledati, odnosno podaci/stvari dodane u kategoriju koje će se kasnije pogledati.  
Recommend – sustav koji će izbacivati preporučene stavke.  
API – Aplikacijsko programsko sučelje koje definira određena pravila i specifikacija kojih se programeri služe kako bi se mogli služiti uslugama koje to sučelje pruža.  
Softver – skup podataka i instrukcija koje računalu govore kako treba raditi.  
Favoriti – Nešto što je omiljeno, u kontekstu softvera koristi se vezano uz kategoriju favoriti gdje će biti dodane omiljene stavke vezane za korisnika.  
Portal – web stranica koja pruža niz sadržaja i izvora.  
ERA – model podataka.  
CRUD – softver s mogućnosti dodavanja, uređivanja i brisanja podataka.  
E-book – elektronička knjiga je digitalni ekvivalent tiskanoj knjizi.  
Trailer – kratki film.  
Autentifikacija – proces određivanja identiteta.
### 5.1.4. Reference

1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

2. Smjernice za izradu dokumentacije (PDF dokument na stranicama kolegija)
### 5.1.5. Struktura dokumenta
Dokument je organiziran po poglavljima. Prvo poglavlje se sastoji od kratkog opisa projekta, a drugo poglavlje od podataka od kojeg se tim sastoji. Treće poglavlje se sastoji od plana cjelokupnog projekta kao što su pristupi projektu, koliko će vremena timu biti potrebno za izvršiti projekt, zaduženja timova, izračun troškova te sama ponuda naručitelju. Četvrto poglavlje se sastoji od izvješća ostvarenosti projekta koje će se u skladu s izradom projekta ažurirati. U petom poglavlju definirani su uvod, općeniti opis, funkcionalni zahtjevi te nefunkcionalni zahtjevi. Kod svrhe i opsega definirali su se osnovni podaci izrade softvera te što će softver sve obuhvaćati. U akronimima su spomenute skraćenice koje se koriste u dokumentu kako bi se više pojasnili termini koji su bitni za shvaćanje dokumentacije. Kod referenci navedene su reference koje su se koristile za izradu dokumenata. Općeniti opis sastoji se od perspektive proizvoda, funkcija proizvoda, karakteristike korisnika, ograničenja, te pretpostavke i ovisnosti. Kod funkcionalnih zahtjeva navedeni su funkcionalni zahtjevi koji su spomenuti na početku projekta zajedno sa slikama/skicama. Nefunkcionalni zahtjevi sastoje se od izgleda softvera, upotrebljivosti softvera, performansama, okruženjem te sigurnosti i privatnosti softvera. Poglavlje o skicama zaslona povezano je sa poglavljem funkcionalnih zahtjeva. Šesto poglavlje sastoji se od dizajna softverskog sustava odnosno svih funkcionalnih zahtjeva te njihovom detaljnom specifikacijom, dijagramima slijeda, aktivnosti, te klasa. Također šesto poglavlje se sastoji od kompletnog dijagrama klasa te kompletnim modelom podataka, takozvanim ERA modelom. Sedmo poglavlje sastoji se od podataka o testiranju, osmo poglavlje od uputa za podešavanje razvojne okoline. Deveto poglavlje se sastoji od opisa uvođenja programa u rad. Deseto poglavlje sastoji se od korisničke dokumentacije koja se bude smjestila u programski proizvod.
## 5.2. Općeniti opis
Autor: Hrvoje Lukšić
### 5.2.1. Perspektiva proizvoda

StoryWatch je samostalan softver, no predstavlja dio cjelokupnog rješenja koje uključuje vlastitu bazu podataka te tri vanjska REST servisa: TMDB za dohvaćanje filmova, IGDB za dohvaćanje videoigara i Google Books API za dohvaćanje knjiga. Ideja rješenja je da korisnik preko API-jeva spomenutih servisa ima pristup milijunima medija koje može jednostavno, među ostalim, dodavati u vlastiti repozitorij. StoryWatch ne koristi izravno hardver, već samo ugrađene funkcionalnosti osnovne računalne periferije i internetske komunikacije.
### 5.2.2. Funkcije proizvoda
StoryWatch treba prije svega omogućiti registraciju i prijavu korisničkih računa. Putem spomenutih vanjskih servisa mora prikazati korisniku određene filmove, videoigre i knjige s obzirom na dane opcije filtriranja. Za prikazane medije treba omogućiti CRUD operacije. Također za svaku vrstu medija treba postojati vlastiti sustav preporuka temeljen na žanrovima spremljenih stavaka, sustav izvješća s korisnim statistikama i gdje je moguće vrsta pregleda medija u obliku trailera, slika i slično.
### 5.2.3. Karakteristike korisnika
Predviđamo da će softver koristiti prilično širok raspon korisnika. Nije namijenjen određenim profesijama, no s obzirom da očekujemo obično mlađe korisnike, razina informatičke pismenosti trebala bi biti zadovoljiva. U svakom slučaju, StoryWatch će biti dovoljno jednostavan za korištenje gotovo bilo kome nakon kratkog upoznavanja s funkcionalnostima i imati korisne pomoćne informacije.
### 5.2.4. Ograničenja
StoryWatch neće raditi s povjerljivim podacima osim spremanja i dohvaćanja lozinki, korisničkih imena, e-mailova i po mogućnosti imena korisnika isključivo radi identifikacije, dakle osigurat će zakonito i sigurno rukovanje korisničkim podacima. Njihova obrada nije predviđena (analitika i slično). Softver će biti razvijen za stolna računala s operacijskim sustavom Windows 10 ili više, instaliranim .NET okruženjem i internetskom vezom te minimalnim hardverskim zahtjevima koje bi trebalo ispuniti bilo koje relativno moderno računalo.
### 5.2.5. Pretpostavke i ovisnosti
Hoće li se promijeniti sučelja korištenih API-jeva vanjskih servisa? Iako nije vjerojatno, u slučaju promjene načina korištenja vanjskih servisa morat će se izraditi ažuriranje softvera, no s obzirom na smislenu strukturu projekta to ne bi trebao biti veliki problem.
### 5.2.6. Ostalo
Koristit ćemo višeslojnu arhitekturu - prezentacijski sloj (WPF), poslovni sloj, sloj pristupa podacima te entitetni sloj koji će sadržavati entitetne klase.

[[https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/master-docs/Documentation/arhitektura.png]]

### 5.2.7. Dijagram slučajeva korištenja

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/useCase.jpg]]
Dijagram slučajeva korištenja

Prikazani su svi funkcionalni zahtjevi koji su realizirani u aplikaciji. Funkcionalni zahtjevi koji se odnose na upravljanje podacima - unos, izmjenu, brisanje, pregled i pretraživanje medija (CRUD) - su nužno uključeni i u korištenje drugih mogućnosti poput pristupa traileru i e-book previewu, generiranja izvještaja i dobivanja preporuka, pa od tih funkcionalnih zahtjeva postoji include veza prema tom zahtjevu. Dodatno, pošto korisnik ima mogućnost interakcije s vanjskim servisima (mogućnost pretraživanja, pregleda i unosa podataka ne samo ručno/lokalno već i preko vanjskih API-ja poput TMDb-a, IGDB-a i Google Booksa), ona proširuje osnovni slučaj korištenja upravljanja (unosa, pretraživanja, pregleda, izmjene, brisanja) podataka o medijima, kako korisnik za svaki medij npr. ima opciju ne unijeti podatke ručno, nego ih pronaći i povući s vanjskog servisa tako da se polja s podacima automatski popune. 

## 5.3. Funkcionalni zahtjevi

Autori: podijeljeno po odgovornostima iz 2. poglavlja

|  |  |
| --- | --- |
| **Identifikator** | FZ-1 |
| **Zahtjev** | Sustav će omogućiti registraciju i prijavu korisnika |
| **Obrazloženje** | Korisnici moraju moći stvoriti nove korisničke račune koristeći e-mail i korisničko ime koje već ne postoji, postojeći korisnici moraju se prijaviti da bi dobili pristup softveru i svojim podacima |
| **Način provjere** | Nakon registracije, sustav će usporediti unesene podatke s podacima iz baze |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-2 |
| **Zahtjev** | Sustav će omogućiti CRUD funkcionalnosti nad igrama |
| **Obrazloženje** | Sustav mora korisnicima omogućiti dodavanje, brisanje, ažuriranje i pregled igara s vanjskih servisa te dodanih u vlastite liste |
| **Način provjere** | Dodane igre bit će vidljive u bazi i korisnicima |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-3 |
| **Zahtjev** | Sustav će omogućiti pregled preporuka za igre |
| **Obrazloženje** | Korisnici mogu na temelju svoje aktivnosti vidjeti preporuke igara s odgovarajućim žanrovima |
| **Način provjere** | Predložene igre bit će vidljive korisnicima |
| **Prioritet [1-5]** | 3 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-4 |
| **Zahtjev** | Sustav će omogućiti izradu izvještaja za igre |
| **Obrazloženje** | Korisnik će moći izraditi i ispisati statistike vezane uz svoju aktivnost s videoigrama |
| **Način provjere** | Generirat će se PDF dokument |
| **Prioritet [1-5]** | 5 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-5 |
| **Zahtjev** | Sustav će omogućiti CRUD funkcionalnosti za filmove uz korištenje vanjskog web API-ja, za prikaz informacija o filmu odabirom pojedinog filma, dodavanje, pretraživanje i brisanje filmova. |
| **Obrazloženje** | Osnovna funkcionalnost koju korisnici očekuju kako bi mogli pratiti sve filmove koje su odgledali, planiraju gledati ili žele ponovno gledati, kao i pretraživati filmove te dobiti informacije o svakom filmu. |
| **Način provjere** | Prilikom ulaska u kategoriju filmova, bit će vidljive opcije za pretraživanje filmova, dodavanje i brisanje naslova u bilo koju kategoriju od TODO, odgledano, favorit... te se odabirom određenog naslova prikazuju informacije o filmu dohvaćene s vanjskog API-ja poput TMDB-a. |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Naručitelj |
<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-6 |
| **Zahtjev** | Sustav će prilikom odabira naslova filma omogućiti prikaz trailera unutar embedded video playera. |
| **Obrazloženje** | Korisnicima će mogućnost gledanja trailera unutar aplikacije donijeti veću interaktivnost i privlačnost jer će moći odmah dobiti ideju o filmu bez da moraju tražiti trailer online za neki film koji ih zanima. |
| **Način provjere** | Prilikom klika na neki naslov filma se u novoj formi uz informacije o filmu prikazuje i video player u kojem se može pustiti trailer tog filma. |
| **Prioritet [1-5]** | 3 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>


|  |  |
| --- | --- |
| **Identifikator** | FZ-7 |
| **Zahtjev** | Sustav će omogućiti opciju dobivanja preporuke za filmove koji bi mogli zanimati korisnike. |
| **Obrazloženje** | Korisnici često preferiraju određeni žanr, tematiku, redatelje, glumce i sl. Na temelju analize korisnikovih odabira filmova za sve kategorije (TODO, favorit, odgledano...) će algoritam preporuke za filmove na korisnikov zahtjev ponuditi filmove za gledanje te tako olakšati korisniku potragu za naslovima koji bi bili od interesa. |
| **Način provjere** | Klikom na opciju preporuke za filmove će se na temelju algoritma preporuke prikazati popis filmova koje korisnik nije gledao, a koji bi mogli zanimati korisnika. |
| **Prioritet [1-5]** | 3 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-8 |
| **Zahtjev** | Sustav će omogućiti generiranje izvještaja za filmove na korisnikov zahtjev. |
| **Obrazloženje** | Korisnike zanima neki uvid u praćenje svojih interesa u području filmova, primjerice koje filmove, žanr, tematiku, redatelje i sl. su najviše gledali kroz vrijeme. |
| **Način provjere** | Klikom na opciju za generiranje izvještaja za filmove će se korisniku prikazati izvještaj s vizualnim elementima poput grafikona i s metrikom aktivnosti vezanih uz film unutar aplikacije. Izvještaj bi trebao imati mogućnost ispisa u PDF-u. |
| **Prioritet [1-5]** | 5 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-9 |
| **Zahtjev** | Sustav će omogućiti CRUD funkcionalnosti za knjige uz korištenje vanjskog web API-ja kao poboljšanje prikaza osnovnih podataka o knjizi. |
| **Obrazloženje** | Osnovna funkcionalnost koju korisnici očekuju kako bi mogli pratiti sve knjige koje su pročitali, planiraju pročitati ili žele ponovno pročitati. Također korisnic će moći pretraživati knjige te dobiti informacije o svakoj knjizi. |
| **Način provjere** | Prilikom ulaska u kategoriju knjiga, bit će vidljive opcije za pretraživanje knjiga, dodavanje i brisanje naslova u bilo koju kategoriju od TODO, odgledano ili favorit te se odabirom određenog naslova prikazuju informacije o filmu dohvaćene s vanjskog API-ja. |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-10 |
| **Zahtjev** | Sustav će prilikom odabira naslova knjige omogućiti prikaz e-knjige unutar aplikacije. |
| **Obrazloženje** | Korisnicima će se omogućiti prikaz knjige unutar aplikacije koja će im omogućiti kratak uvod ili sažetak knjige bez da moraju istraživati daljnje resurse. |
| **Način provjere** | Klikom na neki naslov knjige, otvara se nova forma i uz informacije knjige prikazuju se i ostale informacije sa web stranice vezane za tu knjigu. |
| **Prioritet [1-5]** | 3 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-11 |
| **Zahtjev** | Sustav će omogućiti opciju preporuka za knjige koje bi mogle zanimati korisnike. |
| **Obrazloženje** | Na temelju korisnikove analize odabira knjiga za sve kategorije kao što su favoriti, algoritam će ponuditi korisniku knjige za čitanje koje bi mogle biti interesantne korisniku.  |
| **Način provjere** | Klikom na opciju preporuke za knjige, algoritam će korisniku prikazati popis knjiga koje bi mogle zanimati korisnika, a nije ih pročitao. |
| **Prioritet [1-5]** | 3 |
| **Izvor/Porijeklo** | Naručitelj |

<br/>

|  |  |
| --- | --- |
| **Identifikator** | FZ-12 |
| **Zahtjev** | Sustav će omogućiti generiranje izvještaja za knjige na korisnikov zahtjev. |
| **Obrazloženje** | Interes korisnika u uvid statistike svojih interesa kao što su vrijeme čitanja neke knjige ili koju knjigu su najviše puta posjetili/pročitali. |
| **Način provjere** | Klikom na opciju za generiranje izvještaja za knjige, korisniku će se prikazati izvještaj s vizualnim elementima kao što je grafikon. Također izvještaj će imati mogućnost ispisa u PDF-u. |
| **Prioritet [1-5]** | 5 |
| **Izvor/Porijeklo** | Naručitelj |

## 5.4. Nefunkcionalni zahtjevi

Autor: David Kajzogaj
### 5.4.1. Izgled softvera
NFZ1 – Softver će omogućiti jednostavnu navigacija (razumljivo korištenje navigacije bez korisničke dokumentacije) i tranziciju između zaslona.  
NFZ2 – Softver će omogućiti intuitivno grafičko sučelje za korisnika (UX/UI, razumljive ikone, sve opcije dostupne gdje se očekuju).  
NFZ3 – Softver će omogućiti interakciju sustava s korisnikom isključivo preko grafičkog sučelja.  
NFZ4 – Softver će koristiti konkretne palete boja u skladu s brendom poduzeća.
### 5.4.2. Upotrebljivost softvera
NFZ5 - Softver će omogućiti validaciju podataka koje korisnik unosi (ako se za unos očekuje godina, aplikacija se neće srušiti ako se unese nešto drugo).  
NFZ6 - Softver će omogućiti F1 dokument koji tekstualno ili vizualno daje pomoć vezano za kontekst u kojem se korisnik nalazi.
### 5.4.3. Performanse softvera
NFZ7 - Sustav će omogućiti dohvat podataka s weba i njihov prikaz u prihvatljivom vremenu.  
NFZ8 – Sustav će biti dostupan 24 sata na dan 365 dana u godini.   
NFZ9 – Sustav će brzo procesuirati podatke, na način da neće biti zastajkivanja ili neočekivanih grešaka. 
### 5.4.4. Izvođenje softvera i okruženje
NFZ10 – Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom.
### 5.4.5. Sigurnost i privatnost
NFZ11– Sustav će omogućiti pristup privatnim podacima korisnika samo osobama sa ovlaštenjem (Zaštićena baza podataka).   
NFZ12 – Sustav će upotrebljavati podatke u skladu s odredbama GDPR-a.

## 5.5. Skice zaslona  
[[https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/master-docs/Documentation/StoryWatchStartScreen.png]]  
Skica početnog zaslona <br>   
[[https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/master-docs/Documentation/StoryWatchMovieStartScreen.png]]  
CRUD funkcionalnosti na početnom zaslonu za filmove. <br>  
[[https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/c52be949eedde7486ab3782442d151ab712752e6/Documentation/APIwork.png]]  
Skica mogućnosti rada sa API podacima kao što su trailer videa ili e-book. <br>   
[[https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/c52be949eedde7486ab3782442d151ab712752e6/Documentation/Recommended.png]]  
Skica prikaza predloženih igrica, filmova ili knjiga. <br>  
[[ https://github.com/foivz/rpp22-hluksic20-dkajzogaj20-nmidzic20/blob/c52be949eedde7486ab3782442d151ab712752e6/Documentation/ReportPDF.png]]  
Skica prikaza generiranog PDF-a.
# 6. Dizajn softverskog sustava

Autor 6.1, 6.2, 6.3, 6.4 - Hrvoje Lukšić

Autor 6.5, 6.6, 6.7, 6.8 - Noa Midžić

Autor 6.9, 6.10, 6.11, 6.12 - David Kajzogaj

## 6.1. F01 - Login i registracija
### 6.1.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Prijava i registracija |
| **Kratki opis** | Sustav mora omogućiti registraciju i prijavu korisnika putem e-maila ili korisničkog imena |
| **Sudionici** | Korisnik |
| **Okidači** | Korisnik otvara softver |
| **Preduvjet** | Korisnik nije već prijavljen |
| **Stanje sustava nakon uspješnog izvršenja** | Korisnik je prijavljen i može pristupiti aplikaciji |
| **Iznimke** | Uneseni su krivi podaci za prijavu ili već postojeći podaci za registraciju |
| **Stanje sustava nakon pojave iznimke** |   Baca se poruka greške, povratak na stranicu prijave/registracije |
| **Standardni proces** | (1) Korisnik pokreće aplikaciju.<br>(2)  Korisnik klikne na gimb Registriraj se.<br> (3) Korisnik unosi e-mail, korisničko ime i lozinku po želji, potvrdu lozinke te opcionalno ime i prezime.<br>(4) Korisnik klikne na gumb Registracija.<br>(5) Stvoren je novi korisnički račun. |
| **Alternativni procesi** | (1) Isto kao glavni.<br>(2) Korisnik unosi korisničko ime/e-mail i lozinku.<br>(3) Korisnik klikne na gumb Prijava.<br>(4) Korisnik je prijavljen i otvara se početni ekran.<br>(1) Isto kao glavni.<br>(2) Korisnik unosi krivo korisničko ime/e-mail ili lozinku.<br>(3) Korisnik klikne na gumb Prijava.<br>(4) Baca se poruka o krivim podacima.<br>(5) Povratak na prijavu.<br>(1-3) Isto kao glavni.<br>(4) Korisnik unosi već postojeće korisničko ime ili e-mail.<br>(5) Baca se poruka o nevaljanim podacima.<br>(6) Povratak na registraciju. |

### 6.1.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Registracija_seq_diag.jpg]]

Slika . dijagram slijeda za registraciju
### 6.1.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Registracija_act_diag.jpg]]

Slika . dijagram aktivnosti za registraciju

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Prijava_act_diag.jpg]]

Slika . dijagram aktivnosti za prijavu
### 6.1.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Registracija_class_diag.jpg]]

Slika . dijagram klasa za registraciju

### 6.1.4. Dijagram slučajeva korištenja
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Prijava_use_case.jpg]]

Slika . dijagram slučajeva korištenja za prijavu
## 6.2. F02 - CRUD funkcionalnost za igre
### 6.2.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | CRUD funkcionalnost za igre |
| **Kratki opis** | Sustav će omogućiti CRUD funkcionalnosti za igre uz korištenje vanjskog web API-ja te prikaz informacija o pojedinoj igri. |
| **Sudionici** | Korisnik |
| **Okidači** | Klikom na gumb za prelazak s početnog zaslona u zaslon za igre. |
| **Preduvjet** | Korisnik je prijavljen u sustav i na početnom je zaslonu. |
| **Stanje sustava nakon uspješnog izvršenja** | Korisnik vidi opcije i polja za pretragu, unos, brisanje igara. |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik na početnom zaslonu klikne na gumb za kategoriju Igre. <br>(2) Korisniku se na početnoj stranici za igre prikazuju liste TODO, Odgledano, Favoriti, te CRUD opcije. <br>(3) Korisnik upisuje preko polja za pretraživanje naslov igre i tijekom tipkanja se osvježavaju rezultati. <br>(4) Korisnik klikne u rezultatima pretrage ili u nekoj listi na naslov igre.<br>(5) Otvara se forma s prikazom informacija o igri s TGDB-a. <br>(6) Korisnik klikom na gumb za dodavanje unutar te forme dodaje igru u StoryWatch bazu. <br>(7) Otvara se prozor u kojem odabire u koju listu tj. kategoriju dodaje igru (TODO, odigrano, favoriti, custom...) te klikne za dodavanje. <br>(8) Naziv igre vidljiv je u odabranoj listi.<br>(9) Korisnik s početnog zaslona za igre klikne na gumb za dodavanje. <br>(10) Korisnik klikom na gumb za brisanje unutar forme za detalje briše igru iz liste.<br>(11) Korisnik može povlačenjem premještati igre između listi. |
| **Alternativni procesi** | (1-4) Isto kao standardni.<br>(6) Korisnik klikne za odustajanje od dodavanja filma u listu. <br>(12) Zatvara se prozor za dodavanje i igra nije dodana u listu. |

### 6.2.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Dodavanje%20videoigre_seq_diag.jpg]]

Slika 4. Dijagram slijeda dodavanja videoigre

### 6.2.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Prikaz%20informacija%20o%20videoigri_act_diag.jpg]]

Slika 5. Dijagram aktivnosti pregleda informacija i dodavanja videoigre

### 6.2.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Igre_class_diag.jpg]]

Slika 6. Dijagram klasa uključenih u dodavanje videoigara

### 6.1.4. Dijagram slučajeva korištenja
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Igre_use_case.jpg]]

Slika . dijagram slučajeva korištenja za dodavanje igre

## 6.3. F03 - Sustav preporuka za igre
### 6.3.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Sustav preporuka za igre |
| **Kratki opis** | Sustav će omogućiti preporuke za igre koje bi mogle zanimati korisnike. |
| **Sudionici** | Korisnik |
| **Okidači** | Korisnik klikne na opciju za dobivanje preporuka igara temeljenih na igrama koje su dodane u liste. |
| **Preduvjet** | Korisnik je prijavljen u sustav i nalazi se na zaslonu za igre. |
| **Stanje sustava nakon uspješnog izvršenja** | Korisnik dobiva u novom prozoru listu preporučenih igara. Sadrži sve opcije kao i lista svih igara. |
| **Iznimke** | Korisnik će u slučaju manjka informacija (malo dodanih igara) dobiti odgovarajuću poruku. |
| **Stanje sustava nakon pojave iznimke** | Korisnik je dobio preporučene filmove i/ili poruku o manjku informacija. |
| **Standardni proces** | (1) Korisnik klikne na gumb za preporučene igre. <br>(2) Otvara se prozor s popisom preporučenih igara. <br>(3) Korisnik može odabranu igru dodati u neku listu.  |
| **Alternativni procesi** | (1) Isto <br>(2) Otvara se prozor s popisom preporučenih igara, zajedno s porukom upozorenja o manjku informacija. <br>(3) Isto |

### 6.3.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Sustav%20preporuke%20za%20igre_seq_diag.jpg]]
### 6.3.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Sustav%20preporuke%20za%20igre act_diag.jpg]]
### 6.3.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Sustav%20preporuke%20za%20igre_class_diag.jpg]]

### 6.1.4. Dijagram slučajeva korištenja
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Igre_preporuke_use_case.jpg]]

Slika . dijagram slučajeva korištenja za preporuke igri

## 6.4. F04 - Generiranje izvještaja za igre
### 6.4.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Generiranje izvještaja za igre |
| **Kratki opis** | Sustav će omogućiti generiranje izvještaja za dodane igre. |
| **Sudionici** | Korisnik |
| **Okidači** | Korisnik klikne na gumb za generiranje izvještaja. |
| **Preduvjet** | Korisnik je prijavljen u sustav i nalazi se na stranici za igre. |
| **Stanje sustava nakon uspješnog izvršenja** | Prikazan PDF izvještaj s opcijom ispisa. |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik klikne na gumb za generiranje izvještaja. <br>(2) Prikaže se izvještaj s raznim statistikama o dodanim igrama. <br>(3) Korisnik klikne na opciju za ispis. <br>(4) Izvještaj se ispiše preko pisača.  |
| **Alternativni procesi** | (1)-(3) Isti kao u standardnom. <br>(4) Baca se upozorenje da nije detektiran ne postoji pisač. |

### 6.4.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Izvje%C5%A1taj%20igre_seq_diag.jpg]]
### 6.4.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Izvje%C5%A1taj%20igre_act_diag.jpg]]
### 6.4.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Izvje%C5%A1taj%20igre_class_diag.jpg]]

### 6.1.4. Dijagram slučajeva korištenja
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Igre_report_use_case.jpg]]

Slika . dijagram slučajeva korištenja za izvještaj o igrama

## 6.5. F05 - CRUD funkcionalnost za filmove
### 6.5.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | CRUD funkcionalnost za filmove |
| **Kratki opis** | Sustav će omogućiti CRUD funkcionalnosti za filmove uz korištenje vanjskog web API-ja, za prikaz informacija o filmu odabirom pojedinog filma, dodavanje, pretraživanje i brisanje filmova. |
| **Sudionici** | Korisnik |
| **Okidači** | Klikom na gumb za prelazak s početnog zaslona u kategoriju filmova. |
| **Preduvjet** | Korisnik je prijavljen u sustav i na početnom je zaslonu. |
| **Stanje sustava nakon uspješnog izvršenja** | Korisnik vidi opcije i polja za pretragu, unos, brisanje filmova. |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik na početnom zaslonu klikne na gumb za kategoriju Filmovi. <br>(2) Korisniku se na početnoj stranici za filmove prikazuju liste TODO, Odgledano, Favoriti, te sve opcije za CRUD. <br>(3) Korisnik klikne na gumb za dodavanje custom liste. <br>(4) U novoj formi korisnik može upisati ime custom liste i odabrati vizualni detalj poput boje pozadine naslova liste. <br>(5) Korisnik klikne na gumb za dodavanje. <br>(6) Dodaje se nova custom lista na početnom zaslonu za filmove. <br>(7) Korisnik upisuje preko polja za pretraživanje naslov filma i kako tipka, izbacuju se rezultati na zaslon.<br>(8) Korisnik klikne u rezultatima pretrage ili u nekoj listi na naslov filma.<br>(9) Otvara se forma s prikazom informacija o filmu s TMDB-a i trailerom. <br>(10) Korisnik klikom na gumb za dodavanje unutar te forme dodaje taj film. <br>(11) Otvara se prozor u kojem odabire u koju listu tj. kategoriju dodaje film (TODO, odgledano, favoriti, custom...) te klikne za dodavanje. <br>(12) Naslov filma je vidljiv u odabranoj listi.<br>(13) Korisnik s početnog zaslona filmova klikne na gumb za dodavanje filma. <br>(14) Upisuje naslov filma i odabire kojoj listi dodaje. <br>(15) Isto kao kao (12).<br>(16) Isto kao (8-9). <br>(17) Korisnik klikom na gumb za brisanje unutar te forme briše taj film iz liste.<br>(18)Korisnik klikom i povlačenjem naslova filma može premještati naslove između listi, npr. povući naslov iz liste TODO u listu Odgledano. |
| **Alternativni procesi** | (1-4) Isto kao standardni.<br>(5) Korisnik klikne za odustajanje od dodavanja custom liste.<br>(6) Miče se prozor za dodavanje i nije dodana nova custom lista na zaslon. <br>(7-11) Korisnik klikne za odustajanje od dodavanja filma u listu. <br>(12) Miče se prozor za dodavanje i naslov filma nije dodan u listu. |

### 6.5.2. Dijagram slijeda

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/FZ5-SD1.jpg]]

Slika 7. Dijagram slijeda za dodavanje custom liste (izrada u alatu Visual Paradigm Community)

Korisnik se nalazi u zaslonu za kategoriju filmova na kojoj postoje obavezne liste kategorija poput TODO, Watched, Favorites. Ima opciju kreirati vlastite custom kategorije u koje želi spremati filmove, tako da klikne na Add custom list, otvori se forma u kojoj može unijeti kako želi da mu se zove custom kategorija i boja koju će imati pozadina naslova te liste na grafičkom sučelju, te klikne Add.

Pošto će UCAddCustomList biti ista za knjige, filmove i igre (tj. za sve se medije može koristiti ista forma za dodavanje custom liste za taj određeni medij), forma treba od statičke klase StateManager koja će pratiti gdje se korisnik trenutno nalazi (kategorija filmova, knjiga ili igara) saznati za koju kategoriju se dodaje custom lista, te će dobiti odgovor u obliku enumeracije MediaCategory.Movies, tako da zna da treba pospremiti podatke u objekt MovieListCategory, a ne BookListCategory ili GameListCategory. Predaje film klasi poslovnog sloja ListCategoryServices, koja koristi klasu sloja pristupa podacima ListCategoryRepository, koja će pomoću kontekstne klase DbContext spremiti film u bazu. Na kraju se forma zatvara i osvježava UI tako da će korisnik moći vidjeti da je dodana custom lista.

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Dodavanje%20filma.jpg]]
Slika 8. Dijagram slijeda za dodavanje filma na odabranu listu (TODO, Watched, custom listu...) (izrada u alatu Visual Paradigm Community)

Ako je korisnik u prikazu informacija o filmu (FrmMovieInfo) na kojeg je došao klikanjem naslova tog filma, ima opciju dodati taj film na neku listu. Klikom na Add se otvara forma koja pri loadanju prvo dohvaća u kojoj se kategoriji nalazi korisnik od StateManagera (Movies) pošto formu FrmAdd možemo koristiti za sve tj. i za dodavanje knjige i igre, ne samo filma. Kad forma zna da se dodaje film, može dohvatiti sve liste kategorija za filmove koje postoje (one obavezne TODO, Favorites itd. + bilo koje custom liste koje je korisnik dodao za kategoriju filmova). Kada dobije MovieListCategory listu, može njihovim nazivima (TODO, Favorites...) popuniti combo box. Korisnik odabire na koju listu želi dodati film. Forma stvara objekt Movie i šalje ga preko odgovarajućih metoda poslovnog i podatkovnog sloja te sprema u bazu. Korisnik će moći vidjeti da je naslov filma dodan na odgovarajuću listu.

### 6.5.3. Dijagram aktivnosti

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Prikaz%20informacija%20o%20filmu%20i%20dodavanje%20na%20listu.jpg]]
Slika 9. Dijagram aktivnosti za prikaz informacija o filmu i dodavanje filma (izrada u alatu Visual Paradigm Community)

### 6.5.4. Dijagram klasa

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/CRUD%20funkcionalnosti%20za%20filmove.jpg]]
Slika 10. Dijagram klasa za prikaz CRUD filmova (izrada u alatu Visual Paradigm Community)

Klase sasvim desno su klase prezentacijskog sloja tj. FrmAddItem i FrmAddCustomList, one se mogu koristiti za bilo koji medij (film/knjige/igre), pa radi toga trebaju informaciju od StateManagera u kojoj kategoriji medija se korisnik trenutno nalazi kako bi znale koji objekt instancirati i slati, tj. ovdje objekt Movie ili MovieListCategory. Forme će instancirati odgovarajuće Services klase pa su vezane na njih kompozicijom, dok je StateManager statička klasa koju koriste ali ne instanciraju, pa su na nju vezane agregacijom. 

Pokraj njih su klase poslovnog sloja: StateManager, ListCategoryServices i MovieServices. StateManager prati u kojoj kategoriji se korisnik nalazi, ListCategoryServices je servis za liste kategorija, a MovieServices servis za filmove. Obje Services klase instanciraju u sebi repozitorije pri svakom pristupu sloju podataka i vezane su kompozicijom na odgovarajuće repozitorije.

Sasvim lijevo su klase podatkovnog sloja: Repository<T>, ListCategoryRepository, MovieRepository i DbContext. Repository<T> je apstraktna klasa koju nasljeđuju svi repozitoriji. ListCategoryRepository ima pristup svim listama kategorija za sve medije, tj. MovieListCategory, BookListCategory i GameListCategory. MovieRepository ima pristup svim filmovima koje je korisnik dodao u bilo koju MovieListCategory tj. bilo koju listu - TODO, Favoriti... Obje klase koriste kontekstnu klasu DbContext preko koje pristupaju bazi.

Na dnu su entiteti odnosno klase entitetnog sloja: Movie, Genre, MovieListCategory. Njih mogu koristiti sve klase koje to trebaju, dok klase prezentacijskog sloja pristupaju klasama podatkovnog sloja samo preko poslovnih klasa. DbContext sadrži liste objekata ovih klasa koje odgovaraju tablicama i podacima u bazi. MovieListCategory je lista za medij filmova koja ima svoje ime npr. Favorit ili neko custom ime koje je korisnik dao ako je kreirao custom listu, boju pozadine naslova kojom će se isticati na grafičkom sučelju npr. crvena, i ima navigacijsko svojstvo za sve objekte Movie koji su popisani na toj određenoj listi. S druge strane, List<Movies> u kontekstnoj klasi je lista svih filmova koje je korisnik dodao, neovisno o tome na kojoj su listi.

### 6.5.5 Dijagram slučaja korištenja
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/usecaseCRUD.jpg]]  
Dijagram slučaja korištenja za dodavanje filma (Visual Paradigm Community). 

## 6.6. F06 - Trailer za film unutar aplikacije
### 6.6.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Trailer za film unutar aplikacije |
| **Kratki opis** | Sustav će prilikom odabira naslova filma omogućiti prikaz trailera unutar embedded video playera. |
| **Sudionici** | Korisnik |
| **Okidači** | Korisnik klikne na naslov filma iz liste ili naslov filma iz rezultata pretraživanja.  |
| **Preduvjet** | Korisnik je prijavljen u sustav i nalazi se na početnoj stranici za filmove. |
| **Stanje sustava nakon uspješnog izvršenja** | Otvara se prikaz informacija o filmu s TMBD-a zajedno s embedded video playerom u korisnik može pustiti i zaustaviti trailer. |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik klikne na naslov filma <br>(2) Otvara se prozor s informacijama o filmu i embedded video playerom <br>(3) Trailer se automatski odigrava pri otvaranju prikaza <br>(4) Korisnik može pauzirati i pustiti trailer po volji klikom na video player |
| **Alternativni procesi** | - |

### 6.6.2. Dijagram slijeda

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Trailer%20za%20film.jpg]]
Slika 11. Dijagram slijeda za mogućnost trailera kod prikaza informacija o filmu (izrada u alatu Visual Paradigm Community)

U ovom slučaju će se po mogućnosti (treba testirati) koristiti third-party biblioteka (https://github.com/LordMike/TMDbLib) koja se još uvijek održava. Ona dozvoljava kreiranje TMDbClient objekta za jednostavan pristup TMDb bazi filmova, vanjskom API-ju koji će se koristiti kod pretraživanja filmova te dohvata relevantnih informacija o njima kako bi se mogle prikazati korisniku kada klikne na naslov filma. Prema informacijama u njihovoj dokumentaciji, dohvat filma se može obaviti pozivom metode SearchMovieAsync s uključenim opcijama MovieMethods.Credits i Video kako bi se dohvatile informacije i o glumcima te traileru. Klasa poslovne logike MovieServices se brine za pristup vanjskom API-ju te za izvlačenje relevantnih informacija u objekt Movie koji će vratiti formi FrmMovieView da ona može prikazati sve informacije korisniku. Jedna od informacija bi trebao biti i URL trailera, koji će se iskoristiti za XAML element MediaElement kako bi se mogao automatski pustiti korisniku. Klikom na trailer korisnik ima mogućnost pauzirati ili pustiti video, ovisno o tome je li video trenutno pauziran ili nije.

### 6.6.3. Dijagram aktivnosti

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Trailer%20za%20film_dijag_akt.jpg]]
Slika 12. Dijagram aktivnosti za mogućnost trailera kod prikaza informacija o filmu (izrada u alatu Visual Paradigm Community)

### 6.6.4. Dijagram klasa

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Trailer%20dijag_klasa.jpg]]
Slika 13. Dijagram klasa za mogućnost trailera kod prikaza informacija o filmu (izrada u alatu Visual Paradigm Community)

Ovdje nisu prikazane sve metode i atributi klase TMDbClient pošto je ona iz third-party biblioteke, a u ovom slučaju je samo relevantna njezina metoda SearchMovieAsync koja vraća filmove s TMDb. Desno je klasa FrmMovieView, klasa prezentacijskog sloja, koja instancira klasu poslovnog sloja MovieServices, kako bi ona pristupila TMDb-u. Pošto klasa FrmMovieView neće u ovom slučaju instancirati Movie nego će ga dobiti od MovieServices, za klasu Movie vezana je agregacijom, a MovieServices kompozicijom. Movie je klasa entitetnog sloja koje mogu koristiti klase svih slojeva.

## 6.7. F07 - Sustav preporuke za filmove
### 6.7.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Sustav preporuke za filmove |
| **Kratki opis** | Sustav će omogućiti opciju dobivanja preporuke za filmove koji bi mogli zanimati korisnike. |
| **Sudionici** | Korisnik |
| **Okidači** | Korisnik klikne na opciju za dobivanje preporuka o filmovima za gledanje bazirano na svojim preferencijama. |
| **Preduvjet** | Korisnik je prijavljen u sustav i nalazi se na početnoj stranici za filmove. |
| **Stanje sustava nakon uspješnog izvršenja** | Korisnik dobiva u novom prozoru popis filmova koji mu se preporučuju na temelju analize preferencija i dodanih filmova po listama, te može kliknuti na neki naslov da dobije standardni prikaz informacija o filmu s trailerom. |
| **Iznimke** | Ako je korisnik unio vrlo malo ili nula filmova u liste, uz popis preporučenih filmova bit će prikazana i poruka da sustav ima premalo informacija o korisnikovima preferencijama te da dani popis možda neće odgovarati korisniku. |
| **Stanje sustava nakon pojave iznimke** | Uz popis preporučenih filmova, poruka upozorenja o nedostatku informacija o korisnikovim preferencijama te da se za točnije preporuke predlaže veći unos filmova u liste i aktivnije pretraživanje filmova. |
| **Standardni proces** | (1) Korisnik klikne na gumb za davanje preporuke o filmovima. <br>(2) Otvara se prozor s popisom preporučenih filmova. <br>(3) Po želji korisnik može kliknuti na neki naslov da dobije više informacija o tom filmu.  |
| **Alternativni procesi** | (1) Korisnik klikne na gumb za davanje preporuke o filmovima. <br>(2) Otvara se prozor s popisom preporučenih filmova, zajedno s porukom upozorenja ako algoritam ima premalo informacija o korisnikovim preferencijama za dobre preporuke. <br>(3) Po želji korisnik može kliknuti na neki naslov da dobije više informacija o tom filmu.  |

### 6.7.2. Dijagram slijeda

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Sustav%20preporuke%20za%20filmove.jpg]]
Slika 14. Dijagram slijeda za sustav preporuke filmova (izrada u alatu Visual Paradigm Community)

RecommendServices je klasa koja obavlja logiku sustava preporuke i koja će na temelju informacije od StateManagera znati da treba obaviti metodu RecommendMovies, te će dohvatiti sve filmove i liste kategorija te na temelju analize (metoda PerformAnalysis) dohvatiti filmove s onim ključnim riječima (redatelj, žanr, glumci, tematika itd.) koji bi mogli biti od interesa korisniku.

### 6.7.3. Dijagram aktivnosti

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Sustav%20preporuke%20za%20filmove_dijag_akt.jpg]]
Slika 15. Dijagram aktivnosti za sustav preporuke filmova (izrada u alatu Visual Paradigm Community)

Dijagram aktivnosti prikazuje logiku na kojoj će se temeljiti algoritam za preporučivanje (konačna implementacija algoritma će vjerojatno uzimati više faktora u obzir nego što je prikazano). Iterira se kroz dohvaćene filmove koje je korisnik spremio i razvrstao po listama, bilježe se značajke poput redatelja, žanra itd. kako bi se mogle pronaći koje se najčešće ponavljaju, te se na temelju liste dodijeljuje određeni broj bodova svakom filmu - npr. ako je u Favoritima, dobiva 3, ako je samo Odgledan dobiva 2 i ako ga se tek treba gledati (što znači da je korisnik zainteresiran za njega), dobiva 1 bod. Na kraju se od TMDb-a traže oni filmovi koji imaju najčešće značajke i najviše bodova te se ti uvrštavaju u listu preporuke.

### 6.7.4. Dijagram klasa

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Sustav%20preporuke%20za%20filmove_dija_klasa.jpg]]
Slika 16. Dijagram klasa za sustav preporuke filmova (izrada u alatu Visual Paradigm Community)

Servisne klase i repozitoriji su isti kao prethodnim dijagramima te su ovdje dodane prezentacijska klasa FrmRecommend koja se koristi za bilo koji medij, poslovna klasa RecommendServices zadužena za preporuke kod bilo kojeg medija (u ovom slučaju poziva samo RecommendMovies) i TMDb Client koji služi poslovnom sloju tj. klasi RecommendServices za pristup vanjskom API-ju TMDb-a. RecommendKlasa može imati 3 PerformAnalysis metode korištenjem nadjačavanja, pa se poziva odgovarajući PerformAnalysis ovisno o tome je li predani argument za knjige, igre ili film.

## 6.8. F08 - Generiranje izvještaja za filmove
### 6.8.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Generiranje izvještaja za filmove |
| **Kratki opis** | Sustav će omogućiti generiranje izvještaja za filmove na korisnikov zahtjev. |
| **Sudionici** | Korisnik |
| **Okidači** | Korisnik klikne na opciju za generiranje izvještaja. |
| **Preduvjet** | Korisnik je prijavljen u sustav i nalazi se na početnoj stranici za filmove. |
| **Stanje sustava nakon uspješnog izvršenja** | Prikaže se izvještaj koji ima opciju ispisa u PDF-u. |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik klikne na opciju za generiranje izvještaja. <br>(2) Prikaže se izvještaj o metrici korisnikove aktivnosti u kategoriji filmovi i s vizualnim elementima, koji ima opciju ispisa u PDF-u. <br>(3) Korisnik klikne na opciju za ispis. <br>(4) Izvještaj se ispiše preko pisača.  |
| **Alternativni procesi** | (1)-(3) Isti kao u standardnom. <br>(4) Izbacuje se upozorenje da nije detektiran nijedan pisač. |

### 6.8.2. Dijagram slijeda

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Izvje%C5%A1taj%20filmovi.jpg]]
Slika 17. Dijagram slijeda za izvještaj za filmove (izrada u alatu Visual Paradigm Community)

FrmReport traži od StateManagera da joj preda odgovarajući Report jer ne zna radi li s izvještajem za filmove, knjige ili igre, pa zato radi sa sučeljem IReport jer će u bilo kojem slučaju moći pozvati metodu GenerateReport nad vraćenim objektom. U ovom slučaju StateManager kreira i vraća MovieReporter jer zna da je korisnik trenutno u sekciji filmova. Izvršava se metoda GenerateReport specifična za MovieReporter te ona dohvaća sve liste kategorija i ima pristup filmovima unutar njih, na temelju tih informacija izrađuje statistiku (metoda CreateReport) te novokreirani objekt klase MovieReport, koja formatira izvještaj, vraća prezentacijskom sloju, koji metodom CreateReportPDF pretvara izvještaj u dokument koji se može prikazivati kao PDF pomoću WPF-ove klase PdfDocument, koja nudi i gumb za printanje te mogućnost printanja kod prikaza PDF-a.

### 6.8.3. Dijagram aktivnosti

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Izvje%C5%A1taj%20filmovi_diag_akt.jpg]]
Slika 18. Dijagram aktivnosti za izvještaj za filmove (izrada u alatu Visual Paradigm Community)

Točan algoritam i format za implementaciju izvještaja bit će finalizirani tokom projekta.

### 6.8.4. Dijagram klasa

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/Izvje%C5%A1taj%20filmovi_diag_class.jpg]]
Slika 19. Dijagram klasa za izvještaj za filmove (izrada u alatu Visual Paradigm Community)

Prikazana je apstraktna klasa Report od koje mogu nasljeđivati sve vrste izvještaja, ovdje relevantan samo MovieReport koji bira i formatira informacije izvještaja. Sučelje IReporter služi formi FrmReport da ona može pozvati metodu nad kojim god objektom koji joj se pošalje od strane StateManagera a koji implementira to sučelje, u ovom slučaju će to biti MovieReporter, klasa poslovne logike koja se brine za kreiranje MovieReporta i vraća ga formi. Forma pretvara MovieReport u objekt WPF klase PdfDocument prikaz pozivom vlastite metode CreateReportPDF, kao dio te klase je omogućena i funkcionalnost ispisa.

## 6.9. F09 - CRUD funkcionalnost za knjige
### 6.9.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | CRUD funkcionalnost za knjige |
| **Kratki opis** | Sustav će omogućiti CRUD funkcionalnosti za knjige uz korištenje vanjskog web API-ja kao poboljšanje prikaza osnovnih podataka o knjizi. |
| **Sudionici** | Korisnik |
| **Okidači** | Klik na gumb kategorija knjiga s početnog zaslona. |
| **Preduvjet** | Uspješna autentifikacija korisnika te pozicioniranost korisnika na početnom zaslonu. |
| **Stanje sustava nakon uspješnog izvršenja** | Korisnik vidi opcije i polje za pretragu, unos i brisanje knjiga. |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik na početnom zaslonu klikne na gumb za kategoriju Knjige. <br>(2) Korisniku se na početnoj stranici za knjige prikazuju liste TODO, Odgledano, Favoriti, te sve opcije za CRUD. <br>(3) Korisnik klikne na gumb za dodavanje custom liste. <br>(4) U novoj formi korisnik može upisati ime custom liste. <br>(5) Korisnik klikne na gumb za dodavanje. <br>(6) Dodaje se nova custom lista na početnom zaslonu za knjige. <br>(7) Korisnik upisuje preko polja za pretraživanje naslov knjiga i prilikom tipkanja zaslon se ažurira<br>(8) Korisnik klikne u rezultatima pretrage ili u nekoj listi na naslov knjige.<br>(9) Otvara se forma s prikazom informacija o knjizi. <br>(10) Korisnik klikom na gumb za dodavanje unutar te forme dodaje tu knjigu. <br>(11) Otvara se prozor u kojem odabire u koju listu tj. kategoriju dodaje knjigu (TODO, odgledano, favoriti, custom...) te klikne za dodavanje. <br>(12) Naslov knjige je vidljiv u odabranoj listi.<br>(13) Korisnik s početnog zaslona knjige klikne na gumb za dodavanje knjige. <br>(14) Upisuje naslov knjige i odabire kojoj listi dodaje. <br>(15) Isto kao kao (12).<br>(16) Isto kao (8-9). <br>(17) Korisnik klikom na gumb za brisanje unutar te forme briše tu knjigu iz liste.<br>(18)Korisnik klikom i povlačenjem naslova knjige može premještati naslove između listi, npr. povući naslov iz liste TODO u listu Odgledano. |
| **Alternativni procesi** |(1-4) Isto kao standardni.  <br>(5) Korisnik klikne za odustajanje od dodavanja custom liste.  <br>(6) Miče se prozor za dodavanje i nije dodana nova custom lista na zaslon.  <br> (7-11) Korisnik klikne za odustajanje od dodavanja knjige u listu.  <br> (12) Miče se prozor za dodavanje i naslov filma nije dodan u listu. |

### 6.9.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/dfb6b51b6794ab4f1e587c320accedd379d27865/Documentation/SDDodavanjeCustomListeDONE.jpg]]  
Dijagram slijeda za dodavanje custom liste (Visual Paradigm Community).  
  
    
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/0b006ec291444cc59511c086113a00cf2c98d536/Documentation/SDCRUDKnjigeDONE.jpg]]    
Dijagram slijeda za dodavanje knjiga (Visual Paradigm Community).  
### 6.9.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/0b006ec291444cc59511c086113a00cf2c98d536/Documentation/ADCRUDKnjigeDONE.jpg]]  
Dijagram aktivnosti za dodavanje knjiga (Visual Paradigm Community).
### 6.9.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/0b006ec291444cc59511c086113a00cf2c98d536/Documentation/CDCRUDKnjigeDONE.jpg]]  
Dijagram klasa za prikaz CRUD knjiga (Visual Paradigm Community).  
### 6.9.5 Dijagram slučaja korištenja
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/ab8b095d451f1a6957987180a7651ecc216dbb1f/Documentation/UCCRUDBook.jpg]]  
Dijagram slučaja korištenja za dodavanje knjige (Visual Paradigm Community).  
## 6.10. F10 - E-book preview unutar aplikacije
### 6.10.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | E-book preview unutar aplikacije |
| **Kratki opis** | Sustav će prilikom odabira naslova knjige omogućiti prikaz e-knjige unutar aplikacije. |
| **Sudionici** | Korisnik |
| **Okidači** | Klik korisnika na naslov knjige ili naslov knjige iz rezultata pretraživanja. |
| **Preduvjet** | Uspješna autentifikacija korisnika te pozicioniranost korisnika na početnoj stranici za knjige. |
| **Stanje sustava nakon uspješnog izvršenja** | Prikaz detaljnijih informacija o knjizi sa vanjskog servisa. |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik klikne na naslov knjige. <br> (2) Otvara se skočni prozor ili nova forma o informacijama s knjigom. |
| **Alternativni procesi** | - |

### 6.10.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/a31707546f58f6e77aac814ad7bab6e26d03df1a/Documentation/SDE-BookPreviewDONE.jpg]]  
Dijagram slijeda za prikaz E-knjige (Visual Paradigm Community).
### 6.10.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/a31707546f58f6e77aac814ad7bab6e26d03df1a/Documentation/ADE-BookPreviewDONE.jpg]]  
Dijagram aktivnosti za prikaz E-knjige (Visual Paradigm Community).
### 6.10.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/a31707546f58f6e77aac814ad7bab6e26d03df1a/Documentation/CDE-BookPreviewDONE.jpg]]  
Dijagram klasa za prikaz E-knjige (Visual Paradigm Community).  
### 6.10.5  Dijagram slučaja korištenja  
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/ab8b095d451f1a6957987180a7651ecc216dbb1f/Documentation/UCE-Book.jpg]]  
Dijagram slučaja korištenja za prikaz E-knjige (Visual Paradigm Community).  
## 6.11. F11 - Sustav preporuke za knjige
### 6.11.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Sustav preporuke za knjige |
| **Kratki opis** | Sustav će omogućiti opciju preporuka za knjige koje bi mogle zanimati korisnike. |
| **Sudionici** | Korisnik |
| **Okidači** | Klik korisnika na opciju za preporuke o knjigama. |
| **Preduvjet** | Uspješna autentifikacija korisnika te pozicioniranost korisnika na početnoj stranici za knjige. |
| **Stanje sustava nakon uspješnog izvršenja** | Prikaz preporučenih knjiga u novom prozoru ili novom odjeljku. |
| **Iznimke** | Ako korisnik ne unese knjigu u listu ili ne doda filmove u favorite, prikazat će mu se nasumične knjige koje nisu generirane na temelju korisnikovih preferencija. |
| **Stanje sustava nakon pojave iznimke** | Prikaz nasumičnih knjiga. |
| **Standardni proces** | (1) Korisnik klikne na gumb za davanje preporuke o knjigama. <br> (2) Prikaz preporučenih knjiga. |
| **Alternativni procesi** | - |

### 6.11.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/00a29d53fcf91fe29bcc0f4a161a0ed6d4df74ae/Documentation/SDBookRecommendDONE.jpg]]  
Dijagram slijeda za preporuke knjiga (Visual Paradigm Community).
### 6.11.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/00a29d53fcf91fe29bcc0f4a161a0ed6d4df74ae/Documentation/ADRecommendBookDONE.jpg]]  
Dijagram aktivnosti za preporuke knjiga (Visual Paradigm Community).
### 6.11.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/00a29d53fcf91fe29bcc0f4a161a0ed6d4df74ae/Documentation/CDBookRecommendDONE.jpg]]  
Dijagram klasa za preporuke knjiga (Visual Paradigm Community).  
### 6.11.5  
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/ab8b095d451f1a6957987180a7651ecc216dbb1f/Documentation/UCRecommendBook.jpg]]  
Dijagram slučaja korištenja za preporuke knjiga (Visual Paradigm Community).
## 6.12. F12 - Generiranje izvještaja za knjige
### 6.12.1. Detaljna specifikacija

| Naziv | Opis |
| --- | --- |
| **Naziv** | Generiranje izvještaja za knjige |
| **Kratki opis** | Sustav će omogućiti generiranje izvještaja za knjige na korisnikov zahtjev. |
| **Sudionici** | Korisnik |
| **Okidači** | Klik korisnika na opciju za generiranje izvještaja. |
| **Preduvjet** | Uspješna autentifikacija korisnika te pozicioniranost korisnika na početnoj stranici za knjige. |
| **Stanje sustava nakon uspješnog izvršenja** | Prikaz izvještaja sa standardnim opcijama, a jedna od njih je i ispis PDF-a |
| **Iznimke** | - |
| **Stanje sustava nakon pojave iznimke** | - |
| **Standardni proces** | (1) Korisnik klikne na opciju za generiranje izvještaja. <br> (2) Prikaže se izvještaj o metrici korisnikove aktivnosti u kategoriji knjige s vizualnim elementima, koji ima opciju ispisa u PDF-u. <br> (3) Korisnik klikne na opciju za ispis. <br> (4) Izvještaj se ispiše preko pisača. |
| **Alternativni procesi** | - |

### 6.12.2. Dijagram slijeda
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/ce1b6f892bf915104843b25ad8b71784fdb3d5ff/Documentation/SDReportBookDONE.jpg]]  
Dijagram slijeda za izvještaj knjiga (Visual Paradigm Community).
### 6.12.3. Dijagram aktivnosti
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/ce1b6f892bf915104843b25ad8b71784fdb3d5ff/Documentation/ADReportBookDONE.jpg]]  
Dijagram aktivnosti za izvještaj knjiga (Visual Paradigm Community).
### 6.12.4. Dijagram klasa
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/ce1b6f892bf915104843b25ad8b71784fdb3d5ff/Documentation/CDReportBookDONE.jpg]] 
Dijagram klasa za izvještaj knjiga (Visual Paradigm Community).  
### 6.12.5 Dijagram slučaja korištenja  
[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/ab8b095d451f1a6957987180a7651ecc216dbb1f/Documentation/UCReportBook.jpg]]  
Dijagram slučaja korištenja za izvještaj knjiga (Visual Paradigm Community).  
## 6.13. Kompletan model podataka (ERA)

Autor: Noa Midžić

[[https://github.com/dkajzogaj/C--with-Nlayer-and-EntityFramework/blob/master-docs/Documentation/ERA.jpg]]
Slika 19. ERA model (izrada u alatu Visual Paradigm Community)

Za svakog korisnika koji se registrira imamo referencu na slabe entitete u kojima je zapisano koje mu liste kategorija pripadaju, pa će te liste i vidjeti kada dođe na početni zaslon nekog medija. Veza između korisnika, liste i medija je preko slabih entiteta MovieistItems, BookListItems i GameListItems, koje sadrže trokomponentni primarni ključ s vanjskim ključevima na tablice Users, Movie/Book/GameListCategories i Movies/Books/Games i tako predstavljaju neku jedinstvenu stavku medija na svakoj listi za svakog korisnika, pa će se tako za svakog korisnika čuvati njegov specifičan odabir kod listi. Kod registracije mu se automatski dodjeljuju liste TODO, Favorites i Played/Watched/Read te će njihovi ID-jevi biti upareni s ID-jem tog korisnika u slabim entitetima za sve kategorije (Users_MovieListCategories, Users_BookListCategories, Users_GameListCategories). Kada korisnik kreira custom listu za neki medij, ta će se custom lista dodati u odgovarajuću tablicu te će također ID nove custom liste biti uparen s ID-jem korisnika i dodan u odgovarajući slabi entitet.

Svaki medij ima vanjski ključ na tablicu Genres, u koju ćemo staviti sve žanrove koji postoje za sve medije, uključujući malo specifičnije žanrove na koje će se vjerojatno vezati samo jedan od medija (npr. First Person Shooter za igre). Za našu domenu nije nam bilo bitno razlikovati jesu li neki žanrovi specifični npr. za igre, jer se žanrovi koriste samo u tom kontekstu da se za svaki medij prikaže kojem žanru pripada ili da korisnik unese žanr kod informacije za medij, pa iz tog razloga imamo samo jednu tablicu za žanrove kako bi smanjili broj nepotrebnih tablica.


# 7. Podaci o testiranju

Autor: Hrvoje Lukšić
Svaki član tima osobno je ručno testirao vlastite funkcionalne zahtjeve. Nakon implementacije svih zahtjeva, aplikaciju smo još jednom temeljito testirali po svakoj stavki funkcionalnih zahtjeva.
# 8. Podešavanje razvojne okoline
  
Autor: Hrvoje Lukšić    

Ručno dohvaćanje knjiga s Google Books API-ja (bez biblioteke)
Goodreads ne pruža više API, ISBNDB API se plaća, a za Google Books API postoji biblioteka, ali u dokumentaciji nigdje ne postoji ništa vezano za to. (Autor: David Kajzogaj)

Dohvaćanje filmova pomoću TMDB API-ja i biblioteke TMDBLib - https://github.com/LordMike/TMDbLib

Dohvaćanje videoigri pomoću IGDB API-ja i biblioteke igdb-dotnet - https://github.com/kamranayub/igdb-dotnet

Spomenute biblioteke instalirane su pomoću NuGet-a. Dodatno, korištena je ekstenzija Microsoft RDLC Report Designer za generaciju izvještaja.

# 9. Uvođenje programa u rad  
Autor: David Kajzogaj  


Ove upute se odnose na instalaciju i deinstalaciju softvera sa Windowsa 10.  


Upute za instalaciju:  

Skinite datoteku StoryWatchV1.msi sa sljedećeg linka te ju pokrenite [Instalacijska datoteka](https://drive.google.com/file/d/1PGaBKpQCevpkGN4BZf348Lb6O969CWDI/view?usp=sharing). Ako vam windows izbaci skočni prozor sa porukom "Windows je zaštitio vaše računalo" kliknite na podcrtani tekst "Dodatne informacije" te odmah zatim na gumb svejedno pokreni. Kada Vam se pokrene instalacijska datoteka kliknite Next te zatim na sljedećem odabiru odaberite mjesto instaliranja softvera. Možete kliknuti gumb next sve dok se instalacija ne počne izvršavati. Ukoliko Vam iskoče kakva odobrenja ili neki prozori, odobrite sve. Nakon instalacije možete zatvoriti instalacijski prozor i pokrenuti Vašu aplikaciju.  
  
Upute za deinstalaciju:  
  

Otvorite postavke na računalu. Odaberite aplikacije i zatim opet Aplikacije i značajke. U polju za pretraživanje upišite StoryWatchV1, kliknite i deinstalirajte ga. Deinstalacija će se izvršiti, a softver izbrisati.  

Ostala prilagođavanja nisu potrebna.

# 10. Korisnička dokumentacija
  
Autor: David Kajzogaj  

Prilikom pritiska tipke F1 u aplikaciji otvara se PDF dokument koji se odnosi na kontekst u kojem je kliknut.



