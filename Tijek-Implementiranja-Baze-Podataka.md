## Tijek implementiranja Baze podataka
# Početak inicijaliziranja baze podataka (instalacije)
Koristio se spring initializr za generiranje Spring Boot projekta kako se ručno ne bi trebao pisati svaki dependency. U svrhu kreiranja Baze koristili su se sljedeći: Spring Web, Spring Boot Dev Tools, Rest Reposetories, Spring Data JPA, Lombok i PostgreSQL Driver.
Rad baze podataka pokreće se klikom tipke Run u klasi BackendApplication.

# Relacijska shema u alatu ERDPlus
<img width="2940" height="3172" alt="slika relacijske sheme" src="https://github.com/user-attachments/assets/8403676d-405c-48f2-9862-2df87cc63f41" />

# Relacije
## Relacija Person
```
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.List;
@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "person")
public class Person {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private boolean isAdmin;

    @Column(nullable = false)
    private boolean isUser;

    @Column(nullable = false)
    private boolean isOwner;

    @Column(nullable = false)
    private String name;

    @OneToMany(mappedBy = "person", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<ApartmentReservation> apartmentReservations;

    @OneToMany(mappedBy = "person", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<RoomReservation> roomReservations;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu person.
Polja `isAdmin`, `isUser` i `isOwner` označavaju uloge osobe ulogirane u aplikaciju.

`@Id` označava primarni ključ relacije, u ovom slučaju to je `id` osobe, a `strategy = GenerationType.IDENTITY` označava da će se `id` automatski inkrementirati dodavanjem osoba u tablicu.

Također, svaki stupac ima definirana svojstvo `@Column(nullable = false)` što označava da njegova vrijednost ne može biti null, a stupac `email` dodatno ima svojstvo `unique = true` što znači da svaka osoba mora imati jedinstven email.

`@OneToMany` veze povezuju korisnika s njegovim rezervacijama. Jeadan korisnik može imati 0 ili više rezervacija.

`cascade = CascadeType.ALL` i `orphanRemoval = true` osiguravaju automatsko brisanje povezanih rezervacija kad se korisnik izbriše.
## Relacija Apartment
```
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.List;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "apartment")
public class Apartment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idApartment;

    @Column(nullable = false)
    private int price;

    @Column(nullable = false)
    private int numRooms;

    @Column(nullable = false)
    private int capAdults;

    @Column(nullable = false)
    private int capChildren;

    @Column(nullable = false)
    private int numBeds;

    @Column(nullable = false)
    private int rating;

    @Column(nullable = false)
    private boolean hasParking;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String location;

    @OneToMany(mappedBy = "apartment", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<ApartmentImg> images;

    @OneToMany(mappedBy = "apartment", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<ApartmentReservation> reservations;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu apartment.

`@Id` označava primarni ključ relacije, u ovom slučaju to je id apartmana, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem apartmana u tablicu.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

Atributi `price`, `numRooms`, `capAdults`, `capChildren`, `numBeds`, `rating`, `hasParking`, `name`, `location` opisuju sve karakteristike apartmana.

`@OneToMany` veze povezuju apartman s rezervacijama korisnika i slikama apartmana. Apartman može imati 0 ili više rezervacija.
Apartman može imati 0 ili više slika.

`cascade = CascadeType.ALL` i `orphanRemoval = true` osiguravaju automatsko brisanje povezanih rezervacija kad se apartman izbriše.
## Releacija ApartmentReservation
```
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDate;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "apartmentReservation")
public class ApartmentReservation {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idApartmentReservation;

    @Column(nullable = false)
    private LocalDate startDate;

    @Column(nullable = false)
    private LocalDate endDate;

    @Column(nullable = false)
    private String status;

    @ManyToOne
    @JoinColumn(name = "id", nullable = false)
    private Person person;

    @ManyToOne
    @JoinColumn(name = "idApartment", nullable = false)
    private Apartment apartment;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu rezervacije apartmentmana.

`@Id` označava primarni ključ relacije, u ovom slučaju to je id rezervacije apartmana, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem rezervacije apartmana u tablicu.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

`startDate` i `endDate` predstavljaju datume početka i završetka rezervacije. Koristi se tip LocalDate jer omogućuje rad s datumima.

`status` Omogućuje praćenje rezervacija apartmana, je li apartman u uporabi ili nije.

`@ManyToOne` veze povezuju rezervaciju apartmana s korisnikom i apartmanom. Rezervacija apartmana može imati točno jednog korisnika koji je napravio rezervaciju.
Rezervacija apartmana može imati točno jedan apartman nad kojim je izvršena rezervacija.
## Relacija ApartmentImg
```
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "apartmentImg")
public class ApartmentImg {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id; 

    @Column(nullable = false)
    private String url;

    @ManyToOne
    @JoinColumn(name = "idApartment", nullable = false)
    private Apartment apartment;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu apartmentImg.

`@Id` označava primarni ključ relacije, u ovom slučaju to je id slike apartmana, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem slike apartmana u tablicu.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

Za pohranu slike koristi se `url` direktorija gdje se nalazi slika.

`ManyToOne` veza povezuje sliku apartmana s apartmanom. Slika apartmana pripada točno jednom apartmanu.
## Relacija Room
```
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.List;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "room")
public class Room {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idRoom;

    @Column(nullable = false)
    private int price;

    @Column(nullable = false)
    private int numBeds;

    @Column(nullable = false)
    private int rating;

    @Column(nullable = false)
    private int capChildren;

    @Column(nullable = false)
    private int capAdults;

    @Column(nullable = false)
    private boolean hasParking;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String location;

    @OneToMany(mappedBy = "room", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<RoomImg> images;

    @OneToMany(mappedBy = "room", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<RoomReservation> reservations;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu room.
`@Id` označava primarni ključ relacije, u ovom slučaju to je id sobe, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem sobe u tablicu.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

Atributi `price`, `capAdults`, `capChildren`, `numBeds`, `rating`, `hasParking`, `name`, `location` opisuju sve karakteristike sobe.

`@OneToMany` veze povezuju sobu s rezervacijama korisnika i slikama soba. Soba može imati 0 ili više rezervacija.
Soba može imati 0 ili više slika.

`cascade = CascadeType.ALL` i `orphanRemoval = true` osiguravaju automatsko brisanje povezanih rezervacija kad se soba izbriše.
## Relacija RoomReservation
```
    package com.project.backend.model;

    import jakarta.persistence.*;
    import lombok.AllArgsConstructor;
    import lombok.Data;
    import lombok.NoArgsConstructor;

    import java.time.LocalDate;

    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    @Entity
    @Table(name = "roomReservation")
    public class RoomReservation {

        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private Long idRoomReservation;

        @Column(nullable = false)
        private LocalDate startDate;

        @Column(nullable = false)
        private LocalDate endDate;

        @Column(nullable = false)
        private String status;

        @ManyToOne
        @JoinColumn(name = "id", nullable = false)
        private Person person;

        @ManyToOne
        @JoinColumn(name = "idRoom", nullable = false)
        private Room room;
    }
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu rezervacije sobe.
`@Id` označava primarni ključ relacije, u ovom slučaju to je id rezervacije sobe, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem rezervacije sobe u tablicu.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

`startDate` i `endDate` predstavljaju datume početka i završetka rezervacije. Koristi se tip LocalDate jer omogućuje rad s datumima.

`status` Omogućuje praćenje rezervacija soba, npr. li soba u uporabi ili nije.

`@ManyToOne` veze povezuju rezervaciju sobe s korisnikom i sobom. Rezervacija sobe može imati točno jednog korisnika koji je napravio rezervaciju.
Rezervacija sobe može imati točno jednu sobu nad kojim je izvršena rezervacija.
## Relacija RoomImg
```
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "roomImg")
public class RoomImg {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String url;

    @ManyToOne
    @JoinColumn(name = "idRoom", nullable = false)
    private Room room;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu roomImg.

`@Id` označava primarni ključ relacije, u ovom slučaju to je id slike sobe, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem slike sobe u tablicu.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

Za pohranu slike koristi se `url` direktorija gdje se nalazi slika.

`ManyToOne` veza povezuje sliku sobe sa sobom. Slika sobe pripada točno jednoj sobi.
# Repozitoriji
## PersonRepo
```
package com.project.backend.repository;

import com.project.backend.model.Person;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

import java.util.Optional;

@RepositoryRestResource(path = "person")
public interface PersonRepo extends JpaRepository<Person, Long> {
    Optional<Person> findByEmail(String email);
}
```
## ApartmentRepo
```
package com.project.backend.repository;

import com.project.backend.model.ApartmentImg;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

import java.util.List;

@RepositoryRestResource(path="apartmentImg")
public interface ApartmentImgRepo extends JpaRepository<ApartmentImg, Long> {
    List<ApartmentImg> findByApartment_IdApartment(Long idApartment);
}
```
## ApartmentReservationRepo
```
package com.project.backend.repository;

import com.project.backend.model.ApartmentReservation;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;
import org.springframework.stereotype.Repository;

import java.util.List;

@RepositoryRestResource(path="apartmentReservation")
public interface ApartmentReservationRepo extends JpaRepository<ApartmentReservation, Long> {
    List<ApartmentReservation> findByPerson_Id(Long personId);
    List<ApartmentReservation> findByApartment_IdApartment(Long apartmentId);
}
```
## ApartmentImgRepo
```
package com.project.backend.repository;

import com.project.backend.model.ApartmentImg;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

import java.util.List;

@RepositoryRestResource(path="apartmentImg")
public interface ApartmentImgRepo extends JpaRepository<ApartmentImg, Long> {
    List<ApartmentImg> findByApartment_IdApartment(Long idApartment);
}
```
## RoomRepo
```
package com.project.backend.repository;

import com.project.backend.model.Room;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

@RepositoryRestResource(path="room")
public interface RoomRepo extends JpaRepository<Room, Long>, JpaSpecificationExecutor<Room> {
}
```
## RoomReservationRepo
```
package com.project.backend.repository;

import com.project.backend.model.RoomReservation;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;
import org.springframework.stereotype.Repository;

import java.util.List;

@RepositoryRestResource(path="roomReservation")
public interface RoomReservationRepo extends JpaRepository<RoomReservation, Long> {
    List<RoomReservation> findByPerson_Id(Long personId);
    List<RoomReservation> findByRoom_IdRoom(Long roomId);
}
```
## RoomImgRepo
```
package com.project.backend.repository;

import com.project.backend.model.RoomImg;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

import java.util.List;

@RepositoryRestResource(path="roomImg")
public interface RoomImgRepo extends JpaRepository<RoomImg, Long> {
    List<RoomImg> findByRoom_IdRoom(Long idRoom);
}
```
Repozitoriji u Spring Bootu su sučelja koja predstavljaju sloj za pristup podacima (Data Access Layer) i koriste se za komunikaciju s bazom podataka.
Oni omogućuju čitanje, spremanje, brisanje i ažuriranje entiteta bez potrebe za ručnim pisanjem SQL upita.
Spring Data JPA automatski generira implementacije metoda iz repozitorija, što značajno pojednostavljuje rad s bazom.

Osnovne korišene anotacije su: 
+ `@RepositoryRestResource(path = "naziv")` - označava da će se repozitorij automatski izložiti kao REST API endpoint, npr. path="person" znači da će podaci biti dostupni putem /person.

+ `JpaRepository<Naziv, TipPodatka>` - osnovno sučelje koje pruža sve standardne CRUD operacije (Create, Read, Update, Delete) nad entitetima.
Primjeri metoda koje automatski postoje:

    + save(entity) – sprema novi zapis ili ažurira postojeći

    + findAll() – dohvaća sve zapise

    + findById(id) – dohvaća zapis po primarnom ključu

    + deleteById(id) – briše zapis po primarnom ključu
U kodu se nalaze i neke dodatne metode koje će se objasniti u Wikiju Tijek implementiranja Backend.
# Kontroleri
## PersonController
```
package com.project.backend.controller;


import com.project.backend.model.Person;
import com.project.backend.repository.PersonRepo;
import org.json.JSONObject;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;


@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class PersonController {

    @Autowired
    PersonRepo repo;

    @GetMapping("/allPersons")
    public List<Person> getAllPersons() {
        return repo.findAll();
    }

    @PostMapping("/addPerson")
    public ResponseEntity<?> addPerson(@AuthenticationPrincipal Jwt jwt) {
        String email = jwt.getClaimAsString("email");
        String name = jwt.getClaimAsString("name");

        if (email == null) {
            throw new RuntimeException("Invalid Google token: no email found.");
        }

        if (repo.findByEmail(email).isPresent()) {
            return ResponseEntity
                    .status(409)
                    .body("User already exists");
        }

        Person person = new Person(email, true, false, false, name);
        repo.save(person);
        return ResponseEntity.ok("User added successfully");
    }

    @GetMapping("/{id}")
    public Optional<Person> getPersonById(@PathVariable Long id) {
        return repo.findById(id);
    }


    @DeleteMapping("/deletePerson/{id}")
    public void deletePerson(@PathVariable Long id) {
        repo.deleteById(id);
    }
}
```
## ApartmentController
```
package com.project.backend.controller;

import com.project.backend.model.Apartment;
import com.project.backend.repository.ApartmentRepo;
import org.json.JSONObject;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class ApartmentController {

    @Autowired
    ApartmentRepo repo;

    @GetMapping("/allApartments")
    public List<Apartment> getAllApartments() {
        return repo.findAll();
    }

    @PostMapping("/addApartment")
    public void addApartment(@RequestBody String apartmentInfo) {
        JSONObject obj = new JSONObject(apartmentInfo);
        Apartment a = new Apartment();
        a.setName(obj.getString("name"));
        a.setLocation(obj.getString("location"));
        a.setPrice(obj.getInt("price"));
        a.setNumRooms(obj.getInt("numRooms"));
        a.setCapAdults(obj.getInt("capAdults"));
        a.setCapChildren(obj.getInt("capChildren"));
        a.setNumBeds(obj.getInt("numBeds"));
        a.setRating(obj.getInt("rating"));
        a.setHasParking(obj.getBoolean("hasParking"));
        repo.save(a);
    }

    @GetMapping("/apartment/{id}")
    public Optional<Apartment> getApartmentById(@PathVariable Long id) {
        return repo.findById(id);
    }

    @DeleteMapping("/deleteApartment/{id}")
    public void deleteApartment(@PathVariable Long id) {
        repo.deleteById(id);
    }
}
```
## ApartmentReservationController
```
package com.project.backend.controller;

import com.project.backend.model.ApartmentReservation;
import com.project.backend.repository.ApartmentReservationRepo;
import com.project.backend.repository.ApartmentRepo;
import com.project.backend.repository.PersonRepo;
import com.project.backend.model.Apartment;
import com.project.backend.model.Person;
import org.json.JSONObject;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;
import java.util.List;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class ApartmentReservationController {

    @Autowired
    ApartmentReservationRepo repo;

    @Autowired
    ApartmentRepo apartmentRepo;

    @Autowired
    PersonRepo personRepo;

    @GetMapping("/allApartmentReservations")
    public List<ApartmentReservation> getAllApartmentReservations() {
        return repo.findAll();
    }

    @PostMapping("/addApartmentReservation")
    public void addApartmentReservation(@RequestBody String reservationInfo) {
        JSONObject obj = new JSONObject(reservationInfo);
        Long apartmentId = obj.getLong("idApartment");
        Long personId = obj.getLong("idPerson");

        ApartmentReservation res = new ApartmentReservation();
        res.setStartDate(LocalDate.parse(obj.getString("startDate")));
        res.setEndDate(LocalDate.parse(obj.getString("endDate")));
        res.setStatus(obj.getString("status"));

        apartmentRepo.findById(apartmentId).ifPresent(res::setApartment);
        personRepo.findById(personId).ifPresent(res::setPerson);

        repo.save(res);
    }
}
```
## ApartmentImgController
```
package com.project.backend.controller;

import com.project.backend.model.ApartmentImg;
import com.project.backend.repository.ApartmentImgRepo;
import com.project.backend.repository.ApartmentRepo;
import com.project.backend.model.Apartment;
import org.json.JSONObject;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class ApartmentImgController {

    @Autowired
    ApartmentImgRepo repo;

    @Autowired
    ApartmentRepo apartmentRepo;

    @GetMapping("/allApartmentImg")
    public List<ApartmentImg> getAllApartmentImg() {
        return repo.findAll();
    }

    @PostMapping("/addApartmentImg")
    public void addApartmentImg(@RequestBody String imgInfo) {
        JSONObject obj = new JSONObject(imgInfo);
        Long apartmentId = obj.getLong("idApartment");
        String url = obj.getString("url");

        ApartmentImg img = new ApartmentImg();
        img.setUrl(url);
        apartmentRepo.findById(apartmentId).ifPresent(img::setApartment);

        repo.save(img);
    }
}
```
## RoomController
```
package com.project.backend.controller;

import com.project.backend.model.Room;
import com.project.backend.repository.RoomRepo;
import org.json.JSONObject;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class RoomController {

    @Autowired
    RoomRepo repo;

    @GetMapping("/allRooms")
    public List<Room> getAllRooms() {
        return repo.findAll();
    }

    @PostMapping("/addRoom")
    public void addRoom(@RequestBody String roomInfo) {
        JSONObject obj = new JSONObject(roomInfo);
        Room r = new Room();
        r.setName(obj.getString("name"));
        r.setLocation(obj.getString("location"));
        r.setPrice(obj.getInt("price"));
        r.setNumBeds(obj.getInt("numBeds"));
        r.setRating(obj.getInt("rating"));
        r.setCapAdults(obj.getInt("capAdults"));
        r.setCapChildren(obj.getInt("capChildren"));
        r.setHasParking(obj.getBoolean("hasParking"));
        repo.save(r);
    }

    @GetMapping("/room/{id}")
    public Optional<Room> getRoomById(@PathVariable Long id) {
        return repo.findById(id);
    }

    @DeleteMapping("/deleteRoom/{id}")
    public void deleteRoom(@PathVariable Long id) {
        repo.deleteById(id);
    }
}
```
## RoomReservationController
```
package com.project.backend.controller;

import com.project.backend.model.RoomReservation;
import com.project.backend.repository.RoomReservationRepo;
import com.project.backend.repository.RoomRepo;
import com.project.backend.repository.PersonRepo;
import com.project.backend.model.Room;
import com.project.backend.model.Person;
import org.json.JSONObject;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;
import java.util.List;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class RoomReservationController {

    @Autowired
    RoomReservationRepo repo;

    @Autowired
    RoomRepo roomRepo;

    @Autowired
    PersonRepo personRepo;

    @GetMapping("/allRoomReservations")
    public List<RoomReservation> getAllRoomReservations() {
        return repo.findAll();
    }

    @PostMapping("/addRoomReservation")
    public void addRoomReservation(@RequestBody String reservationInfo) {
        JSONObject obj = new JSONObject(reservationInfo);
        Long roomId = obj.getLong("idRoom");
        Long personId = obj.getLong("idPerson");

        RoomReservation res = new RoomReservation();
        res.setStartDate(LocalDate.parse(obj.getString("startDate")));
        res.setEndDate(LocalDate.parse(obj.getString("endDate")));
        res.setStatus(obj.getString("status"));

        roomRepo.findById(roomId).ifPresent(res::setRoom);
        personRepo.findById(personId).ifPresent(res::setPerson);

        repo.save(res);
    }
}
```
## RoomImgController
```
package com.project.backend.controller;

import com.project.backend.model.RoomImg;
import com.project.backend.repository.RoomImgRepo;
import com.project.backend.repository.RoomRepo;
import com.project.backend.model.Room;
import org.json.JSONObject;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class RoomImgController {

    @Autowired
    RoomImgRepo repo;

    @Autowired
    RoomRepo roomRepo;

    @GetMapping("/allRoomImg")
    public List<RoomImg> getAllRoomImg() {
        return repo.findAll();
    }

    @PostMapping("/addRoomImg")
    public void addRoomImg(@RequestBody String imgInfo) {
        JSONObject obj = new JSONObject(imgInfo);
        Long roomId = obj.getLong("idRoom");
        String url = obj.getString("url");

        RoomImg img = new RoomImg();
        img.setUrl(url);
        roomRepo.findById(roomId).ifPresent(img::setRoom);

        repo.save(img);
    }
}
```
Kontroleri su klase koje predstavljaju REST API sloj aplikacije, komuniciraju s frontendom (React na localhost:3000), koriste repozitorije za pristup bazi, vraćaju podatke u JSON formatu, koriste Spring anotacije (`@RestController`, `@Autowired`, `@GetMapping`, itd.). 

Osnovne korištene anotacije su:
+ `@RestController` - kombinira `@Controller` i `@ResponseBody`. Znači da klasa služi kao REST endpoint i da sve metode automatski vraćaju podatke u JSON formatu
+ `@CrossOrigin(origins = "http://localhost:3000") - "http://localhost:3000"`) - dozvoljava da zahtjevi s React frontenda (koji se izvršava na portu 3000) pristupaju backendu
+ `@Autowired` - automatski ubacuje dependency, npr. repo – Spring sam kreira instancu repozitorija
+ `@GetMapping`, `@PostMapping`, `@DeleteMapping` - označavaju HTTP metode koje kontroler sluša (GET, POST, DELETE)
+ `@RequestBody` - označava da metoda prima tijelo HTTP zahtjeva (JSON)
+ `@PathVariable` - označava da metoda koristi dio URL-a kao parametar
+ `@AuthenticationPrincipal Jwt jwt` - (samo u PersonController) – prima Google JWT token i izvlači korisnikove podatke

U kodu se nalaze i neke dodatne metode koje će se objasniti u Wikiju Tijek implementiranja Backend.