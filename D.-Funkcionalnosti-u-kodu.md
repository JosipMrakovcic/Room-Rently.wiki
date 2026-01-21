# Frontend sažetak

## Glavne rute :

### Javne rute (Za sve posjetitelje):

- / (Landing Page): Ulazna stranica aplikacije (LandingScreen). Služi za prvi dojam i usmjeravanje korisnika na glavnu tražilicu. Kod se nalazi na `/screens/Landingscren.jsx`

- /main (Početna stranica): Glavni ekran (Home.jsx - `pages/home/Home.jsx`) s prikazom smjestajnih jedinica po pogledu(`/components/featired/featured.jsx`), kapacitetu(`/components/propertylist/propertylist.jsx`) i najbolje ocjenjenim jedinicama(`/components/featuredproperties/featuredproperties.jsx`). Takoder sadrži navigacijsku traku sa google sign-inom (`/components/navbar/navbar.jsx`) i početnu tražilicu za smještajne jedinice (/components/header/Header.jsx`).

- /hotels (Rezultati pretrage): Stranica (List - `pages/list/List.jsx`) koja prikazuje popis svih dostupnih jedinica nakon što korisnik unese parametre pretrage.

- /hotels/:id (Detalji smještaja): Dinamička ruta (Hotel - `pages/hotel/Hotel.jsx`) koja prikazuje sve detalje, galeriju i mogućnost rezervacije za točno određenu jedinicu (identificiranu preko id).

---

### Korisničke rute (Za prijavljene goste)
Rute namijenjene onima koji koriste sustav za rezervacije:

- /booked-reservations (Moje rezervacije): Prikaz svih rezervacija koje je trenutno prijavljeni korisnik napravio (UserReservations- `components/userreservations/userReservations.jsx`).

---

### Administrativne rute (Za vlasnike i admine)
Rute za upravljanje objektima i poslovanjem:

- /admin (Upravljanje jedinicama): Pregled svih smještajnih jedinica i korisnika u sustavu (RentalUnits - `pages/administration/RebtalUnits.jsx`) gdje ih admin može brisati ili odabirati za uređivanje. Takoder može mijenjati adresu hotela.

- /form (Dodavanje novog): Prazna forma (from - `pages/form/form-jsx`) za unos potpuno novog apartmana ili sobe.

- /form/:id (Uređivanje postojećeg): Ista forma (from - `pages/form/form-jsx`), ali se učitava s podacima postojeće jedinice (putem id) radi izmjena.

- /owner-dashboard (Vlasnička ploča): Centralno mjesto za statistiku i pregled poslovanja iz perspektive iznajmljivača (OwnerDashboard - `components/OwnerDashboard/ownerdashboard.jsx`). Izvoz podataka u datoteke i potvrđivanje ili odbijanje rezervacija.

---

# Objašnjenja komponenti Frontenda

---

## Featured

**Opis**

`Featured` je React funkcionalna komponenta koja prikazuje istaknute kategorije smještajnih jedinica prema **tipu pogleda** (Sea, Village, Lake). Podaci (broj jedinica i slike) dohvaćaju se s backend API-ja, a klik na kategoriju vodi na stranicu s hotelima uz primjenu odgovarajućeg filtera.

**Dohvat podataka**

Prilikom učitavanja komponente šalje se `GET` zahtjev na:

```
GET /unit/counts-by-view
```

Rezultat se sprema u stanje `viewData` i koristi za prikaz broja jedinica i slika po tipu pogleda.

**Navigacija i filtriranje**

Klik na pojedinu kategoriju:

* Navigira na `/hotels`
* Prosljeđuje filter prema pogledu (npr. `seaView: true`)
* Resetira scroll na vrh stranice

**Kategorije pogleda**

Kategorije su definirane statički i povezane s backend podacima preko `label` vrijednosti:

* Sea view (`sea`)
* Village view (`village`)
* Lake view (`lake`)

Ako API ne vrati sliku ili dođe do greške, koristi se **default slika**.

---

## Featured properties

**Opis**

`Featuredproperties` je React funkcionalna komponenta koja prikazuje **najbolje ocijenjene smještajne jedinice** (top-rated). Podaci se dohvaćaju s backend API-ja, a svaka jedinica prikazana je kao kartica s osnovnim informacijama i ocjenom

**Dohvat podataka**

Prilikom mountanja komponente paralelno se dohvaćaju podaci s dva endpointa:

* `GET /unit/top-rated` – lista najbolje ocijenjenih jedinica (DTO)
* `GET /api/location` – globalna adresa objekta

Podaci se spremaju u state varijable `units` i `globalAddress`, dok se `loading` koristi za UX.

**Uvjetno renderiranje**

* Tijekom dohvaćanja podataka prikazuje se loading poruka
* Ako nema dostupnih ocjena, prikazuje se informativna poruka

**Prikaz jedinica**

Za svaku jedinicu prikazuju se:

* Slika (apsolutni ili relativni URL, uz fallback)
* Naziv jedinice
* Lokacija (globalna adresa ili fallback vrijednost)
* Cijena po noćenju
* Ocjena (ili oznaka `NEW` ako ne postoji)

Ako slika ne postoji, prikazuje se placeholder s ikonom kamere.

**Klikom na karticu navigira se na `/hotels/{idUnit}`**

---

## Header

**Opis**

`Header` je React komponenta koja služi kao **glavna pretraživačka sekcija aplikacije**. Omogućuje korisniku unos naziva smještaja, odabir raspona datuma, broja gostiju i soba te pokretanje pretrage.

**Stanja (state)**

Komponenta koristi više state varijabli za upravljanje korisničkim unosom i UI-jem:

* `destination` – tekstualni unos za pretragu po nazivu smještaja
* `date` – raspon datuma dolaska i odlaska
* `options` – broj odraslih, djece i soba
* `opendate` – kontrola vidljivosti kalendara
* `openOptions` – kontrola prikaza opcija (gosti/sobe)
* `user` – korisnik dohvaćen iz `localStorage` (ako postoji)

**Pretraga i validacija**

Glavna funkcija `handleSearch`:

* Izračunava broj noćenja na temelju odabranih datuma
* Provjerava je li odabrano barem jedno noćenje
* Sprema podatke pretrage u `sessionStorage`
* Navigira korisnika na `/hotels` uz prosljeđivanje parametara kroz `state`

Ako korisnik pokuša pretraživati bez valjanog raspona datuma, prikazuje se upozorenje.

**Odabir datuma**

* Koristi se kalendar za odabir raspona datuma
* Minimalni datum je današnji dan
* Odabrani raspon se prikazuje u čitljivom formatu (`dd/MM/yyyy`)

**Opcije (gosti i sobe)**

Korisnik može:

* Povećavati i smanjivati broj odraslih, djece i soba
* Smanjenje je ograničeno na minimalne vrijednosti (npr. barem 1 odrasla osoba i 1 soba)

**Uvjetno renderiranje**

* Ako je `type === "list"`, header se prikazuje u pojednostavljenom načinu rada
* Ako nije, prikazuje se puni naslov, opis i pretraživačka forma

**UX značajke**

* Dinamičko otvaranje/zatvaranje kalendara i opcija
* Validacija unosa prije pretrage
* Pamćenje zadnje pretrage tijekom sesije

---

## Maillist

**Opis**

`Maillist` je jednostavna prezentacijska React komponenta koja služi za prikaz **informativne i promotivne sekcije** na dnu stranice. Komponenta naglašava glavnu poruku aplikacije te prikazuje informacije o autorskim pravima.

**Sadržaj komponente**

Komponenta prikazuje:

* Glavni naslov s promotivnom porukom
* Kratki opis svrhe platforme
* Informaciju o autorskim pravima

Godina u copyright poruci generira se dinamički pomoću JavaScript-a, čime se osigurava da je uvijek aktualna.

**UX napomena**

Komponenta je statična, bez korisničke interakcije, te se koristi isključivo u informativne i estetske svrhe kao dio layouta aplikacije.

---

## Navbar

**Opis**

`Navbar` je glavna navigacijska komponenta aplikacije koja upravlja **autentikacijom korisnika**, prikazom navigacijskih opcija prema ulozi te prikupljanjem osnovnih podataka o lokaciji korisnika (država i grad).

**Autentikacija i korisnik**

* Omogućuje prijavu putem Google OAuth-a
* JWT token se dekodira i kombinira s podacima iz baze
* Podaci o korisniku i token spremaju se u `localStorage`
* Prilikom ponovnog učitavanja provjerava se valjanost sesije

Ako je token nevažeći ili je sesija istekla, korisnik se automatski odjavljuje.

**Uloge i navigacija**

Ovisno o ulozi korisnika, prikazuju se različite opcije:

* **Admin** – pristup Admin Panelu
* **Owner** – pristup Owner Dashboardu
* **Korisnik** – pristup vlastitim rezervacijama

Svaki prijavljeni korisnik ima mogućnost odjave.

**Lokacija korisnika**

Ako korisnik nema definiranu državu ili grad, automatski se prikazuje prozor za unos lokacije.

Prozor omogućuje:

* Odabir države i grada iz unaprijed definiranih opcija
* Ručni unos države ili grada ako je odabrano "Other"
* Validaciju unosa prije spremanja

Podaci se spremaju na backend i ažuriraju u lokalnom stanju korisnika.

**Upravljanje stanjem (state)**

Komponenta koristi state za:

* Trenutnog korisnika
* Vidljivost modala za lokaciju
* Odabranu državu i grad
* Vrijednosti ručnog unosa lokacije

Promjenom države automatski se resetira odabir grada.

**UX ponašanje**

* Automatska provjera profila pri loginu
* Prisilni unos lokacije ako podaci nedostaju
* Dinamički prikaz navigacijskih gumbi prema ulozi
* Brzi logout uz čišćenje lokalnih podataka

---

## OwnerDashboard 

**Opis komponente**

`OwnerDashboard` je centralno upravljačko sučelje za vlasnike smještajnih jedinica. Omogućuje pregled poslovne statistike, upravljanje rezervacijama te izvoz analitičkih i tabličnih podataka.

**Kontrola pristupa**

Komponenta je dostupna isključivo korisnicima s ulogom vlasnika. Prilikom učitavanja provjerava se korisnik iz lokalne pohrane, a neautorizirani korisnici se automatski preusmjeravaju.

**Navigacija i kartice**

Sučelje je podijeljeno u dvije glavne kartice:

* *Statistics* – analitički pregled poslovanja
* *Reservations* – upravljanje rezervacijama

Aktivna kartica se pamti u lokalnoj pohrani i vraća pri ponovnom učitavanju stranice.

**Filteri po vremenu**

Podaci se mogu filtrirati po godini i mjesecu. Dostupne godine se automatski izračunavaju na temelju postojećih rezervacija, a promjena filtera resetira paginaciju.

**Statistika i analitika**

U statističkom dijelu prikazuju se grafovi koji uključuju:

* broj gostiju po mjesecima
* najviše ocijenjene smještajne jedinice
* najčešće tražene pogodnosti
* popularnost jedinica
* raspodjelu gostiju po državama i gradovima

Svi statistički izračuni su optimizirani i automatski se ažuriraju pri promjeni filtera.

**Upravljanje rezervacijama**

U kartici *Reservations* vlasnik može:

* pregledavati rezervacije u tabličnom i kartičnom prikazu
* filtrirati rezervacije po vremenskom razdoblju
* mijenjati status rezervacije (Confirm, Reject, Complete, Cancel)

Određene akcije su vremenski ograničene (npr. završetak rezervacije je moguć tek nakon početka boravka).

**Korisničko iskustvo**

Dashboard je prilagođen i za desktop i mobilni prikaz, s automatskim prebacivanjem između tablice i kartica te jasnim vizualnim oznakama statusa rezervacija.

---

## PropertyList

Ova komponenta prikazuje kategorije smještajnih jedinica prema broju kreveta i omogućuje brzu pretragu klikom na odabranu kategoriju.

**Dohvat podataka**

Pri učitavanju komponente šalje se GET zahtjev prema backendu (`/unit/counts-by-beds`) koji vraća statistiku o broju jedinica po broju kreveta, zajedno s pripadajućim slikama.

**Upravljanje stanjem**

Podaci s backenda pohranjuju se u lokalni state (`bedData`) i koriste se za dinamički prikaz broja dostupnih jedinica i slika.

**Kategorije kreveta**

Komponenta koristi unaprijed definirane kategorije (1–5 kreveta). Ako backend ne vrati sliku za određenu kategoriju, koristi se zadana lokalna slika.

**Navigacija i pretraga**

Klikom na kategoriju korisnik se preusmjerava na stranicu s rezultatima (`/hotels`), pri čemu se broj kreveta automatski postavlja kao filter pretrage.

**Prikaz i fallback logika**

Ako slika s backenda nije dostupna ili se ne može učitati, automatski se prikazuje zadana slika kako bi se osigurao stabilan UI.

---

## ReserveModal

**Opis komponente**

`ReserveModal` je modalna komponenta koja omogućava korisniku da rezervira odabranu smještajnu jedinicu. Komponenta prikazuje kalendar za odabir datuma, broj gostiju te dodatne opcije koje je moguće odabrati za rezervaciju.

**Kontrola pristupa**

Komponenta zahtijeva da korisnik bude prijavljen. Provjerava se postoji li `access_token` u `localStorage`. Ako korisnik nije prijavljen, prikazuje se poruka "Access Denied" i gumb za preusmjeravanje na prijavu.

**Upravljanje datumima**

Komponenta koristi `react-date-range` biblioteku za odabir raspona datuma. Datumi se pohranjuju u stanje `dates`. Također, dohvaćaju se zauzeti datumi s servera kako bi se onemogućio odabir već rezerviranih datuma. Logika je prilagođena hotelijerstvu: zadnji dan (check-out) se ne smatra zauzetim.

**Upravljanje gostima**

Korisnik može odabrati broj odraslih i djece. Postoje ograničenja za svaku kategoriju (definirana u `unit` objektu) te ukupni kapacitet. Brojači omogućuju povećanje i smanjenje broja gostiju, uz automatsku provjeru ograničenja.

**Dodatne opcije**

Prikazuju se samo one opcije koje su dostupne za određenu jedinicu (prema `unit` objektu). Korisnik ih može odabrati putem checkboxova.

**Proces rezervacije**

Kada korisnik pritisne "Confirm Reservation", podaci se šalju na server. U slučaju uspjeha, prikazuje se potvrda. U slučaju greške, prikazuje se odgovarajuća poruka.

**Struktura podataka**

Komponenta prima sljedeće props:

- `setOpenReserve`: funkcija za zatvaranje modala
- `unit`: objekt koji sadrži podake o smještajnoj jedinici

**Stanje komponente**

- `options`: objekt s boolean vrijednostima za svaku dodatnu opciju
- `dates`: niz s jednim objektom koji sadrži `startDate`, `endDate` i `key`
- `guests`: objekt s brojem odraslih i djece
- `showThanks`: boolean koji određuje prikazuje li se potvrda rezervacije
- `disabledDates`: niz datuma koji su već zauzeti

**Metode i funkcije**

- `useEffect` za dohvat zauzetih datuma prilikom učitavanja komponente
- `modifyGuests` za ažuriranje broja gostiju
- `handleConfirm` za slanje podataka o rezervaciji na server

---

## Searchitem

**Opis**

`Searchitem` je React komponenta zadužena za prikaz pojedinačne smještajne jedinice u rezultatima pretrage. Ona vizualizira ključne informacije o objektu, upravlja prikazom slika s ugrađenim "fallback" mehanizmom te upravlja prikazom lokacije i ocjena.

**Prikaz medija i upravljanje greškama**

Komponenta koristi naprednu logiku za prikaz naslovne slike (`coverImage`):

* **Pametni URL:** Prepoznaje radi li se o vanjskom linku (`http`) ili lokalnoj putanji s backenda koju spaja s `API_URL`.
* **Fallback sustav:** Ako slika ne postoji u bazi ili se dogodi greška pri učitavanju, prikazuje se poseban `siNoPhoto` blok s porukom "No Photo Found".
* **Vizualna stabilnost:** Koristi prozirni pixel (`transparentPixel`) kako bi spriječila beskonačne petlje kod grešaka i `opacity` tranziciju za glađi prikaz nakon učitavanja.

**Dohvaćanje lokacije**

* **API poziv:** Ako objekt nema definiranu fiksnu lokaciju, komponenta pokušava dohvatiti globalnu adresu s backenda putem `/api/location`.
* **Fallback lokacija:** U slučaju neuspjeha API poziva, automatski se postavlja zadana vrijednost "Zagreb, Croatia".
* **Optimizacija:** Koristi `useRef` (`isFetching`) kako bi se spriječilo višestruko pozivanje API-ja prilikom ponovnog renderiranja.

**Logika ocjenjivanja (Rating)**

Ovisno o brojčanoj ocjeni (`averageRating`), komponenta dinamički dodjeljuje tekstualnu labelu:

* **9.5+** – Exceptional
* **9.0+** – Superb
* **8.5+** – Excellent
* **8.0+** – Very Good
* Inače – Good (ili "No reviews yet" ako ocjena ne postoji)

**Informacije o jedinici i pogodnosti**

Komponenta dinamički renderira detalje o smještaju koristeći kondicionalni prikaz:

* **Tip i kapacitet:** Razlikuje "Entire Apartment" i "Private Room" te pravilno ispisuje jedninu/množinu za sobe, krevete i osobe.
* **Tagovi pogodnosti:** Prikazuje oznake za WiFi, Parking i Klimu (AC) samo ako su te vrijednosti istinite (`true`) u `unit` objektu.
* **Otkazivanje:** Ističe informaciju o besplatnom otkazivanju radi poticanja konverzije.

**UX i Navigacija**

* **Interaktivnost:** Cijela kartica je klikabilna i vodi korisnika na detaljan pregled jedinice (`/hotels/:idUnit`).
* **Loading stanje:** Dok se slika učitava, prikazuje se `siImgPlaceholder` kako bi se izbjeglo skakanje sadržaja (layout shift).
* **Poziv na akciju:** Sadrži jasno istaknutu cijenu i gumb "See availability".

---

## Userreservations

**Opis**

`UserReservations` je komponenta koja korisnicima omogućuje pregled, upravljanje i ocjenjivanje njihovih rezervacija. Komponenta služi kao centralno mjesto za praćenje povijesti boravaka, otkazivanje aktivnih rezervacija te davanje povratnih informacija nakon završenog boravka.

**Autentikacija i dohvat podataka**

* **Zaštita pristupa:** Prilikom učitavanja, komponenta provjerava postojanje `access_token`-a. Ako token nije pronađen, korisnik se automatski preusmjerava na početnu stranicu.
* **API integracija:** Rezervacije se dohvaćaju s backenda putem autoriziranog GET zahtjeva na `/unitReservation/my-reservations`.
* **Pametno sortiranje:** Podaci se automatski sortiraju tako da se otkazane rezervacije (`Cancelled`) prikazuju na dnu, dok su aktivne rezervacije poredane kronološki prema datumu početka boravka.

**Upravljanje otkazivanjem**

* **Uvjetno otkazivanje:** Gumb za otkazivanje dostupan je samo za rezervacije sa statusom `Pending` ili `Confirmed`.
* **Sustav potvrde:** Implementiran je modalni prozor za potvrdu kako bi se spriječilo slučajno otkazivanje.
* **Ažuriranje stanja:** Nakon uspješnog otkazivanja na backendu, lokalni state se automatski ažurira i ponovno sortira bez potrebe za osvježavanjem cijele stranice.

**Sustav ocjenjivanja (Rating)**

Komponenta uključuje specifičnu poslovnu logiku za ocjenjivanje boravka:

* **Vremensko ograničenje:** Korisnik može ocijeniti smještaj samo ako je status rezervacije `Completed` i ako nije prošlo više od **3 dana** od završetka boravka (`endDate`).
* **Jednokratna ocjena:** Jednom dana ocjena se sprema i prikazuje (npr. "8/10"), onemogućujući ponovno ocjenjivanje iste rezervacije.
* **Skala ocjena:** Korisnik bira ocjenu od 1 do 10 putem interaktivnih gumba.

**Korisničko iskustvo (UX)**

* **Prikaz detalja:** Svaka kartica rezervacije sadrži naziv smještaja, ID broj, formatirane datume, broj gostiju te popis odabranih dodatnih pogodnosti (`amenities`).
* **Indikatori stanja:** Koristi se vizualni indikator učitavanja (`loading`) i različite boje za statuse rezervacija.
* **Empty State:** Ako korisnik nema rezervacija, prikazuje se prigodna poruka s gumbom za brzi povratak na pretragu i rezervaciju.
* **Povratna informacija:** Implementirane su poruke o uspjehu (npr. nakon slanja ocjene ili otkazivanja) kako bi korisnik bio siguran u ishod akcije.

---

## Rental units 

**Opis**

`RentalUnits ` je centralna administrativna ploča koja omogućuje upravljanje cjelokupnim sustavom. Komponenta je podijeljena na upravljanje smještajnim jedinicama, korisničkim računima i globalnim postavkama lokacije objekta.

**Sigurnost i autorizacija**

* **RBAC (Role-Based Access Control):** Prilikom učitavanja, komponenta provjerava ima li prijavljeni korisnik `is_admin` privilegije. Ako nema, automatski se preusmjerava na `/main`.
* **Zaštićeni API pozivi:** Svi ključni zahtjevi (brisanje, ažuriranje uloga, spremanje lokacije) šalju `Bearer` token u zaglavlju autorizacije.
* **Samoočuvanje:** Onemogućeno je brisanje vlastitog admin računa ili promjena vlastite uloge kako bi se spriječio gubitak pristupa panelu.

**Upravljanje smještajnim jedinicama (Units)**

* **Pregled i CRUD:** Prikazuje listu svih jedinica s informacijom o tipu (Apartman ili Soba s brojem jedinica).
* **Duboko brisanje:** Funkcija `handleDeleteUnit` ne briše samo zapis u bazi, već šalje zahtjev za brisanje svih povezanih datoteka (slika) s diska poslužitelja.
* **Navigacija:** Integracija s formom za uređivanje i kreiranje novih jedinica putem `useNavigate`.

**Upravljanje korisnicima i ulogama**

* **Dinamička promjena uloga:** Admin može promijeniti ulogu bilo kojeg korisnika u `User`, `Owner` ili `Admin` putem padajućeg izbornika, što odmah šalje ažuriranje na backend.
* **Upravljanje računima:** Omogućuje trajno brisanje korisnika iz sustava uz sigurnosnu potvrdu (`window.confirm`).

**Globalna lokacija i Google Maps integracija**

* **Konfiguracija adrese:** Admin može definirati globalnu adresu nekretnine koja služi kao "fallback" za jedinice bez specifične lokacije.
* **Vizualni pregled:** Implementiran je Google Maps Embed API koji dinamički prikazuje kartu na temelju unesene adrese.
* **UX dodaci:** Mogućnost sakrivanja/prikazivanja karte radi preglednosti sučelja.

**Upravljanje stanjem i UX**

* **Persistentni Tabovi:** Koristi `localStorage` za spremanje aktivnog taba (`units` ili `users`), tako da korisnik ostaje na istom mjestu nakon osvježavanja stranice.
* **Sidebar navigacija:** Jasno odvojene sekcije u bočnom izborniku za brzi prijelaz između različitih administrativnih zadataka.
* **Instant feedback:** Lokalno stanje (state) se ažurira odmah nakon uspješnog API odgovora kako bi sučelje bilo responzivno bez potrebe za ponovnim učitavanjem cijele stranice.

---

## Form

**Opis**

`ApartmentForm` je kompleksna administratorska komponenta koja služi za kreiranje novih ili uređivanje postojećih smještajnih jedinica. Upravlja opsežnim setom podataka, uključujući osnovne informacije, cijene, kapacitete, poglede, pogodnosti te napredni sustav za upravljanje galerijom slika.

**Upravljanje stanjem i inicijalizacija**

* **Dualni način rada:** Komponenta detektira `id` iz URL-a pomoću `useParams`. Ako `id` postoji, prelazi u "Edit" mod i dohvaća podatke s API-ja; u suprotnom radi u "Create" modu.
* **Zaštita pristupa:** Pristup je strogo ograničen na korisnike s `is_admin` statusom. Neautorizirani korisnici se preusmjeravaju na početnu stranicu.
* **Validacija unosa:** Implementirana je logika koja sprječava unos negativnih vrijednosti za cijene, broj soba i kreveta direktno unutar `handleChange` funkcije.

**Sustav upravljanja slikama (Media Manager)**

Komponenta sadrži sofisticiran sustav za rad s fotografijama:

* **Preview & Blob:** Koristi `URL.createObjectURL` za trenutačni prikaz novoizabranih slika prije samog uploada.
* **Cover Image logika:** Omogućuje adminu da klikom na sliku odabere koja će biti glavna ("Cover"). Stanje se prati putem `coverIndex`.
* **Sinkronizacija s backendom:** * Prati slike koje treba obrisati putem `imagesToDelete` niza.
    * Razlikuje nove datoteke (koje zahtijevaju `FormData` upload) od postojećih slika koje već imaju ID u bazi.
    * Automatski revokira Blob URL-ove radi uštede memorije.

**Poslovna logika i formatiranje podataka**

* **Tipovi jedinica:** Dinamički mijenja polja unosa ovisno o tome je li odabran "Apartment" (unos broja soba unutar jedinice) ili "Room" (broj istovjetnih jedinica u objektu).
* **View & Amenities:** Grupirani checkbox unosi koji se prilikom slanja mapiraju u booleane (`seaView`, `hasWifi`, itd.) kako bi odgovarali shemi baze podataka.
* **Resetiranje pogleda:** Specifična logika osigurava da se odabir pogleda (Views) ponaša kao radio-gumb unutar checkbox strukture (dozvoljava samo jedan primarni pogled).

**Proces spremanja (Submit Flow)**

Slanje obrasca se odvija u tri kritična koraka:

1. **Ažuriranje jedinice:** Šalje se `JSON` payload s tekstualnim i numeričkim podacima.
2. **Čišćenje i Upload:** Prvo se brišu slike označene za uklanjanje, a zatim se sukcesivno uploadaju nove datoteke putem `multipart/form-data`.
3. **Finalizacija naslovnice:** Nakon uploada, šalje se poseban `PUT` zahtjev na `/set-cover` kako bi se backendu točno naznačilo koja slika (bilo stara, bilo tek uploadana) mora biti primarna.

**UX značajke**

* **Vizualni indikatori:** "Cover" značka (badge) i plavi okvir jasno signaliziraju koja je slika trenutno glavna.
* **Sigurnosne potvrde:** `window.confirm` dijalog sprječava slučajan gubitak podataka prilikom odustajanja (Cancel).
* **Automatska navigacija:** Nakon uspješne operacije, korisnik se vraća na `AdminDashboard`.

---

## Home

**Opis**

`Home` komponenta služi kao početna stranica aplikacije. Njezina primarna uloga je strukturiranje vizualnog identiteta stranice kroz kompoziciju različitih specijaliziranih komponenti te inicijalizacija korisničke sesije čišćenjem starih parametara pretrage.

**Upravljanje stanjem i sesijom**

* **Resetiranje pretrage:** Unutar `useEffect` kuke, komponenta koristi `sessionStorage.removeItem("lastSearch")`. Ovo osigurava da se pri svakom povratku na početnu stranicu brišu prethodni kriteriji pretrage, omogućujući korisniku svježi početak bez zaostalih filtera.

**Struktura i kompozicija**

Stranica je organizirana u jasne sekcije radi postizanja maksimalne preglednosti:

* **Navigacijski dio:** Sadrži `Navbar` i `Header` koji su fiksirani na vrhu i pružaju osnovne alate za navigaciju i primarnu tražilicu.
* **Glavni kontejner (`homecontainer`):** Centralni dio stranice koji grupira ključne funkcionalnosti:
    * **Featured:** Pregled smještajnih jedinica kategoriziranih prema pogledu.
    * **Propertylist:** Pregled smještajnih jedinica kategoriziranih prema kapacitetu (npr. apartmani za parove, obitelji, grupe).
    * **Featuredproperties:** Sekcija "Apartments guests love" koja dinamički prikazuje najbolje ocijenjene jedinice ili one s najviše recenzija.
    * **Maillist:** Komponenta za dinamički prikaz godine i informacija o autorskim pravima.

---

## Hotel

**Opis**

`Hotel` je detaljna stranica smještajne jedinice koja služi za prikaz svih informacija o specifičnom apartmanu ili sobi. Komponenta integrira galeriju slika, detaljne opise, popis pogodnosti, Google Maps lokaciju te sustav za pokretanje procesa rezervacije.

**Dohvat podataka i lokalizacija**

* **Dinamički API pozivi:** Koristi `useParams` za dohvaćanje ID-a jedinice iz URL-a. Paralelno izvršava pozive za detalje same jedinice (`/unit/:id`) i za globalnu adresu objekta (`/api/location`).
* **Fallback logika adrese:** Prioritet prikaza lokacije ima globalna adresa iz baze, zatim specifična lokacija jedinice, a kao krajnji fallback koristi se "Zagreb, Croatia".

**Upravljanje galerijom i medijima**

* **Pametno sortiranje:** Slike se automatski sortiraju tako da se naslovna slika (`cover`) uvijek prikazuje prva u galeriji.
* **Integrirani Slider:** Klikom na bilo koju sliku otvara se "Lightbox" preglednik (modalni slider) koji omogućuje navigaciju kroz fotografije pomoću strelica i zatvaranje na ikonu ili klik izvan slike.
* **Hibridni URL-ovi:** Logika prepoznaje radi li se o Cloud/S3 linku (počinje s `http`) ili lokalnoj putanji s API poslužitelja, osiguravajući ispravan prikaz bez obzira na izvor pohrane.
* **Error Handling:** U slučaju greške pri učitavanju slike, automatski se prikazuje `default_room.jpg`.

**Prikaz detalja i pogodnosti**

* **Dinamički opisi:** Prikazuje primarni naslov i sadržaj opisa, kao i opcionalne "Property Highlights" (sekundarni opis).
* **Kapacitet i struktura:** Vizualno razdvaja broj soba, kreveta te maksimalan broj odraslih osoba i djece koristeći intuitivne ikone (Emoji).
* **Smart Amenity Tags:** Komponenta provjerava postojanje pogodnosti (WiFi, Parking, AC, itd.) i ispisuje ih samo ako su dostupne. Ako nema niti jedne navedene pogodnosti, prikazuje se obavijest korisniku.

**Rezervacijski sustav i interakcija**

* **ReserveModal:** Klikom na gumb "Reserve or Book Now!" aktivira se `ReserveModal` koji prima objekt jedinice i upravlja procesom rezervacije termina.
* **Google Maps integracija:** Na dnu stranice nalazi se interaktivni `iframe` koji prikazuje točnu lokaciju objekta na temelju adrese iz sustava.
* **Navigacija:** Uključuje "Back" gumb koji vraća korisnika na prethodnu stranicu (obično listu rezultata pretrage) zadržavajući kontekst.

---

## List

**Opis**

`List` je funkcionalno najbogatija stranica aplikacije koja služi za pretraživanje, filtriranje i prikaz dostupnih smještajnih jedinica. Komponenta upravlja složenim stanjem filtera, sinkronizacijom s URL-om i perzistencijom podataka kroz sesiju.

**Upravljanje stanjem i perzistencija**

* **Session Storage integracija:** Komponenta koristi `sessionStorage` pod ključem `lastSearch` kako bi zapamtila sve korisnikove preferencije (datume, broj osoba, filtere). To omogućuje da se parametri pretrage ne izgube prilikom osvježavanja stranice ili povratka s detaljnog pregleda apartmana.
* **Hibridna inicijalizacija:** Stanje se inicijalizira prioritetnim redoslijedom: `sessionStorage` -> `location.state` (podaci s Home stranice) -> zadane (default) vrijednosti.
* **Automatsko spremanje:** `useEffect` kuka prati svaku promjenu bilo kojeg filtera i automatski ažurira `sessionStorage`, osiguravajući besprijekoran UX.

**Logika pretraživanja i filtriranja**

* **Napredni API filteri:** Funkcija `handleSearch` šalje `GET` zahtjev na `/unit/filter` s opsežnim setom `query` parametara. Backend obrađuje logiku dostupnosti na temelju datuma, cijene, kapaciteta i specifičnih pogodnosti.
* **Validacija datuma:** Implementirana je provjera koja sprječava pretragu ako je datum odlaska prije datuma dolaska, uz vizualni indikator broja noćenja.
* **Ekskluzivni pogledi (Views):** Logika unutar `handleViewChange` osigurava da korisnik može odabrati samo jedan primarni pogled (Sea, Lake ili Village), automatski isključujući ostale pri odabiru novog.
* **Tip smještaja:** Dinamički prilagođava UI; ako korisnik odabere "Room", polje za broj soba se skriva jer se podrazumijeva jednokrevetna jedinica.

**Korisničko sučelje (UI) i komponente**

* **DateRange Picker:** Integrira `react-date-range` za intuitivan odabir termina boravka.
* **Dropdown sekcije:** Pogodnosti (Amenities) i pogledi (Views) su skriveni unutar sklopivih (collapsible) izbornika radi očuvanja prostora i preglednosti bočne trake.
* **Searchitem:** Svaki rezultat pretrage prikazuje se putem modularne `Searchitem` komponente koja prima podatke o jedinici.
* **Loading & Empty states:** Jasno komunicira stanje procesa ("Loading...") ili situaciju kada nema rezultata ("No results found").

---

## Landingscreen

**Opis**

`LandingScreen` je uvodna (Hero) komponenta koja služi kao prvi kontakt korisnika s aplikacijom. Njezina primarna svrha je brendiranje i pružanje jasnog poziva na akciju (Call to Action - CTA) kako bi se korisnik usmjerio prema glavnom dijelu aplikacije.

**Funkcionalnost i navigacija**

* **CTA Navigacija:** Komponenta koristi `useNavigate` kuku iz `react-router-dom` biblioteke. Definirana funkcija `Mapsmain` preusmjerava korisnika na rutu `/main`, što predstavlja ulaznu točku u funkcionalni dio platforme (pretragu i pregled).
* **Jednostavnost interakcije:** Cijela interakcija svedena je na jedan primarni gumb ("Find a Place to Stay"), čime se smanjuje kognitivno opterećenje korisnika i ubrzava proces konverzije.

**Struktura i vizualni identitet**

* **Branding:** Ističe naziv platforme ("Room-Rently") i kratki, upečatljivi slogan koji objašnjava vrijednost usluge (od soba do modernih apartmana).
* **Layout:** Koristi standardnu `row/col` mrežnu strukturu (vjerojatno baziranu na Bootstrapu ili sličnom sustavu) kako bi se osiguralo centralizirano i responzivno prikazivanje sadržaja.
* **Stilizacija:** Stilovi su izolirani u `Landingscreen.css`, što omogućuje specifično vizualno oblikovanje pozadine (često preko cijelog zaslona) bez utjecaja na ostatak aplikacije.

---

# Backend sažetak

Ovaj dokument pruža dubinski pregled arhitekture, sigurnosnih postavki i poslovne logike backend dijela aplikacije za rezervaciju smještaja. Sustav je dizajniran kao REST API koji komunicira s React frontendom i koristi OAuth2/JWT za autentifikaciju.

## Rute

### 1. Javne rute

Dostupne svim posjetiteljima.
Rute koje omogućuju osnovno pregledavanje sadržaja, pretragu i rad kalendara bez potrebe za prijavom:

* **/unit/all**, **/unit/filter**, **/unit/top-rated**: Osnovno dohvaćanje i filtriranje smještajnih jedinica.
* **/unit/{id}**: Detaljni prikaz specifične jedinice (korištenjem regex validacije za ID).
* **/unit/counts-by-beds**, **/unit/counts-by-view**, **/unit/summary**: Rute za statistiku i prikaz kategorija na početnoj stranici.
* **/unitReservation/occupied-dates/**: Ključna ruta za kalendar koja omogućuje prikaz zauzetosti.
* **/api/location**: Javni pristup općim informacijama o lokaciji objekta (GET metoda).

### 2. Korisničke rute

Zahtijevaju validan JWT / Login.
Rute namijenjene prijavljenim gostima za interakciju sa sustavom rezervacija:

* **/addPerson**, **/me**, **/updateCountry**: Inicijalna registracija nakon Google prijave i upravljanje profilom korisnika.
* **/unitReservation/add**: Slanje zahtjeva za novu rezervaciju.
* **/unitReservation/my-reservations**: Pregled povijesti i trenutno aktivnih rezervacija korisnika.
* **/unitReservation/cancel/** & **/unitReservation/rate/**: Akcije otkazivanja i ocjenjivanja vlastitih rezervacija.

### 3. Administrativne i Vlasničke rute

Login + RBAC kontrola
Iako su zaštićene osnovnom autentifikacijom, ove rute u kontrolerima provjeravaju uloge (Admin/Owner):

* **/unit/add**, **/unit/update/**: Upravljanje (dodavanje i uređivanje) smještajnim jedinicama i njihovim opisima.
* **/unitImg/**: Potpuna kontrola nad multimedijom (upload novih i brisanje postojećih slika).
* **/allPersons**, **/deletePerson/**, **/updateRole/**: Administracija korisnika, brisanje računa i dodjeljivanje prava pristupa.
* **/unitReservation/all**: Centralni pregled svih rezervacija u sustavu za vlasnike i administratore.
* **/unitReservation/update-status/**: Poslovna logika za potvrđivanje (Confirm), odbijanje (Reject) ili zatvaranje rezervacija.

---

## Objašnjenja Security komponenti

### SecurityFilterChain (Centralna zaštita)

**Izolacija resursa**: Koristi `requestMatchers` za precizno definiranje tko može pristupiti kojem dijelu sustava. Ovo osigurava da kritične funkcije, poput promjene uloga ili brisanja jedinica, budu nedostupne običnim posjetiteljima.

**Stateless arhitektura**: Sustav je konfiguriran kao `.oauth2ResourceServer`. Umjesto klasičnih sesija u memoriji, backend validira svaki dolazni zahtjev putem JWT tokena, što omogućuje veću sigurnost i lakše skaliranje aplikacije.

**Regex validacija rute**: Putanja `/unit/{id:[0-9]+}` koristi regularne izraze kako bi osigurala da se API poziva isključivo s brojčanim identifikatorima, čime se automatski odbacuju neispravni upiti već na razini sigurnosnog filtra.

---

### CORS Configuration (Cross-Origin Resource Sharing)

**Dinamička sigurnost podrijetla**: Backend strogo kontrolira pristup i dopušta komunikaciju isključivo s adrese definirane u `${frontend.url}` varijabli, sprječavajući zahtjeve s neovlaštenih domena.

**Sanitizacija URL-a**: Implementirana je logika `replaceAll("/$", "")` koja automatski čisti URL od kose crte na kraju. Ovo sprječava česte pogreške u konfiguraciji zbog kojih preglednici blokiraju "cross-origin" zahtjeve.

**Optimizacija performansi (MaxAge)**: Postavljanjem `setMaxAge(3600L)`, preglednik sprema dopuštenja (preflight odgovore) na jedan sat. To ubrzava rad frontenda jer se smanjuje broj ponovljenih provjera sigurnosnih polica pri svakom kliku.

---

### OAuth2 & JWT Integracija

**Google OAuth kompatibilnost**: Integracija s `jwt(Customizer.withDefaults())` omogućuje backendu da automatski prepozna, dekodira i validira tokene koje korisnik dobije nakon prijave putem Google-a na frontend aplikaciji.

**Defaultna zaštita (AnyRequest)**: Svaka ruta koja nije izričito navedena u javnoj sekciji automatski se postavlja u `authenticated()` mod, primjenjujući sigurnosni princip "Zero Trust" – sve je zaključano dok se ne dokaže identitet.

## CSRF (Cross-Site Request Forgery)

**Onemogućavanje zaštite**: CSRF zaštita je isključena (`csrf.disable()`) jer se aplikacija oslanja na JWT tokene u `Authorization` headeru. Budući da se autentifikacija ne vrši putem automatskih kolačića (cookies) preglednika, rizik od CSRF napada je eliminiran samim dizajnom komunikacije.

---

## Config
### SecurityConfig.java
Centralna točka sustava koja definira pristup resursima i sigurnosne protokole.

* **CORS (Cross-Origin Resource Sharing):** Konfiguriran je da dopušta pristup isključivo s URL-a frontenda. Dozvoljava metode `GET`, `POST`, `PUT`, `DELETE` te nužna zaglavlja poput `Authorization`.
* **OAuth2 Resource Server:** Backend djeluje kao resursni poslužitelj koji validira JWT tokene.
* **Autorizacijska pravila:**
    * **Javne rute:** Pregled smještaja, filtriranje, statistike i zauzeti datumi dostupni su svima bez prijave.
    * **Korisničke rute:** Rezervacija smještaja, otkazivanje vlastitih rezervacija, ocjenjivanje i ažuriranje profila zahtijevaju autentifikaciju.
    * **Admin/Owner rute:** Dodavanje/uređivanje jedinica, upravljanje slikama, promjena uloga korisnika i potvrđivanje rezervacija zaštićeni su i zahtijevaju posebne privilegije.

---

## Controller 

Ovaj modul predstavlja ulaznu točku u aplikaciju. Controlleri su odgovorni za primanje HTTP zahtjeva s frontenda, njihovu obradu putem servisa te vraćanje odgovarajućih HTTP odgovora klijentu.

**Tehnologije**
- **Spring RestController**: Definira klase kao RESTful web servise.
- **Request Mapping**: Korištenje anotacija poput `@GetMapping`, `@PostMapping`, `@PutMapping` i `@DeleteMapping` za usmjeravanje ruta.
- **ResponseEntity**: Omogućuje preciznu kontrolu nad HTTP statusnim kodovima (200 OK, 201 Created, 404 Not Found, itd.).
- **Cross-Origin Resource Sharing (CORS)**: Konfiguriran za sigurnu komunikaciju s frontend klijentom.

---

### 1. PersonController.java
Upravlja profilima korisnika i sustavom dozvola.

* **Automatska registracija (`/addPerson`):** Pri prvoj prijavi korisnika, sustav ga sprema u bazu podataka. 
    * *Logika prvog korisnika:* Ako je baza prazna, prvi registrirani korisnik automatski postaje **Admin**. Svi ostali postaju **Useri**.
* **Upravljanje ulogama:** Admini mogu dodjeljivati uloge `Admin`, `Owner` ili `User` drugim korisnicima te brisati profile (osim vlastitog).
* **Perzistencija lokacije:** Korisnici mogu spremiti svoju državu i grad radi brže izrade rezervacija u budućnosti.

---

### 2. UnitController.java
Upravlja objektima (apartmani, sobe) i njihovom sinkronizacijom.

* **Automatizacija soba:** Ako se kreira objekt koji nije apartman (npr. Hostel), sustav na temelju unesenog broja soba automatski generira pod-jedinice ("Soba 01", "Soba 02", itd.).
* **Pametno ažuriranje:** Prilikom smanjivanja broja soba, sustav provjerava postoje li aktivne rezervacije za te sobe. Ako postoje, sprječava brisanje kako bi zaštitio podatke gostiju.
* **Filtriranje i pretraga:** Napredna logika koja kombinira termine, kapacitet, cijenu, poglede (more, jezero, selo) i pogodnosti (WiFi, parking, klima).

---

### 3. UnitImgController.java
Upravlja vizualnim identitetom smještaja.

* **Sustav mapa:** Slike su organizirane u `cover` (naslovna) i `other` (ostale) mape. 
* **Logika naslovne slike:** Postavljanje nove naslovne slike automatski premješta staru naslovnu sliku u mapu s ostalim slikama, osiguravajući da svaki objekt ima točno jedan "cover".
* **Potpuno brisanje (Full Cleanup):** Prilikom brisanja jedinice, sustav automatski otkazuje sve aktivne rezervacije uz obavijest korisnicima putem emaila te briše sve povezane datoteke s Clouda.

---

### 4. UnitReservationController.java
Upravlja cijelim životnim ciklusom boravka gosta.

* **Automatska dodjela soba:** Ako korisnik rezervira sobu u objektu s više jedinica, sustav automatski pronalazi i dodjeljuje prvu slobodnu sobu za te datume.
* **Provjera zauzetosti:** Izračunava "Occupied Dates" na temelju ukupnog kapaciteta soba. Datum je zauzet samo ako su sve sobe unutar tog objekta popunjene.
* **PDF i Email integracija:** Nakon uspješne rezervacije, sustav generira PDF potvrdu i šalje je gostu na email.
* **Ocjenjivanje:** Nakon završetka boravka ("Completed"), korisnik može ostaviti ocjenu koja automatski ažurira prosječni rejting objekta.

---

### 5. ReservationTask.java
* **Cron Job:** Svaki dan u ponoć (`0 0 0 * * *`), sustav pokreće automatsku provjeru.
* **Auto-Complete:** Rezervacije koje su u statusu "Confirmed", a čiji je datum završetka prošao, automatski se prebacuju u status "Completed", omogućujući korisnicima da ostave recenziju.

---

### 6. LocationController.java
* Upravlja jednom globalnom adresom za cijeli objekt (npr. sjedište ili glavna recepcija) koja se koristi kao zadana lokacija ako specifična jedinica nema unesenu adresu.

---

## Dto

Ovaj modul sadrži definicije objekata za prijenos podataka (DTO) unutar Spring Boot aplikacije. Ovi objekti služe kao posrednici između baze podataka (entiteta) i krajnjeg korisnika (frontend klijenta), osiguravajući optimiziranu i sigurnu komunikaciju.

**Tehnologije:**
- **Java 17+**
- **Lombok**: Korišten za smanjenje boilerplate koda (`@Data`, `@AllArgsConstructor`).
- **Java Records**: Korišteni za nepromjenjive (immutable) nositelje podataka.

Svi DTO-ovi su dizajnirani tako da budu lagani za serijalizaciju u **JSON** format, što omogućuje brzu i efikasnu komunikaciju s REST API klijentima.
Nazivi tablica u bazi podataka koriste **snake_case** (npr. `unit_reservation`, `unit_img`), dok Java kod prati **CamelCase** standard.

---

### 1. Rezervacije i Termini

#### 1.1. ReservationRequest.java
Koristi se za slanje novih zahtjeva za rezervaciju s frontenda na backend.
- **Ključna polja**: `startDate`, `endDate`, `personId`, `unitId`, broj gostiju i popis dodatnih pogodnosti (`amenities`).

#### 1.2. OccupiedDateDTO.java
Služi za slanje informacija o zauzetim terminima određenog smještaja.
- **Svrha**: Omogućuje kalendaru na klijentskoj strani da vizualno onemogući odabir već zauzetih datuma.

---

### 2. Pretraga i Filtriranje

#### 2.1. SearchParams.java
Objedinjuje sve parametre pretrage koje korisnik može unijeti.
- **Sadržaj**: Tekstualni upit (`q`), lokacija, raspon cijena, minimalna ocjena, broj kreveta, te parametri za paginaciju (`page`, `size`) i sortiranje.

#### 2.2. UnitFilterDTO.java`
Glavni objekt koji se vraća kao rezultat pretrage. 
- **Sadržaj**: Sadrži sve bitne informacije za prikaz kartice smještaja: naziv, cijenu, prosječnu ocjenu, naslovnu sliku, lokaciju i ključne pogodnosti (WiFi, parking, klima).

---

### 3. Statistika i Specijalizirani Prikazi

#### 3.1. UnitCountDTO.java
Koristi se za prikaz broja smještajnih jedinica po određenoj kategoriji (npr. po gradovima).
- **Polja**: `label` (naziv kategorije), `count` (broj jedinica) i `image` (URL slike kategorije).

#### 3.2. UnitTopRatedDTO.java
Optimiziran za "Highlight" sekcije na web stranici.
- **Polja**: `idUnit`, `unitName`, `price`, `imageUrl` i `rating`. Fokusiran je isključivo na najbolje ocijenjene objekte.

---

### 4. Pomoćni Objekti

#### 4.1. UnitSummaryDTO.java
Skraćena verzija informacija o smještaju.
- **Upotreba**: Koristi se u administrativnim sučeljima ili padajućim izbornicima gdje su potrebni samo osnovni podaci poput ID-a, naziva i tipa smještaja.

---

## Model

Ovaj modul definira strukturu baze podataka pomoću **JPA (Java Persistence API)** entiteta. Modeli su dizajnirani da podrže sustav rezervacija, upravljanje smještajnim jedinicama i korisničke profile.

**Tehnologije**
- **Java Persistence API (JPA)**: Mapiranje Java objekata u relacijske tablice.
- **Lombok**: Korišten za automatsko generiranje getter, setter i konstruktor metoda (`@Data`, `@NoArgsConstructor`).
- **Jackson**: Kontrola JSON serijalizacije radi sprječavanja rekurzije i optimizacije API odgovora.

---

### 1. Korisnici i Uloge

#### 1.1. Person.java
Predstavlja korisnika sustava s definiranim ulogama i lokacijskim podacima.
- **Uloge**: Razlikuje korisnike putem polja `isAdmin`, `isUser` i `isOwner`.
- **Podaci**: Sadrži email (unique), ime, te podatke o državi i gradu.
- **Relacije**: Povezan s rezervacijama putem `OneToMany` veze.

---

### 2. Smještajne Jedinice i Slike

#### 2.1. Unit.java
Središnji entitet koji opisuje smještajni objekt (apartman ili sobu).
- **Hijerarhija**: Podržava "Parent-Child" strukturu (npr. zgrada -> apartman -> soba).
- **Pogodnosti**: Sadrži brojna boolean polja za filtriranje (npr. `seaView`, `hasWifi`, `hasParking`, `hasAirConditioning`).
- **Ocjenjivanje**: Polje `averageRating` se koristi za prikaz srednje ocjene jedinice klijentu.

#### 2.2. UnitImg.java
Model za upravljanje galerijom fotografija smještaja.
- **Poveznica**: Svaka slika sadrži URL i vezana je za roditeljsku jedinicu putem `id_unit` ključa.

---

### 3. Rezervacije i Postavke

#### 3.1. UnitReservation.java
Upravlja procesom zakupa jedinica i povratnim informacijama.
- **Detalji boravka**: Pohranjuje datume (`startDate`, `endDate`), broj gostiju i odabrane dodatne usluge (`selectedAmenities`).
- **Status**: Svaka rezervacija ima definirano stanje (default: "Pending").
- **Recenzije**: Sadrži polja za `rating` i `ratingDate` nakon završenog boravka.

#### 3.2. LocationSettings.java
Služi za pohranu globalnih informacija o lokaciji objekta (adresa i Google Maps URL).
- **Specifičnost**: Koristi fiksni ID (1L) jer je predviđen samo jedan unos u bazi.

---

## Repository

Ovaj modul sadrži definicije repozitorija koji upravljaju komunikacijom između aplikacije i baze podataka koristeći **Spring Data JPA**. Repozitoriji su odgovorni za izvršavanje CRUD operacija te kompleksnih upita nad entitetima.

**Tehnologije**
- **Spring Data JPA**: Omogućuje apstrakciju nad bazom podataka putem sučelja.
- **JPQL & Native SQL**: Korišteni za napredno filtriranje i statističke izračune.
- **EntityGraph**: Korišten za rješavanje *N+1 SELECT* problema i optimizaciju performansi pri dohvaćanju povezanih podataka.

**Ključne Značajke**
- **DTO Projekcije**: Većina upita za pretragu izravno mapira rezultate u DTO objekte (`UnitFilterDTO`, `UnitTopRatedDTO`) unutar same baze radi boljih performansi.
- **Case-Insensitive Pretraga**: Svi tekstualni upiti koriste `LOWER()` funkciju za konzistentne rezultate pretrage bez obzira na velika/mala slova.
- **Transakcijska Sigurnost**: Koristi se `@Transactional` kod ažuriranja rejtinga kako bi se osigurao integritet podataka.

---

### 1. UnitRepo.java
Glavni repozitorij za upravljanje smještajnim jedinicama. Sadrži najkompleksniju logiku pretrage u sustavu.
- **Napredno filtriranje**: Metoda `filterUnitsDTO` koristi masivni JPQL upit koji provjerava dostupnost, kapacitet, cijenu i brojne pogodnosti (Wi-Fi, parking, pogled).
- **Logika dostupnosti**: Upit provjerava preklapanje datuma s postojećim rezervacijama te podržava logiku za jedinice s više soba.
- **Statistika**: Sadrži metode za prebrojavanje slobodnih jedinica prema broju kreveta ili vrsti pogleda.
- **Osvježavanje ocjena**: Sadrži `@Modifying` query koji sinkronizira prosječnu ocjenu (`averageRating`) jedinice na temelju svih završenih rezervacija.

### 2. UnitReservationRepo.java
Upravlja svim podacima vezanim uz rezervacije i termine.
- **Dohvat s grafom**: Koristi `@EntityGraph` kako bi učinkovito učitao jedinice, slike i podatke o osobama u jednom upitu, izbjegavajući `LazyInitializationException`.
- **Provjera preklapanja**: Metode poput `existsOverlapping` i `isUnitOccupied` osiguravaju da se ista jedinica ne može rezervirati dva puta u istom terminu.
- **Zauzeti datumi**: Pruža podatke o zauzetosti za prikaz na kalendaru frontenda.

### 3. PersonRepo.java
Upravlja korisničkim računima i podacima.
- **Autentifikacija**: Sadrži metodu `findByEmail` koja služi kao primarni način identifikacije korisnika pri prijavi.

### 4. UnitImgRepo.java
Specijalizirani repozitorij za upravljanje slikama.
- **Dohvat po jedinici**: Omogućuje brzo listanje svih slika koje pripadaju određenom smještaju pomoću `findByUnitIdUnit`.

### 5. LocationRepo.java
Jednostavno sučelje za upravljanje postavkama lokacije.
- Omogućuje dohvat i ažuriranje globalnih adresa i URL-ova za mape.

---


## Service

Ovaj modul sadrži poslovnu logiku aplikacije. Servisi djeluju kao posrednici između kontrolera i repozitorija, obrađujući podatke, upravljajući datotekama, generirajući dokumente i šaljući obavijesti.

**Tehnologije**
- **Spring Service**: Osnovna anotacija za definiranje servisnog sloja.
- **Apache PDFBox / OpenPDF**: Korišteni za dinamičko generiranje PDF dokumenata.
- **AWS SDK (S3)**: Integracija sa Supabase/S3 pohranom za upravljanje datotekama.
- **Brevo API**: Slanje transakcijskih e-mailova putem REST klijenta.
- **@Async**: Omogućuje asinkrono izvršavanje dugotrajnih radnji (e-mail, PDF) bez blokiranja korisnika.

**Arhitektonska Napomena**
Servisi su dizajnirani da budu "stateless" i koriste `RestTemplate` za vanjske API pozive. Svi procesi koji uključuju vanjske servise (S3, Brevo) imaju ugrađeno logiranje pogrešaka kako bi se olakšao debug na produkcijskom okruženju (npr. Render/Supabase).

---

### 1. Upravljanje Jedinicama i Pretraga

#### 1.1. UnitService.java
Služi kao most prema `UnitRepo` za složeno filtriranje smještaja.
- **Optimizirana pretraga**: Prima opsežne parametre (kapacitet, pogled, cijena, datumi) i poziva optimizirane DTO upite iz baze.
- **Logika pretraživanja**: Osigurava da se pretraga vrši samo nad glavnim jedinicama (gdje je `parentUnit` null) kako bi se izbjeglo duplanje soba u rezultatima.

---

### 2. Upravljanje Datotekama i Cloud Pohrana

#### 2.1. FileService.java
Centralno mjesto za rad sa S3/Supabase pohranom.
- **Upload i Brisanje**: Omogućuje prijenos (`putObject`) i uklanjanje datoteka s clouda.
- **Manipulacija**: Sadrži logiku za premještanje datoteka (`moveFile`) i listanje sadržaja foldera.

#### 2.2. FileCleanupService.java
Automatski servis za održavanje integriteta pohrane.
- **Startup Cleanup**: Prilikom pokretanja aplikacije, u zasebnoj dretvi provjerava cloud pohranu i briše datoteke onih jedinica koje više ne postoje u bazi podataka.

---

### 3. Dokumentacija i Komunikacija

#### 3.1. PdfService.java
Generira službene potvrde o rezervaciji u PDF formatu.
- **Struktura dokumenta**: Automatski kreira zaglavlja, popise odabranih pogodnosti i financijski pregled (izračun ukupne cijene na temelju noćenja).
- **Dinamički podaci**: Koristi `LocationSettings` za ispis adrese i kontakt podataka na dnu dokumenta.

#### 3.2. EmailService.java
Upravlja slanjem obavijesti korisnicima putem Brevo API-ja.
- **Potvrde rezervacija**: Šalje e-mailove s priloženim PDF dokumentom nakon primitka upita.
- **Asinkronost**: Koristi `@Async` kako slanje e-maila ne bi usporilo proces same rezervacije na sučelju.
- **Fleksibilnost**: Podržava slanje HTML sadržaja i različite statuse (Confirmed, Rejected).

---



## Garbage Collection (Cloud Edition)

**Startup Sync**: `onStartupCleanup` je sigurnosni mehanizam. Ako server padne usred brisanja neke jedinice, ovaj servis će pri ponovnom pokretanju otkriti nesklad između baze i Clouda te dovršiti brisanje, sprječavajući nakupljanje nepotrebnih troškova pohrane.

---