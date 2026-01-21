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

# Featured komponenta – sažeta dokumentacija

### Opis

`Featured` je React funkcionalna komponenta koja prikazuje istaknute kategorije smještajnih jedinica prema **tipu pogleda** (Sea, Village, Lake). Podaci (broj jedinica i slike) dohvaćaju se s backend API-ja, a klik na kategoriju vodi na stranicu s hotelima uz primjenu odgovarajućeg filtera.

### Tehnologije

* React (`useState`, `useEffect`)
* React Router DOM (`useNavigate`)
* Axios
* CSS (`featured.css`)

### Konfiguracija

Komponenta koristi varijablu okruženja:

```env
REACT_APP_API_URL=<backend_api_url>
```

### Dohvat podataka

Prilikom učitavanja komponente šalje se `GET` zahtjev na:

```
GET /unit/counts-by-view
```

Rezultat se sprema u stanje `viewData` i koristi za prikaz broja jedinica i slika po tipu pogleda.

### Navigacija i filtriranje

Klik na pojedinu kategoriju:

* Navigira na `/hotels`
* Prosljeđuje filter prema pogledu (npr. `seaView: true`)
* Resetira scroll na vrh stranice

### Kategorije pogleda

Kategorije su definirane statički i povezane s backend podacima preko `label` vrijednosti:

* Sea view (`sea`)
* Village view (`village`)
* Lake view (`lake`)

Ako API ne vrati sliku ili dođe do greške, koristi se **default slika**.

### Izvoz

```js
export default Featured;
```

### Sažetak

`Featured` komponenta omogućuje jednostavan i dinamičan prikaz istaknutih tipova pogleda te služi kao ulazna točka za filtrirano pretraživanje smještajnih jedinica.


---

## Kategorije pogleda

Kategorije su definirane statički i povezane s backend podacima preko `label` vrijednosti:

* Sea view (`sea`)
* Village view (`village`)
* Lake view (`lake`)

Ako API ne vrati sliku ili dođe do greške, koristi se **default slika**.

---

## Izvoz

```js
export default Featured;
```

---

## Sažetak

`Featured` komponenta omogućuje jednostavan i dinamičan prikaz istaknutih tipova pogleda te služi kao ulazna točka za filtrirano pretraživanje smještajnih jedinica.

---

## Featured properties

Dohvaćanje najbolje ocijenjenih jedinica (Top-Rated Fetch): Poziva backend endpoint /unit/top-rated kako bi prikazao smještaj s najboljim recenzijama.

Hibridno upravljanje lokacijom: Kombinira podatke o općoj adresi objekta iz /api/location s podacima pojedinačnih jedinica, osiguravajući da polje lokacije nikada ne ostane prazno.

Inteligentna obrada slika: Koristi logiku koja detektira je li putanja slike apsolutna (npr. Amazon S3) ili relativna (lokalni server), te implementira onError handler koji automatski mijenja neispravne linkove zadanom slikom.

Korisničko iskustvo (UX): Sadrži stanja za učitavanje (loading) i prazne rezultate, čime se izbjegava "skakanje" elemenata na ekranu dok podaci pristižu.

Dinamičko ocjenjivanje: Automatski formatira numeričke ocjene na jednu decimalu i dodaje tekstualne opise (npr. "Excellent") ovisno o visini ocjene, uz podršku za nove objekte bez recenzija.

---

## Header

Upravljanje parametrima pretrage: Komponenta prati tri ključna unosa: destination (tekst), date (raspon datuma) i options (broj gostiju i soba).

Integracija Kalendara: Koristi react-date-range za vizualni odabir datuma, uz ugrađenu zaštitu (minDate) koja sprječava odabir datuma u prošlosti.

Validacija noćenja: Implementirana je logika koja provjerava razliku u danima (differenceInCalendarDays). Ako je odabrano 0 dana (isti datum dolaska i odlaska), sustav blokira pretragu i upozorava korisnika.

Perzistencija podataka: Prije navigacije, svi parametri pretrage spremaju se u sessionStorage pod ključem lastSearch, što omogućuje aplikaciji da "zapamti" što je korisnik tražio čak i nakon osvježavanja stranice.

Dinamički UI (Conditional Rendering): Header ima dva načina rada (type="list"). Ako je u "list" modu, sakriva veliki pretraživač kako bi oslobodio prostor za rezultate, što je standardna praksa u booking aplikacijama.

Upravljanje stanjem opcija: Koristi kompleksni objekt unutar useState za istovremeno praćenje više brojača (odrasli, djeca, sobe) s ugrađenim limitima (npr. minimalno 1 odrasla osoba).

---

## Maillist

Brendiranje i marketing: Prikazuje ključnu poruku ("Save time, save money") i kratki opis platforme, služeći kao informativni završetak stranice ili sekcije.

