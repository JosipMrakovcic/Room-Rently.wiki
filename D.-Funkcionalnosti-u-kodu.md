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

**Izvoz**

```js
export default Featured;
```

**Sažetak**

`Featured` komponenta omogućuje jednostavan i dinamičan prikaz istaknutih tipova pogleda te služi kao ulazna točka za filtrirano pretraživanje smještajnih jedinica.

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

**Navigacija**

Klikom na karticu:

* Navigira se na `/hotels/{idUnit}`
* Scroll se vraća na vrh stranice

**Sažetak**

`Featuredproperties` komponenta omogućuje isticanje najbolje ocijenjenih smještajnih jedinica, poboljšava korisničko iskustvo kroz loading stanja i fallbacke te služi kao brza poveznica prema detaljima pojedine jedinice.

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

**Sažetak**

`Header` komponenta predstavlja centralno mjesto za pretragu smještaja u aplikaciji, kombinirajući validaciju, dobar UX i jasno strukturiran unos podataka za filtriranje rezultata.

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
# Navbar komponenta – sažeta dokumentacija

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

**Modal za lokaciju korisnika**

Ako korisnik nema definiranu državu ili grad, automatski se prikazuje modal za unos lokacije.

Modal omogućuje:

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

**Sažetak**

`Navbar` komponenta centralizira autentikaciju, navigaciju i inicijalnu konfiguraciju korisničkog profila te osigurava da aplikacija uvijek raspolaže osnovnim podacima potrebnim za personalizirano korisničko iskustvo.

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

**Paginacija**

Rezervacije su podijeljene na stranice radi bolje preglednosti. Broj stavki po stranici je fiksan, a navigacija je dostupna samo ako postoji više stranica.

**Popup potvrde**

Sve osjetljive radnje nad rezervacijama zahtijevaju dodatnu potvrdu kroz popup dijalog kako bi se spriječile nenamjerne promjene.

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

**Namjena**

Komponenta služi kao vizualni i funkcionalni ulaz u pretragu smještaja, s fokusom na jednostavnost korištenja i preglednost.

---

## Reserve modal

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
- `unit`: objekt koji sadrži podatke o smještajnoj jedinici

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
## searchitem

# Searchitem komponenta – sažeta dokumentacija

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

**Sažetak**

`Searchitem` komponenta osigurava robustan i vizualno atraktivan prikaz rezultata pretrage, pametno upravljajući nedostajućim podacima i pružajući korisniku sve relevantne informacije o smještaju na jednom mjestu.

---

## userreservations

Inteligentno sortiranje: Rezervacije nisu poredane nasumično. Sustav prvo odvaja otkazane (Cancelled) rezervacije i šalje ih na dno liste, dok aktivne rezervacije sortira kronološki (najbliži datumi dolaska su na vrhu).

Vremenski ograničeno ocjenjivanje: Funkcija canUserRate provodi strogu poslovnu logiku: gumb za ocjenjivanje (1–10) pojavljuje se samo ako je status "Completed" i ako nije prošlo više od 3 dana od datuma odlaska.

Upravljanje stanjima (Modali): Komponenta koristi ugrađene modale za potvrdu otkazivanja, sprječavajući slučajne klikove koji bi mogli rezultirati gubitkom rezervacije.

---

## Rental units 

Upravljanje ulogama (Role Management): Administrator može promijeniti ulogu bilo kojeg korisnika (User, Owner, Admin) putem select izbornika. Sustav ima ugrađenu zaštitu koja onemogućuje administratoru da obriše samog sebe ili promijeni vlastitu ulogu, čime se sprječava gubitak pristupa panelu.

Globalna lokacija objekta: Poseban dio panela omogućuje postavljanje adrese cijelog objekta. Ova adresa se koristi kao fallback u Searchitem komponenti ako pojedinačna jedinica nema definiranu lokaciju. Ugrađen je i Google Maps iframe za vizualnu potvrdu adrese.

Perzistencija stanja (Sidebar): Korištenjem localStorage, aplikacija pamti koji je tab (units ili users) bio otvoren, pa čak i nakon osvježavanja stranice administrator ostaje na istom mjestu.

---

## Form

Hibridno upravljanje slikama: Komponenta istovremeno upravlja slikama koje su već na serveru (imaju id) i novim datotekama koje korisnik tek učitava (imaju blob: URL-ove).

"Cover Photo" logika: Korisnik može kliknuti na bilo koju sliku u pretpregledu kako bi je postavio kao naslovnu. Komponenta prati coverIndex i prilikom slanja osigurava da backend točno zna koja slika predstavlja glavni vizual jedinice.

