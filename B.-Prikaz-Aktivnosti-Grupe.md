---Zapisnik 10.10.2025.---

- Jakov pokazuje ideje frontend dizajna i funkcionalnosti koje je pronašao na Youtubeu, itd.
- šifre u bazi podataka treba hashirati nekim pouzdanim algoritmom
- Noa će napraviti glavnu dokumentaciju za funkcionalnosti
- koristit cemo Trello za lakšu organizaciju, odite na i registrirajte se na Trellu imamo boardove za frontend, backend, baze podataka i organizaciju, kako koristiti (napisat ću neki tutorial u chat)
- trebamo Github posložiti za vođenje bilježaka o razvoju aplikacije
- svaki kod mora biti popraćen komentarima u kodu, draftom tijeka misli i problemima s kojima ste se susreli, nakon iz tog drafta napišete dokumentaciju svojeg rada koji će biti jasan nekome tko nije bio uz vas dok ste radili "posao" da može replicirati vaše korake i dobiti isti rezultat
- meet za funkcionalnosti projekta (SVI MORAJU BITI PRISUTNI)

ZA SUTRA @everyone 
- Noa će započeti dijagram baze podataka koji ćemo sutra pregledati da vidimo što još dodati i mijenjati
- Nino i Mateo će pogledati OAuth2, Google Maps linking i slične funkcije da skupe informacije koje će koristiti kao smjernice kod implementacije
- Karlo i Jakov će započeti dizajnirati stranice koje ćemo također sutra pregledati i prokomentirati
- svi ćemo napisati ideje i todo kartice u TRELLO board što nam padne na pamet da treba napraviti za ubuduće (primjer: frontend zna da mora napraviti Početnu stranicu s get started buttonom i to će napisati u ideje pa prebaciti u todo kad dovrše karticu)
- Josip će posložiti Github repo (s Wikiem, branchevima, README.md, itd.), TRELLO porediti da svi imaju potrebne liste, napisati howto za korištenje TRELLO-a i bilježenje napretka u razvoju koji ćemo pratiti

------------------------------------------------------------------------------------------------------------------------------------------------------

---Zapisnik 11.10.2025.---

- prošli smo HOWTO kanal
- vizualno objašnjavali kako Github Desktop koristiti
- updateali Matea i Nina koji prošli sastanak nisu bili
- gledali napredak u frontendu koji je Jakov napravio
- Jakov mora zapisati svoju implementaciju u Trello karticu i draft
- gledali smo dijagram baze podataka koju je Noa napravio
- treba predati dokument s funkcionalnostima do kraja sljedećeg tjedna (imamo sastanak u srijedu za prokomentirat napisane funkcionalnosti)


DO SRIJEDE 15.10. @everyone 
- svaka ekipa će napisati u Trello Megakarticu funkcionalnosti i u opis kartice raspisati funkcionalnosti koje istraže online s prioritetima, imajte na umu da moramo to formatirati za predaju do kraja tjedna pa kvalitetno to istražite i zapišite
- Jakov će zapisati i urediti svoje kartice na Trellu o onome što je implementirao kroz Youtube tutorial, također će linkati Youtube tutorial u komentare kartice
- Jakov će raspisati draft što je radio konkretno kroz Youtube kanal kako bi mogao s Karlom napisati profesionalan final dokument sa snippetima i objašnjenjima koda
- Jakov i Karlo će napisati final dokument koji je već na Githubu s markdown uređenjem teksta kako bi netko mogao replicirati što je Jakov implementirao, koristit će howto kako bi formatirali taj dokument u obliku problem/rješenje
- Josip i tko bude voljan će ići na labos konzultacije u srijedu 15.10. kako bi saznao informacije o formatiranju dokumenta za predaju

------------------------------------------------------------------------------------------------------------------------------------------------------

---Zapisnik Krhen 15.10.2025.---
@everyone 

**Pitanje: Chat na stranici?**

Bilo bi lijepo imati chat. Komentari pri rezervaciji barem. Zahtjevi. Međusobno nema potrebe chatat. Eventualno chat bot, ali ne treba.


**Pitanje: Funkcijske jesu dobro zapisane?**

Sruk wiki kao primjer.


**Pitanje: Prezentacije samo dokument ili uživo prezentirati?**

Rok srijeda 22.10. sljedeći termin kreće od 8 ako namjesti Krhen, prezentacija plus uživo pričati. Ono iz zahtjeva treba prezentirati na lijepi način da je interesantno, ne sve raspisati. Preza i govor.