Dinamički Copyright: Koristi JavaScript Date objekt za automatsko dohvaćanje trenutne godine, čime se eliminira potreba za ručnim ažuriranjem informacija o autorskim pravima svakog 1. siječnja.

Modularni dizajn: Komponenta je jednostavna i statična, što je čini idealnom za ponovnu upotrebu na dnu različitih stranica (Home, List, Hotel details).

---

## Navbar

Google OAuth integracija: Upravlja kompletnim ciklusom prijave putem Google-a, uključujući dekodiranje JWT tokena i sinkronizaciju s vlastitom bazom podataka (/addPerson, /me).

RBAC (Role-Based Access Control): Dinamički prikazuje gumbe za navigaciju (Admin Panel, Owner Dashboard, Reservations) na temelju korisničkih prava (is_admin, is_owner).

Prisilna dopuna profila (Location Guard): Implementira mehanizam koji prepoznaje nepotpune profile i blokira sučelje modalnim prozorom dok korisnik ne unese državu i grad.

Pametni Dropdown sustav: Sadrži logiku ovisnih polja (gradovi se mijenjaju ovisno o odabranoj državi) te podržava ručni unos ("Other") ako lokacija nije na popisu.

Upravljanje sesijom: Koristi localStorage za perzistenciju korisničkih podataka i access_token za autorizaciju API zahtjeva prema backendu.

## OwnerDashboard 

Napredna Analitika (BI): Koristi Chart.js za vizualizaciju poslovnih indikatora:

Yearly Traffic: Praćenje broja gostiju kroz mjesece.

Unit Popularity: Pie chart koji pokazuje koji apartmani donose najviše rezervacija.

Amenities: Analiza koji su dodatni zahtjevi (npr. doručak, parking) najpopularniji.

Sustav za generiranje izvještaja:

PDF: Generira profesionalne izvještaje koji kombiniraju tekstualne tablice i slike grafikona.

Excel/XML: Omogućuje izvoz sirovih podataka za daljnju obradu u računovodstvenim programima.

Upravljanje životnim ciklusom rezervacije:

Vlasnik može potvrditi (Confirm) ili odbiti (Reject) nove zahtjeve.

Sigurnosna logika: Gumb Complete je onemogućen dok god datum prijave ne prođe (sprječava prerano zatvaranje rezervacije).

UX optimizacije:

localStorage pamti na kojem je tabu vlasnik stao.

Automatsko detektiranje dostupnih godina u bazi podataka za filtriranje.

Responzivni dizajn (tablica se na mobitelu pretvara u kartice).

---

## PropertyList

Hibridni pristup slikama: Komponenta je dovoljno pametna da prepozna radi li se o vanjskom linku (npr. Cloudinary/S3) ili relativnoj putanji s tvog API-ja, uz dodatan onError osigurač.

Dinamička statistika: Umjesto da pišeš "50 units" fiksno, korisnik vidi stvarno stanje iz baze, što povećava povjerenje u platformu.

UX - Pametna navigacija: Korištenje Maps s state objektom omogućuje da stranica s hotelima (/hotels) odmah primi parametar kreveta bez dugačkih URL upita (Query params).

---

## Reserve modal

Ona omogućuje korisnicima odabir datuma putem interaktivnog kalendara, upravljanje brojem gostiju te odabir dostupnih pogodnosti (amenities).

Upravljanje zauzetim datumima: Koristi useEffect za dohvaćanje podataka s backend-a (occupied-dates). Posebno je bitna logika days.slice(0, -1) – ona omogućuje tzv. "hotel check-out" sustav, gdje je zadnji dan nečije rezervacije slobodan za check-in novog gosta.

Dinamičke pogodnosti: Umjesto prikazivanja svih mogućih opcija, komponenta filtrira listu (availableAmenities) i prikazuje samo one koje specifična jedinica (unit) nudi (npr. ako jedinica nema klimu, taj se checkbox neće pojaviti).

Validacija kapaciteta: Funkcija modifyGuests sprječava korisnika da odabere više odraslih ili djece nego što je definirano u bazi podataka za tu jedinicu.

## Searchitem

---

Napredno upravljanje slikama: Koristi kombinaciju stanja (imageLoaded, isError) i useRef kako bi osigurala glatko učitavanje. Ako slika ne postoji ili dođe do greške pri učitavanju, automatski se prikazuje "No Photo Found" placeholder, izbjegavajući ružne "broken image" ikone u pregledniku.

Dinamičke oznake (Rating Labels): Funkcija getRatingLabel pretvara numeričku ocjenu (npr. 9.2) u opisnu kategoriju (npr. "Superb"), što je standard u industriji putovanja (poput Booking.com-a).

Geolokacijski Fallback: Ako jedinica nema definiranu točnu lokaciju, komponenta pokušava dohvatiti globalnu adresu s API-ja ili postavlja zadani "Zagreb, Croatia".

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