Pametno brisanje: Slike označene za uklanjanje dodaju se u imagesToDelete niz. Tek nakon uspješnog slanja cijele forme, šalju se pojedinačni DELETE zahtjevi za svaku od tih slika, čime se izbjegava slučajno brisanje podataka.

Dinamički tipovi jedinica: Forma se prilagođava ovisno o tome je li odabran "Apartment" (prikazuje broj soba unutar jedinice) ili "Room" (prikazuje broj identičnih jedinica dostupnih za najam).

---

## Home

Resetiranje stanja pretrage: Unutar useEffect kuke (hook), komponenta koristi sessionStorage.removeItem("lastSearch"). Ovo je pametan potez jer osigurava da se prethodni parametri pretrage (datumi, broj osoba) obrišu svaki put kada se korisnik vrati na početnu stranicu, omogućujući mu "svježi" početak.

Modularni dizajn: Umjesto pisanja svog koda na jednom mjestu, stranica koristi specijalizirane komponente. To olakšava održavanje i omogućuje da se npr. Navbar ili Maillist koriste i na drugim stranicama.

Hijerarhija sadržaja: Stranica prati standardni marketinški lijevak za turističke web stranice:

Header: Obično sadrži tražilicu.

Featured: Istaknute destinacije ili ponude.

Propertylist: Kategorizacija (ovdje po kapacitetu).

Featuredproperties: Najbolje ocijenjeni smještaji.

---

## Hotel

ni "lightbox" preglednik slika. Posebna pažnja posvećena je logici učitavanja: sustav prepoznaje jesu li slike pohranjene na vanjskom servisu (poput AWS S3) ili su relativni putovi na lokalnom serveru, osiguravajući da se svaki vizual ispravno renderira.

Vizualni sustav pogodnosti (Amenities): Umjesto običnog popisa teksta, koristi se sustav "tagova" s ikonama (✅, 🚪, 👥). To omogućuje korisniku da u par sekundi skenira što smještaj nudi (WiFi, Parking, Klima).

Dinamička lokacija (Google Maps): Stranica integrira interaktivnu kartu. Ako jedinica nema specifično definiranu lokaciju, sustav automatski povlači "globalnu adresu" objekta (npr. glavnu adresu hotela/zgrade), osiguravajući da karta nikada ne ostane prazna.

Modularni proces rezervacije: Gumb "Reserve or Book Now!" otvara ReserveModal. Ovakav pristup omogućuje korisniku da započne proces rezervacije bez napuštanja stranice, što značajno povećava stopu konverzije.

---

## List

Slojevitost podataka (State Management): Komponenta pametno kombinira tri izvora podataka pri učitavanju:

sessionStorage (savedSearch): Omogućuje da se filteri zadrže čak i ako korisnik osvježi stranicu ili se vrati s detaljnog prikaza hotela.

location.state: Prima podatke poslane izravno s Header tražilice na početnoj stranici.

Defaultne vrijednosti: Osiguravaju da aplikacija radi čak i ako korisnik dođe izravno na /list URL.

Dinamički sustav filtriranja: Za razliku od jednostavnih tražilica, ovdje se koristi axios.get s opsežnim params objektom. To znači da se filtriranje događa na backendu (bazi podataka), što je znatno brže i skalabilnije od filtriranja tisuća rezultata unutar samog Reacta.

Interaktivni kalendar (react-date-range): Koristi se za odabir termina, a uključena je i validacija koja spriječava pretragu ako je datum odlaska prije datuma dolaska (pomoću differenceInCalendarDays).

---

## Landingscreen

Jednostavna navigacija: Koristi useNavigate kuku iz react-router-dom biblioteke. Funkcija Mapsmain preusmjerava korisnika na rutu /main, što je u vašem slučaju početna stranica s tražilicom.

Strateški marketing: Naslov (h1) sadrži "Value Proposition" – jasno objašnjava što korisnik dobiva: od malih soba do modernih apartmana, uz naglasak na jednostavnost pretraživanja.

---

# Backend sažetak

## Sigurnosna konfiguracija (SecurityConfig)

### Glavne rute (API Security Policy):

### Javne rute (Dostupne svim posjetiteljima):
Rute koje omogućuju osnovno pregledavanje sadržaja, pretragu i rad kalendara bez potrebe za prijavom:

* **/unit/all**, **/unit/filter**, **/unit/top-rated**: Osnovno dohvaćanje i filtriranje smještajnih jedinica.
* **/unit/{id}**: Detaljni prikaz specifične jedinice (korištenjem regex validacije za ID).
* **/unit/counts-by-beds**, **/unit/counts-by-view**, **/unit/summary**: Rute za statistiku i prikaz kategorija na početnoj stranici.
* **/unitReservation/occupied-dates/**: Ključna ruta za kalendar koja omogućuje prikaz zauzetosti.
* **/api/location**: Javni pristup općim informacijama o lokaciji objekta (GET metoda).

### Korisničke rute (Zahtijevaju validan JWT / Login)
Rute namijenjene prijavljenim gostima za interakciju sa sustavom rezervacija:

* **/addPerson**, **/me**, **/updateCountry**: Inicijalna registracija nakon Google prijave i upravljanje profilom korisnika.
* **/unitReservation/add**: Slanje zahtjeva za novu rezervaciju.
* **/unitReservation/my-reservations**: Pregled povijesti i trenutno aktivnih rezervacija korisnika.
* **/unitReservation/cancel/** & **/unitReservation/rate/**: Akcije otkazivanja i ocjenjivanja vlastitih rezervacija.

### Administrativne i Vlasničke rute (Login + RBAC kontrola)
Iako su zaštićene osnovnom autentifikacijom, ove rute u kontrolerima provjeravaju uloge (Admin/Owner):

* **/unit/add**, **/unit/update/**: Upravljanje (dodavanje i uređivanje) smještajnim jedinicama i njihovim opisima.
* **/unitImg/**: Potpuna kontrola nad multimedijom (upload novih i brisanje postojećih slika).
* **/allPersons**, **/deletePerson/**, **/updateRole/**: Administracija korisnika, brisanje računa i dodjeljivanje prava pristupa.
* **/unitReservation/all**: Centralni pregled svih rezervacija u sustavu za vlasnike i administratore.
* **/unitReservation/update-status/**: Poslovna logika za potvrđivanje (Confirm), odbijanje (Reject) ili zatvaranje rezervacija.

---

## Objašnjenja Security komponenti

## SecurityFilterChain (Centralna zaštita)

**Izolacija resursa**: Koristi `requestMatchers` za precizno definiranje tko može pristupiti kojem dijelu sustava. Ovo osigurava da kritične funkcije, poput promjene uloga ili brisanja jedinica, budu nedostupne običnim posjetiteljima.

**Stateless arhitektura**: Sustav je konfiguriran kao `.oauth2ResourceServer`. Umjesto klasičnih sesija u memoriji, backend validira svaki dolazni zahtjev putem JWT tokena, što omogućuje veću sigurnost i lakše skaliranje aplikacije.

**Regex validacija rute**: Putanja `/unit/{id:[0-9]+}` koristi regularne izraze kako bi osigurala da se API poziva isključivo s brojčanim identifikatorima, čime se automatski odbacuju neispravni upiti već na razini sigurnosnog filtra.

## CORS Configuration (Cross-Origin Resource Sharing)

**Dinamička sigurnost podrijetla**: Backend strogo kontrolira pristup i dopušta komunikaciju isključivo s adrese definirane u `${frontend.url}` varijabli, sprječavajući zahtjeve s neovlaštenih domena.

**Sanitizacija URL-a**: Implementirana je logika `replaceAll("/$", "")` koja automatski čisti URL od kose crte na kraju. Ovo sprječava česte pogreške u konfiguraciji zbog kojih preglednici blokiraju "cross-origin" zahtjeve.

**Optimizacija performansi (MaxAge)**: Postavljanjem `setMaxAge(3600L)`, preglednik sprema dopuštenja (preflight odgovore) na jedan sat. To ubrzava rad frontenda jer se smanjuje broj ponovljenih provjera sigurnosnih polica pri svakom kliku.

## OAuth2 & JWT Integracija

**Google OAuth kompatibilnost**: Integracija s `jwt(Customizer.withDefaults())` omogućuje backendu da automatski prepozna, dekodira i validira tokene koje korisnik dobije nakon prijave putem Google-a na frontend aplikaciji.

**Defaultna zaštita (AnyRequest)**: Svaka ruta koja nije izričito navedena u javnoj sekciji automatski se postavlja u `authenticated()` mod, primjenjujući sigurnosni princip "Zero Trust" – sve je zaključano dok se ne dokaže identitet.

## CSRF (Cross-Site Request Forgery)

**Onemogućavanje zaštite**: CSRF zaštita je isključena (`csrf.disable()`) jer se aplikacija oslanja na JWT tokene u `Authorization` headeru. Budući da se autentifikacija ne vrši putem automatskih kolačića (cookies) preglednika, rizik od CSRF napada je eliminiran samim dizajnom komunikacije.

---
---

## Kontroleri poslovne logike

Ovaj dio sustava upravlja komunikacijom između frontenda i baze podataka, provodi sigurnosne provjere te izvršava kompleksne poslovne procese poput obrade slika i automatizacije rezervacija.

### Glavne rute :

### Javne rute (Dostupne svim posjetiteljima):
* **/unit/all**, **/unit/filter**, **/unit/summary**: Pregledavanje i napredna pretraga smještaja.
* **/unit/top-rated**, **/unit/counts-by-beds/view**: Statistike za početnu stranicu.
* **/unitReservation/occupied-dates/{unitId}**: Provjera dostupnosti (kalendar).
* **/api/location (GET)**: Dohvaćanje službene adrese objekta.