**Pitanje: Github username Krhen, demos?**

mkrhen, demos ivogabud


**Pitanje: Statistika?**

Prosjek rezervacija, broj dana, broj ljudi, od kud ljudi dolaze, traže li posebne usluge, ako 80% i više ljudi traže parking da staviš parking kao standardnu opciju, koliko sam imao praznog hoda usred sezone, kad sam imao najviše slobodnih soba. Staviti se u ulogu ugostitelja i razmišljati.


**Pitanje: Razlike u administratoru, vlasniku hotela i korisniku?**
Ovisi kako zamislimo da ćemo to napraviti. Vlasnik može biti i admin. To dajemo hotelu JEDNOM.


**BITNO
RADIMO APIKACIJU NE BOOKING COM NEGO ZA JEDAN HOTEL DI IMA VLASNIKA, ADMINA ITD. PRIMJER RJEŠENJA: https://www.bluesunhotels.com/booking/hotel-elaphusa?adults=2&loyalty=true**
Korisnik ne bira broj sobe, samo pogled tipa prema moru itd.

------------------------------------------------------------------------------------------------------------------------------------------------------

---Zapisnik 24.10.2025.---

Prisutni: Noa, Mateo, Josip, Nino

- komentiramo kako treba detaljno pisati komentare na Trellu s checkistama i opisima kako bi se mogla pratiti aktivnost za završnu tablicu koju će možda trebati pisati (u srijedu 29.10. ćemo saznati od Krhena)
- treba pisati u komentarima na karticama datume kad je tko što završio kako se ne bi desilo da Trello iztrippa i obriše aktivnosti + aktivnosti se jako nakrcaju jer svaki pomak kartice iz liste u listu, tipa Doing u Done se broji kao aktivnost
- gledamo bazu podataka koju je Noa napravio i komentiramo
- stavljamo Noin napredak na Github
- Noa i Mateo syncaju što su napravili kako bi Noa mogao na Github objaviti svoje

Za napraviti sljedeće
- @Baza podataka do **nedjelje 26.10. (uključujući)** istražiti kako staviti na Github bazu podataka i napisati kako je mi drugi možemo koristiti
- @Backend  kad baza bude stavljena na Github treba nastaviti s pretvorbom frontenda u backend što znači da se većina toga povlači sa servera kao na labosu iz WEBa
- @Baza podataka i @Backend trebaju komunicirati kako bi sve bilo syncano jedno s drugim i **oba tima rade na branchu bazepod!!!!!**
- @Baza podataka i @Backend trebaju do **srijede 29.10.** imati gotov login s Google Sign Inom, znači treba sve bitne informacije povući s OAuth2 i spremiti u bazu i te informacije se moraju moći funkcijom izvlačiti iz baze **(FUNKCIJE MOGU BITI NAPRAVLJENE IAKO NEMA FRONTEND DIJELA KOJIM IH SE POKREĆE)**
- @Baza podataka i @Backend trebaju do **nedjelje 2.11.** postaviti sve funkcije za pretraživanje smještajnih jedinica (filtere i samo pretraživanje mora funkcionirati)

**JAKO BITNO**
@everyone
- **KOMUNICIRAJTE S DRUGIMA KAD RADITE, POGOTOVO S VAŠIM TIMOM.**

- **DOKUMENTIRAJTE SVE KONTINUIRANO I ISPRAVNO POGOTOVO U TRELLO I WIKI "TIJEK IMPLEMENTIRANJA X", SVA AKTIVNOST U TRELLU ĆE BITI TEMELJ DONOŠENJA BODOVA POJEDINCU NA KRAJU PROJEKTA.**

- **BILO KAKAV PROBLEM PITAJTE KOLEGU IZ TIMA, AKO OBOJE NE ZNATE ILI SAMI RADITE PITAJTE @Vođa/fullstack. POTRUDITE SE PRONAĆI ODGOVOR SAMI UZ CHATGPT, GOOGLE, ITD. PRIJE NEGO DRUGU OSOBU PITATE, ALI ČIM VIDITE DA PREVIŠE VREMENA TROŠITE NA TRAŽENJE BEZ NAPRETKA PITAJTE!**


---

---Zapisnik Krhen 30.10.2025.---
@everyone 

**Pitanje: Slike u bazi podataka u byteovima ili samo putanja?**
Odgovor: Putanja/URL uvijek u bazi podataka. Napraviti filesystem u kojem ćemo pohranjivati sve slike, zvukove, itd.

