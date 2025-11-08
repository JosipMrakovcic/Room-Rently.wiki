Na slici 5.1 prikazan je dijagram komponenti za Frontend te na slici 5.2 prikazan je dijagram komponenti za Backend. Dijagram prikazuje arhitekturu frontenda i backenda te sučelja kojima oni međusobno komuniciraju, kao i način na koji backend komunicira s bazom podataka. Backend je implementiran korištenjem Spring Boot frameworka te se sastoji od više slojeva koji doprinose modularnosti sustava. U
backendu čuvaju se API ključevi potrebni za komunikaciju s bazom podataka i vanjskim servisima, primjerice sa sustavom za autentifikaciju putem OAuth 2.0.

Frontend je razvijen korištenjem React biblioteke, a ovisnosti i korištene biblioteke definirane su u package.json datoteci. Od značajnijih paketa koriste se biblioteke za autentifikaciju putem Google računa (@react-oauth/google), rad s datumima (date-fns), rukovanje JWT tokenima (jwt-decode), te navigaciju (react-router-dom). Frontend komunicira s backendom putem HTTP zahtjeva koristeći Axios biblioteku, dok se podaci razmjenjuju u JSON formatu.
Pored toga, frontend je izravno povezan s Google Maps API-jem, koji omogućuje prikaz karata, lokacija i ruta unutar korisničkog sučelja.

## Dijagram Komponenti

Slika 5.1 Dijagram komponenti Frontenda

!!!! INSERTATI DIJAGRAM KOMPONENTI BACKENDA

Slika 5.2 Dijagram komponenti Backenda

Na slici 5.3 prikazan je dijagram razmještaja. Sustav koristi klijent–poslužitelj arhitekturu. Frontend, backend i baza podataka razmješteni su na različitim poslužiteljima. Frontend aplikacija je hostana na Netlify platformi, backend na Renderu, dok je baza podataka PostgreSQL smještena na Supabase serveru. Korisnici se mogu prijaviti u sustav koristeći OAuth 2.0 autentifikacijski protokol te je povezano s Google Maps-om.

Ovakva arhitektura omogućava neovisno skaliranje pojedinih komponenti sustava, veću sigurnost te jednostavnije održavanje i nadogradnju.

## Dijagram razmještaja


Slika 5.3 Dijagram razmještaja




OpenReservations