### Korisničke rute (Za prijavljene goste):
* **/addPerson**, **/me**, **/updateCountry**: Upravljanje korisničkim profilom i registracija.
* **/unitReservation/add**: Slanje zahtjeva za rezervaciju (Inquiry).
* **/unitReservation/my-reservations**: Pregled vlastitih putovanja.
* **/unitReservation/cancel/{id}** & **/rate/{id}**: Otkazivanje i ocjenjivanje završenih boravaka.

### Administrativne rute (Admin / Owner privilegije):
* **/unit/add** & **/unit/update/{id}**: Kreiranje i kompleksna sinkronizacija apartmana/soba.
* **/unitImg/upload**, **/delete**, **/set-cover**: Upravljanje galerijama i Cloud pohranom.
* **/unitImg/delete-full/{id}**: Potpuno uklanjanje objekta i pripadajućih rezervacija.
* **/unitReservation/all**: Centralni pregled poslovanja za vlasnike.
* **/unitReservation/update-status/{id}**: Odobravanje ili odbijanje zahtjeva gostiju.
* **/allPersons**, **/deletePerson**, **/updateRole**: Upravljanje korisničkim pravima.

---

## Objašnjenja komponenti Backenda

## UnitController & UnitImgController (Upravljanje objektima)

**Hibridna struktura (Apartman vs. Soba)**: Sustav prepoznaje razliku u tipu smještaja. Ako se dodaje "Soba" s više jedinica, backend automatski generira pod-entitete (npr. "Soba 01", "Soba 02"). Prilikom ažuriranja (`update`), sustav inteligentno provjerava buduće rezervacije prije nego dopusti smanjenje broja soba.



**Cloud Storage & Media Management**: Slike se ne spremaju na server, već na S3 Cloud. 
* **Folder Logic**: Slike su strogo odvojene u `/cover/` i `/other/` foldere. 
* **Atomic Updates**: Promjena naslovne slike (`set-cover`) fizički premješta datoteku na Cloudu i istovremeno ažurira bazu, osiguravajući da frontend uvijek povlači ispravan URL.
* **Full Cleanup**: Brisanje objekta (`delete-full`) pokreće lančanu reakciju: brišu se podaci iz baze, brišu se sve slike s Clouda i šalju se email obavijesti gostima čije su rezervacije otkazane.

## UnitReservationController (Booking Engine)

**Algoritam slobodnih soba**: Prilikom rezervacije, sustav ne traži samo "postoji li smještaj", već aktivno traži prvu slobodnu pod-jedinicu koja nema preklapanje datuma (`datesOverlap`). Koristi se sortiranje po ID-u kako bi se osigurala konzistentna dodjela soba.

**Logika zauzetosti (Occupied Dates)**: 
Backend izračunava zauzetost u realnom vremenu:
1. Mapira sve rezervacije po danima u `HashMap`.
2. Uspoređuje broj rezervacija s ukupnim kapacitetom objekta.
3. Tek kada su *sve* sobe istog tipa zauzete, taj dan se šalje frontendu kao blokiran.

**Automatizacija ocjena**: Metoda `rate` vrši strogu validaciju (korisnik mora biti vlasnik rezervacije, status mora biti `Completed`). Nakon uspješnog ocjenjivanja, pokreće se nativni SQL upit koji trenutno osvježava prosječnu ocjenu cijelog objekta.

## PersonController & Security Logic