**Pitanje: Aktivnost Wiki page treba li aktivno zapisivati ili je okej na kraju prekopirati s Trella?**
Odgovor:  Ne vidi se kad se commita Wiki, okej je Trello i zapisujte kada tko što doda na Wiki jer se ne može pratiti. Napisati snapshot aktivnosti do međuispita na Wiki. Pišite i circa broj sati koliko ste što radili.

**Pitanje: Dijagrami za zahtjeve i arhitekturu sustava, možemo li ih na kraju zaljepiti kad budemo sigurni kako će izgledati sve ili treba aktivno ih nadograđivati?**
Odgovor: Trebalo bi raditi postepeno pa nadodavati nove elemente u dijagrame kako ih razrađujemo.

**Pitanje: Dokumentacija i prototip predaja prije međuispita?**
Odgovor: Sve u Wiki samo mora biti gotovo do roka, ne moramo ekstra raditi pdf ili što već ako se ne promjeni do tada zahtjev. Moramo imati funkcionalnost kao upisivanje smještajne jedinice, da aplikacija otvori prozor tipa i upisuješ informacije o jedinici u prozor i da se to sprema u bazu podataka i mora to iz baze aplikacija povući i prikazati tipa kao search smještajnih jedinica. Napraviti superusera/admina koji to može napraviti, napraviti fake google mail koji će biti default admin pa se može nadodavati druge.

**Pitanje: Bodovanje commitovi?**
Odgovor: Vođa dodjeljuje bodove nakon prve predaje prototipa (prije međuispita) pa će neradnici biti kažnjeni prikladnim brojem bodova.

---


---Zapisnik 9.11.2025.---

- diskutiranje svega što smo dokumentirali
- Noa će zapisat što konkretno radi kod ne samo objasniti kod liniju po liniju (relacije stvaraju tablice u bazu podataka kad se backend spoji na bazu)
- treba zapisati u Trello sve dokumentirano i zapisati sate i datume kad je napravljeno
- gledali smo dokumentaciju backenda i dokumentaciju kako postaviti na poslužitelja
- Mateo će zapisati kako lokalno pokrenuti backend da funkcionira s environment varijablama
- Josip će zapisati dokumentaciju postavljanja Supabase poslužitelja
- gledali smo dokumentaciju frontenda
- treba nadodati sve linkove od Youtube tutoriala u Tijek Implementiranja i u Popis Literature
- treba napisati da se koristio ChatGPT
- provjeriti sve dijagrame koje trebamo imati i koje već imamo
- raspodijelili smo dijagrame po osobama, dijagrame treba danas napraviti
- provjerili smo wiki naslove ako imamo sve

@everyone 
- trebate danas napraviti dijagrame koji su vam dodjeljeni na Trello stranici
- provjerite sve dokumentacije
- zapišite vrijeme uloženo i datume kad je napravljeno

---Zapisnik 17.12.2025.---

- diskutiranje napravljenog projekta do sada
- ako je rupa u danu npr petak i subota
- Potrebno popraviti greške oko datuma rezervacije da nema preklapanja
- Potrebno dodati funkcionalnlst izmjene imena za hotel i prikaz imena glavnog hotela
- Sobe su tipa i imaju od a101 do a110, nama su sada apartmani i sobe poput a101 a102 svaka za sebe što može biti nepregledno, to je optimiranje koje piše u zadatku, da biraš tip A zgrada i da te on automatski smjesti u onaj najpovoljniji čisti ili slično.
- Tipske sobe npr A zgrada i onda prikaze broj primjerice 12 soba i onda te raspoređuje po nekakovom redu.
- Dodati xml u izvoz statistike i rezervacija
- Implementirati pdf confirmationa na mail
- Potrbeno spremati slike u bazu

---Zapisnik 14.1.2026.---

-Diskutiranje napravljenog projekta
potrebno za napraviti:

* Dokumentaciju dovršiti
* aplikaciju pohraniti na github
* Power point napraviti po templateu 
* Potrebno napraviti 6 testiranja komponenti, 4 za cijeli sustav. 
* Potrebno dokumentirati testiranja. 
* Pdf staviti na točan path

# Tablica aktivnosti

**Napomena:**  
Doprinosi u aktivnostima navedeni su u satima po članovima grupe po aktivnosti.  
Potrebno je navesti koliko je sati koja osoba uložila u pojedinu komponentu.