**Google OAuth Sinkronizacija**: Prilikom prve prijave, `/addPerson` izvlači email i ime iz JWT-a. Implementiran je **First User Admin** sustav – prvi korisnik u bazi automatski postaje administrator, dok svi ostali dobivaju `User` ulogu.

**Location Guard**: Putem `LocationController`-a i `updateCountry` metode, sustav osigurava integritet podataka. Globalna adresa objekta je fiksirana na `ID 1`, što olakšava frontendu dohvaćanje podataka bez pretraživanja cijele tablice.

## ReservationTask (Background Workers)

**Cron Automatizacija**: Sustav svaku ponoć pokreće `autoCloseReservations`. 
* Pronalazi sve potvrđene rezervacije kojima je prošao datum odlaska.
* Automatski postavlja status na `Completed`.
* Ovime se omogućuje korisnicima da daju recenzije bez ručne intervencije vlasnika, čime se održava dinamika platforme.

---
---

## DTO sloj (Data Transfer Objects)

DTO komponente služe kao lagani omotači za podatke koji se šalju između frontenda i backenda. Njihova glavna svrha je optimizacija prometa (slanje samo potrebnih polja) i sigurnost (skrivanje internih struktura baze podataka).

### Glavne strukture :

### Rezervacijski i kalendarski DTO-ovi:
* **OccupiedDateDTO**: Koristi se za slanje zauzetih termina frontendu. Šalje se kao par `startDate` i `endDate`, što omogućuje React kalendaru da vizualno blokira cijele raspone datuma.
* **ReservationRequest**: Objekt koji prima podatke s "Reserve" modala. Sadrži sve potrebne informacije za kreiranje rezervacije, uključujući listu pogodnosti (`amenities`) koje je korisnik odabrao (npr. doručak, parking).

### Pretraga i filtriranje:
* **SearchParams**: Kompleksni objekt koji objedinjuje sve moguće parametre pretrage (datume, kapacitet, cijene, sortiranje i paginaciju). Omogućuje čišći kod u kontroleru jer ne zahtijeva desetke pojedinačnih `@RequestParam` deklaracija.
* **UnitFilterDTO**: Specifično dizajniran za listu rezultata pretrage (`/hotels`). Sadrži ključne informacije poput naslovne slike, prosječne ocjene i osnovnih pogodnosti, čime se izbjegava učitavanje teških povezanih objekata iz baze.

### Statistika i prikaz:
* **UnitCountDTO**: Koristi Java `record` (za nepromjenjivost i brzinu). Služi za prikaz kategorija na početnoj stranici (npr. "Sea view: 5 units"), noseći labelu, broj jedinica i URL reprezentativne slike.
* **UnitTopRatedDTO**: Optimizirani record za "Featured" sekciju. Prenosi samo 5 ključnih polja (ID, ime, cijena, slika, ocjena) za najbrže moguće renderiranje najbolje ocijenjenih objekata.
* **UnitSummaryDTO**: Najlakši DTO u sustavu. Sadrži samo osnovnu identifikaciju i tip jedinice, a koristi se za brze "dropdown" izbornike ili administrativne liste gdje detaljni opisi nisu potrebni.

---

## Objašnjenja komponenti Backenda

## Arhitektonska optimizacija

**Smanjenje mrežnog opterećenja**: Umjesto slanja cijelog `Unit` modela (koji sadrži dugačke opise, liste svih slika i sve povijesne rezervacije), DTO-ovi poput `UnitSummaryDTO` smanjuju veličinu JSON odgovora i do 90%. To je ključno za brzi odziv aplikacije na mobilnim mrežama.

**Korištenje Java Record-a**: Za objekte poput `UnitCountDTO` i `UnitTopRatedDTO` korišten je moderni Java `record` tip. Zapisi su po dizajnu nepromjenjivi (`immutable`), što ih čini savršenim za "read-only" operacije prikaza statistika i najbolje ocijenjenih jedinica.



## Integracija s Frontend logikom

**Mapiranje na UI komponente**: 
* Polja u `UnitFilterDTO` (npr. `hasWifi`, `hasParking`) izravno odgovaraju ikonama koje se prikazuju na karticama smještaja u rezultatima pretrage. 
* `numRooms` i `numBeds` su dodani u ovaj DTO kako bi frontend mogao odmah prikazati specifikacije bez dodatnog API poziva.

**Fleksibilnost pretrage**: `SearchParams` podržava napredne značajke poput paginacije (`page`, `size`) i sortiranja (`sort`, `order`), što omogućuje frontendu da implementira "Beskonačni scroll" ili sortiranje po cijeni bez promjene backend logike.

## Sigurnost i validacija

**Enkapsulacija logike**: `ReservationRequest` prima listu stringova za pogodnosti, koju backend kasnije u kontroleru spaja (`String.join`) i sprema u bazu. Ovakav pristup odvaja način na koji frontend šalje podatke (kao niz) od načina na koji ih baza pohranjuje (kao tekstualni niz).

**Dosljednost imenovanja**: Iako Java koristi standardno imenovanje (npr. `isApartment`), DTO-ovi su prilagođeni (`apartment`) kako bi serijalizacija u JSON bila što prirodnija za JavaScript i React na frontendu, izbjegavajući potencijalne probleme s "is" prefiksima u nekim JSON parserima.

---
---

## Modeli podataka (Database Entities)

Modeli predstavljaju srce aplikacije i preslikavaju se izravno u tablice baze podataka putem Hibernate-a (ORM). Oni definiraju strukturu informacija, od korisničkih profila do kompleksnih veza između smještajnih jedinica i njihovih slika.

### Glavne entitetske grupe :

### Smještaj i mediji (Unit & UnitImg):
* **Unit (Smještaj)**: Centralni entitet s preko 20 polja. Podržava rekurzivnu vezu (Self-reference) preko `parent_unit_id`, što omogućuje hijerarhiju gdje jedan "Hotel" može imati više "Soba". Sadrži sve tehničke specifikacije (pogled na more, WiFi, klima) i prosječnu ocjenu koja se sinkronizira s recenzijama.
* **UnitImg (Galerija)**: Povezan s jedinicom putem `ManyToOne` veze. Pohranjuje URL-ove slika s Clouda, osiguravajući da podaci o medijima budu odvojeni od same logike smještaja radi boljih performansi.

### Korisnici i Sigurnost (Person):
* **Person (Korisnik)**: Definira uloge putem tri Boolean zastavice (`is_admin`, `is_user`, `is_owner`). Koristi `@JsonProperty` kako bi se osiguralo da JSON ključevi na frontendu budu u snake_case formatu, dok su u Javi camelCase. Čuva podatke o lokaciji korisnika (`country`, `city`) potrebne za zakonsku evidenciju gostiju.

### Poslovanje i Rezervacije (UnitReservation):
* **UnitReservation (Rezervacija)**: Ključni transakcijski model. Povezuje osobu (`Person`) i smještaj (`Unit`). Sadrži statuse (`Pending`, `Confirmed`, `Cancelled`, `Completed`), detalje o broju gostiju, odabrane dodatne usluge (`selectedAmenities`) te sustav za naknadno ocjenjivanje boravka.

### Konfiguracija (LocationSettings):
* **LocationSettings**: Singleton tablica (uvijek `id = 1L`). Čuva globalne kontakt podatke objekta i Google Maps URL koji se koristi kao fallback na cijeloj platformi.

---

## Objašnjenja komponenti Backenda

## Relacijska logika i Integritet

**Self-Referencing Relationship**: Model `Unit` koristi polje `parentUnit` i listu `listOfRooms`. Ova struktura omogućuje da sustav tretira "Apartman" kao samostalnu jedinicu, dok "Hotel" tretira kao roditelja koji u sebi sadrži više identičnih ili različitih soba. Koristi se `@OrderBy("unitName ASC")` kako bi sobe uvijek bile prikazane kronološki (Soba 01, 02...).



**Lazy Loading & JSON kružne reference**: 
* Kako bi se spriječilo beskonačno ponavljanje podataka u JSON-u (npr. Unit vuče slike, slika vuče Unit natrag), korišteni su `@JsonManagedReference` i `@JsonBackReference`.
* Korištenje `FetchType.LAZY` osigurava da baza ne povlači teške podatke (poput cijele povijesti rezervacija) osim ako to programski kod izričito ne zatraži, što drastično ubrzava odziv API-ja.

## Napredne značajke modela

**Dinamički Rating sustav**: Unutar `Unit` modela nalazi se polje `averageRating`, ali i metoda `@JsonProperty("rating")`. Ova metoda pri serijalizaciji automatski zaokružuje ocjenu na jednu decimalu (npr. s 9.222 na 9.2), osiguravajući čist prikaz na frontendu bez potrebe za dodatnim formatiranjem u Reactu.

**Hibernate Proxy Guard**: Dodavanjem `@JsonIgnoreProperties({"hibernateLazyInitializer", "handler"})`, modeli su osigurani od čestih grešaka pri serijalizaciji proxy objekata koje Hibernate koristi za "lijeno" učitavanje podataka iz baze.