| Aktivnost | Josip Mrakovčić | Jakov Zekić | Karlo Živković | Noa Rešetar | Mateo Cerčić | Nino Strčić | 
|------------|:------:|:------:|:------:|:------:|:------:|:------:|
| Upravljanje projektom | 70| 0 | 0 | 0 | 0 | 0.001 | 
| Opis projektnog zadatka | 2 | 0 | 0 | 0 | 0 | 0 | 
| Funkcionalni zahtjevi | 2 | 3 | 3 | 3 | 3 | 0 | 
| Opis pojedinih obrazaca | 4 | 0 | 0 | 2 | 0 | 0 | 
| Dijagram obrazaca | 3 | 0 | 0 | 7 | 0 | 0 | 
| Sekvencijski dijagrami | 0 | 0 | 4 | 0 | 3 | 1 | 
| Opis ostalih zahtjeva | 1 | 2 | 2 | 0 | 0 | 0 | 
| Arhitektura i dizajn sustava | 2 | 3 | 3 | 2 | 0 | 0 |
| Baza podataka | 0 | 0 | 0 | 20 | 0 | 0 | 
| Dijagram razreda | 0 | 0 | 2 | 2 | 0 | 0 | 
| Dijagram stanja | 0 | 0 | 3 | 0 | 0 | 0 | 
| Dijagram aktivnosti | 0 | 0 | 6 | 0 | 0 | 0 | 
| Dijagram komponenti | 0 | 6 | 1 | 0 | 0 | 0 | 
| Korištene tehnologije i alati | 1 | 0 | 0 | 2 | 2 | 0 | 
| Ispitivanje programskog rješenja | 10 | 4 | 12 | 2 | 22 | 0 | 
| Dijagram razmještaja | 0 | 3 | 1 | 0 | 0 | 0 | 
| Upute za puštanje u pogon | 10 | 30 | 83 | 18 | 45 | 0 | 
| Dnevnik sastajanja | 7 | 2 | 0 | 0 | 0 | 0 | 
| Zaključak i budući rad | 0 | 2 | 0 | 0 | 0 | 0 | 
| Popis literature | 1 | 1 | 1 | 1 | 1 | 0 | 
| Izrada početne stranice | 0 | 20 | 0 | 0 | 0 | 0 | 
| Izrada baze podataka | 0 | 0 | 0 | 35| 0 | 0 |
| Spajanje s bazom podataka | 6 | 0 | 0 | 5 | 5 | 0 | 
| Izrada prezentacije | 12 | 0 | 0 | 12 | 0 | 0 | 
| Frontend | 20 | 109 | 12| 2 | 35 | 0 |
| Backend | 60 | 0 | 0 | 15 | 50 | 0 |
| Hostanje na Cloud | 16 | 0 | 0 | 0 | 7 | 0 |

---

# Dijagrami pregleda promjena

Vizualni pregled doprinosa i dinamike rada članova tima vidljiv je u sljedećim dijagramima, koji su izvučeni iz GitHub Contributors statistike.
---
![Commits over time](https://github.com/JosipMrakovcic/Room-Rently/blob/f6ae250c5219beeaf11722349e90d7879689fd72/Dokumentacija/Dijagrami/Slike/commitsovertime.png)
---
![JM](https://github.com/JosipMrakovcic/Room-Rently/blob/fa185152e4c4d5392e83e639cfa1461480223443/Dokumentacija/Dijagrami/Slike/JMcommits.png)
---
![JZ](https://github.com/JosipMrakovcic/Room-Rently/blob/fa185152e4c4d5392e83e639cfa1461480223443/Dokumentacija/Dijagrami/Slike/JZcommits.png)
---
![KŽ](https://github.com/JosipMrakovcic/Room-Rently/blob/f6ae250c5219beeaf11722349e90d7879689fd72/Dokumentacija/Dijagrami/Slike/KZcommits.png)
---
![MC](https://github.com/JosipMrakovcic/Room-Rently/blob/fa185152e4c4d5392e83e639cfa1461480223443/Dokumentacija/Dijagrami/Slike/MCcommits.png)
---
![NR](https://github.com/JosipMrakovcic/Room-Rently/blob/fa185152e4c4d5392e83e639cfa1461480223443/Dokumentacija/Dijagrami/Slike/NRcommits.png)
---
![NS](https://github.com/JosipMrakovcic/Room-Rently/blob/fa185152e4c4d5392e83e639cfa1461480223443/Dokumentacija/Dijagrami/Slike/NScommits.png)
---