## Poslovna pravila u bazi

**Orphan Removal**: Kod veza sa slikama i rezervacijama postavljen je `orphanRemoval = true`. To znači da ako admin ukloni sliku iz liste unutar koda, Hibernate će je automatski obrisati i iz tablice u bazi podataka, održavajući bazu čistom od nepotrebnih podataka.

**Custom Column Definitions**: Polja poput `mainDescContent` ili `selectedAmenities` koriste `columnDefinition = "text"`. To omogućuje spremanje dugačkih tekstova i opisa koji nadilaze standardno ograničenje od 255 znakova koje nudi obični `String` tip u bazama podataka.

---
---

## Repozitorij sloj (Data Access Layer)

Repozitoriji su "mozak" baze podataka. Ovdje se definiraju kompleksni SQL i JPQL upiti koji omogućuju da sustav bude brz i efikasan, čak i kod zahtjevnih operacija poput filtriranja dostupnosti po datumima.

### Glavne funkcionalnosti :

### UnitRepo (Napredno filtriranje i statistika):
* **filterUnitsDTO**: Najkompleksniji upit u sustavu. On u jednom koraku provjerava desetke parametara (cijena, oprema, broj kreveta) i istovremeno provjerava dostupnost. Upit je inteligentan: ako je objekt "Hotel", on provjerava postoji li *bilo koja* slobodna soba unutar njega za odabrane datume.
* **Rating Engine**: Sadrži `refreshUnitRating`, nativni SQL upit koji automatski preračunava prosjek ocjena uzimajući u obzir sve recenzije za roditeljsku jedinicu i sve njezine pod-sobe.
* **Dynamic Content**: Upiti poput `findFirstImageUrlByBeds` automatski pronalaze najljepšu sliku (iz najbolje ocijenjenog apartmana) za određenu kategoriju na početnoj stranici.

### UnitReservationRepo (Upravljanje zauzetošću):
* **existsByUnitAndDatesOverlap**: Ključna provjera koja sprječava dvostruke rezervacije (Double Booking) uspoređujući vremenske raspon raspone u bazi.
* **EntityGraph optimizacija**: Koristi `@EntityGraph` kako bi u jednom pozivu bazi dohvatio rezervaciju, osobu, smještaj i slike. Bez ovoga, sustav bi slao stotine malih upita (tzv. N+1 problem), što bi usporilo aplikaciju.
* **Occupied Dates Lookup**: Dohvaća sve relevantne rezervacije za specifičan objekt kako bi React kalendar mogao ispravno prikazati sive (zauzete) dane.

### PersonRepo & UnitImgRepo:
* **findByEmail**: Brzo dohvaćanje korisnika iz Google tokena.
* **findByUnitIdUnit**: Dohvaćanje cijele galerije slika za specifičan apartman.

---

## Objašnjenja komponenti Backenda

## Optimizacija performansi (Query Level)

**DTO Projection**: Umjesto da upiti vraćaju teške entitete, upiti u `UnitRepo` koriste `SELECT new UnitFilterDTO(...)`. To znači da baza direktno konstruira lagane objekte, prenoseći samo nužne bajtove (npr. samo URL prve slike umjesto cijele liste slika).



**Subquery Logic**: Unutar `filterUnitsDTO` koristi se podupit (`SELECT img.url ... LIMIT 1`) za dohvaćanje naslovne slike. Ovo eliminira potrebu da frontend radi naknadne pozive za svaku karticu apartmana u rezultatima pretrage.

## Logika dostupnosti (Availability Logic)

**Double-Booking Zaštita**: Upit za preklapanje datuma koristi logiku `(r.startDate < :endDate AND r.endDate > :startDate)`. Ovo je matematički najsigurniji način za provjeru preklapanja dva vremenska intervala, osiguravajući da gost ne može rezervirati sobu koja se čisti ili je već zauzeta.

**Hijerarhijska provjera**: Za objekte koji imaju sobe, sustav ne provjerava roditelja, već koristi `EXISTS` upit nad djecom (`listOfRooms`). Ako barem jedna soba istog tipa nema rezervaciju u tom periodu, cijeli objekt se prikazuje kao "Dostupan".

## Integritet i automatizacija

**Native SQL za statistiku**: Upit `refreshUnitRating` je napisan u nativnom SQL-u (`nativeQuery = true`) jer mora raditi s agregacijskim funkcijama (`AVG`, `COALESCE`) i `DOUBLE PRECISION` tipovima podataka, što osigurava maksimalnu preciznost ocjena od 1.0 do 10.0.

**Transactional Safety**: Sve operacije koje mijenjaju podatke (poput `refreshUnitRating`) označene su s `@Modifying` i `@Transactional`, što garantira da će baza ostati u konzistentnom stanju čak i ako dođe do prekida u mreži tijekom izvođenja upita.

---
---

## Servisni sloj (Business Logic & External Integrations)

Servisi izoliraju kompleksnu logiku i vanjske integracije (S3, Brevo API, PDF generiranje) od ostatka aplikacije, osiguravajući stabilnost i asinkrono izvršavanje zadataka.

### Glavne komponente :

### EmailService (Komunikacijski centar):
* **Brevo API integracija**: Sustav više ne koristi zastarjeli SMTP, već komunicira putem modernog REST API-ja s Brevo servisom. 
* **Asinkrono slanje (@Async)**: Slanje e-maila može potrajati nekoliko sekundi. Zahvaljujući `@Async` anotaciji, korisnik na frontendu dobiva odgovor trenutno, dok se e-mail šalje u pozadinskoj dretvi.
* **Dinamički HTML**: Automatski generira profesionalne e-mailove s detaljima rezervacije, statusom i brendiranim dizajnom.

### PdfService (Službena dokumentacija):
* **iText/OpenPDF generiranje**: Kreira službene potvrde rezervacije u PDF formatu. 
* **Automatski izračun**: Samostalno računa broj noćenja (`ChronoUnit.DAYS`) i ukupnu cijenu na temelju podataka iz baze, uključujući popis svih odabranih pogodnosti.

### FileService & FileCleanupService (Cloud Storage):
* **Supabase S3 integracija**: Upravlja uploadom, brisanjem i premještanjem slika. Koristi napredni SSL debugging i TLS protokole za sigurnu komunikaciju.
* **Smart Folder Cleanup**: `FileCleanupService` se pokreće 10 sekundi nakon starta aplikacije i provjerava konzistentnost. Ako na Cloudu postoji folder za jedinicu koja je obrisana iz baze, servis automatski čisti sav "otpad" s Clouda.

### UnitService (Poslovna logika pretrage):
* **Bridge komponenta**: Služi kao most između kontrolera i kompleksnih SQL upita u repozitoriju, osiguravajući da su svi ulazni parametri (poput cijena i datuma) ispravno formatirani prije slanja bazi podataka.

---

## Objašnjenja komponenti Backenda

## Arhitektura asinkronih procesa

**Korisničko iskustvo bez čekanja**: Kada gost klikne "Reserve", backend istovremeno sprema podatke u bazu, pokreće generiranje PDF-a i inicira slanje e-maila. Korištenjem `@Async`, korisnik vidi poruku "Uspješno" dok se teški procesi još vrte u pozadini.



## Upravljanje datotekama i sigurnost

**S3 Copy-and-Delete Pattern**: Prilikom promjene naslovne slike, `FileService` koristi `moveFile` logiku. S3 ne poznaje klasični "Rename", pa servis prvo kopira datoteku na novu lokaciju (`/cover/`), a zatim briše staru, čime se simulira premještanje bez gubitka podataka.

**SSL Truststore Debugging**: U `FileService` je implementiran robusni sustav za provjeru certifikata (`javax.net.ssl.trustStore`). Ovo je ključno za rad na cloud platformama poput Rendera ili Railwaya, gdje sustav mora potvrditi SSL certifikate Supabase API-ja.

## Generiranje dokumenata u realnom vremenu

**Financijski integritet**: `PdfService` ne koristi podatke koje šalje korisnik, već podatke izvlači izravno iz baze (preko `UnitReservation` entiteta) u trenutku generiranja. To sprječava bilo kakve pokušaje manipulacije cijenom na PDF potvrdi.

**Resursna efikasnost**: Svaki PDF se generira u memoriji (`ByteArrayOutputStream`) i šalje kao Base64 string kroz API, što znači da se na disku servera nikada ne spremaju privremene datoteke, čime se štedi prostor i povećava privatnost korisnika.



## Garbage Collection (Cloud Edition)

**Startup Sync**: `onStartupCleanup` je sigurnosni mehanizam. Ako server padne usred brisanja neke jedinice, ovaj servis će pri ponovnom pokretanju otkriti nesklad između baze i Clouda te dovršiti brisanje, sprječavajući nakupljanje nepotrebnih troškova pohrane.

---