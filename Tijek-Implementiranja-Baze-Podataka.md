## Tijek implementiranja Baze podataka
# Početak inicijaliziranja baze podataka (instalacije)
Koristio se spring initializr za generiranje Spring Boot projekta kako se ručno ne bi trebao pisati svaki dependency. U svrhu kreiranja Baze koristili su se sljedeći: Spring Web, Spring Boot Dev Tools, Rest Reposetories, Spring Data JPA, Lombok i PostgreSQL Driver prema ovom [tutorijalu](https://youtu.be/ltvRsnka7Mo).
Rad baze podataka pokreće se klikom tipke Run u klasi BackendApplication.

# Relacijska shema u alatu ERDPlus
<img width="773" height="383" alt="relacija slika 2" src="https://github.com/user-attachments/assets/d523f1ca-1e9c-4b8e-b10b-ec7801f0e357" />

# Relacije
Relacije u Springu Bootu služe kako bi povezale entitete tako da se ponašaju kao prirodno povezani objekti u Javi, dok Spring Boot i baza podataka brinu da se te veze ispravno pohranjuju, dohvaćaju i održavaju u skladu s pravilima integriteta.
Pokretanjem BackendApplicationa Hibernate čita entitete i kreira odgovarajuće tablice i strane ključeve prema relacijama.
## Relacija Person
```java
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

    @Column(columnDefinition = "text", nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private boolean isAdmin;

    @Column(nullable = false)
    private boolean isUser;

    @Column(nullable = false)
    private boolean isOwner;

    @Column(columnDefinition = "text", nullable = false)
    private String name;

    @OneToMany(mappedBy = "person", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<UnitReservation> unitReservations;

}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu person.
Polja `isAdmin`, `isUser` i `isOwner` označavaju uloge osobe ulogirane u aplikaciju.

`@Id` označava primarni ključ relacije, u ovom slučaju to je `id` osobe, a `strategy = GenerationType.IDENTITY` označava da će se `id` automatski inkrementirati dodavanjem osoba u tablicu.

Također, svaki stupac ima definirana svojstvo `@Column(nullable = false)` što označava da njegova vrijednost ne može biti null, a stupac `email` dodatno ima svojstvo `unique = true` što znači da svaka osoba mora imati jedinstven email.

`@OneToMany` veza povezuje korisnika s njegovim rezervacijama. Jedan korisnik može imati 0 ili više rezervacija.

`cascade = CascadeType.ALL` i `orphanRemoval = true` osiguravaju automatsko brisanje povezanih rezervacija kad se korisnik izbriše.

## Relacija Unit
```java
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import com.fasterxml.jackson.annotation.JsonProperty;

import java.util.List;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "unit")
public class Unit {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idUnit;

    @Column(nullable = false)
    private Integer price;

    @Column
    private Integer numRooms;

    @Column(nullable = false)
    private Integer capAdults;

    @Column(nullable = false)
    private Integer capChildren;

    @Column(nullable = false)
    private Integer numBeds;

    @Column(nullable = true)
    private Integer rating;

    @Column(nullable = false)
    private boolean hasParking;

    @Column(nullable = false)
    private boolean hasWifi;

    @Column(nullable = false)
    private boolean hasBreakfast;

    @Column(nullable = false)
    private boolean hasTowels;

    @Column(nullable = false)
    private boolean hasShampoo;

    @Column(nullable = false)
    private boolean hasHairDryer;

    @Column(nullable = false)
    private boolean hasHeater;

    @Column(nullable = false)
    private boolean hasAirConditioning;

    @Column(name = "is_apartment", nullable = false)
    @JsonProperty("isApartment")
    private boolean apartment;

    @Column(columnDefinition = "text", nullable = false)
    private String unitName;

    @Column(columnDefinition = "text", nullable = true)
    private String location;

    @Column(columnDefinition = "text", nullable = false)
    private String mainDescName;

    @Column(columnDefinition = "text", nullable = false)
    private String mainDescContent;

    @Column(columnDefinition = "text", nullable = false)
    private String secDescName;

    @Column(columnDefinition = "text", nullable = false)
    private String secDescContent;

    @OneToMany(mappedBy = "unit", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<UnitImg> images;

    @OneToMany(mappedBy = "unit", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<UnitReservation> unitReservations;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu unit.

`@Id` označava primarni ključ relacije, u ovom slučaju to je id smještajne jedinice, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem smještajne jedinice u tablicu.

Sva polja imaju `@Column(nullable = false)`, osim `rating`, `numRooms`, `location`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu. `numRooms` je atribut tipa optional zato što smještajna jedinica može biti soba pa za nju atribut za broj soba nema smisla, stoga se postavlja na null u tom slučaju.

Atributi `price`, `numRooms`, `capAdults`, `capChildren`, `numBeds`, `rating`, `hasParking`, `hasWifi`, `hasBreakfast`, `hasTowels`, `hasShampoo`, `hasHairDryer`, `hasHeater`, `hasAirConditioning`, `apartment`, `unitName`, `location`, `mainDescName`, `mainDescContent`, `secDescName`, `secDescContent` opisuju karakteristike apartmana. Polje `apartment` određuje je li smještajna jedinica apartman (true) ili soba (false). U bazi podataka se pohranjuje kao stupac is_apartment, dok se u JSON-u prikazuje kao isApartment (zahvaljujući anotaciji `@JsonProperty`).

`@OneToMany` veze povezuju smještajnu jedinicu s rezervacijama korisnika i slikama smještajne jedinice. Smještajna jedinica može imati 0 ili više rezervacija.
Smještajna jedinica može imati 0 ili više slika.

`cascade = CascadeType.ALL` i `orphanRemoval = true` osiguravaju automatsko brisanje povezanih rezervacija kad se smještajna jedinica izbriše.
## Relacija UnitReservation
```java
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
@Table(name = "unitReservation")
public class UnitReservation {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idUnitReservation;

    @Column(nullable = false)
    private LocalDate startDate;

    @Column(nullable = false)
    private LocalDate endDate;

    @Column(columnDefinition = "text", nullable = false)
    private String status;

    @ManyToOne
    @JoinColumn(name = "id", nullable = false)
    private Person person;

    @ManyToOne
    @JoinColumn(name = "idUnit", nullable = false)
    private Unit unit;
}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu rezervacije smještajne jedinice.

`@Id` označava primarni ključ relacije, u ovom slučaju to je id rezervacije smještajne jedinice, a `strategy = GenerationType.IDENTITY` označava da će se id automatski inkrementirati dodavanjem smještajne jedinice u tablicu.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

`startDate` i `endDate` predstavljaju datume početka i završetka rezervacije. Koristi se tip LocalDate jer omogućuje rad s datumima.

`status` Omogućuje praćenje rezervacija smještajne jedinice, je li smještajna jedinica u uporabi ili nije.

`@ManyToOne` veze povezuju rezervaciju smještajne jedinice s korisnikom i smještajnom jedinicom. Rezervacija smještajne jedinice može imati točno jednog korisnika koji je napravio rezervaciju.
Rezervacija smještajne jedinice može imati točno jednu smještajnu jedinicu nad kojom je izvršena rezervacija.
## Relacija UnitImg
```java
package com.project.backend.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "unitImg")
public class UnitImg {

    @Id
    @Column(columnDefinition = "text", nullable = false)
    private String URL;

    @ManyToOne
    @JoinColumn(name = "idUnit", nullable = false)
    private Unit unit;

}
```
`@Data` generira gettere i settere.

`@NoArgsConstructor` definira konstruktor bez argumenata.

`@AllArgsConstructor` definira konstruktor sa svim argumentima.

`@Entity` i `@Table` definiraju mapiranje klase na tablicu unitImg.

`@Id` označava primarni ključ relacije, u ovom slučaju to je id slike smještajne jedinice.

Sva polja imaju `@Column(nullable = false)`, što znači da nijedno od njih ne može biti null prilikom unosa podataka u tablicu.

Za pohranu slike koristi se `url` direktorija gdje se nalazi slika.

`ManyToOne` veza povezuje sliku smještajne jedinice sa smještajnom jedinicom. Slika smještajne jedinice pripada točno jednoj smještajnoj jedinici.

# Repozitoriji
## PersonRepo
```java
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
## UnitRepo
```java
package com.project.backend.repository;

import com.project.backend.model.Unit;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

import java.util.Optional;

@RepositoryRestResource(path = "unit")
public interface UnitRepo extends JpaRepository<Unit, Long> {
    Optional<Unit> findByUnitName(String unitName);
}
```
## UnitReservationRepo
```java
package com.project.backend.repository;

import com.project.backend.model.UnitReservation;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

@RepositoryRestResource(path = "unitReservation")
public interface UnitReservationRepo extends JpaRepository<UnitReservation, Long> {
}
```
## UnitImgRepo
```java
package com.project.backend.repository;

import com.project.backend.model.UnitImg;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

@RepositoryRestResource(path = "unitImg")
public interface UnitImgRepo extends JpaRepository<UnitImg, String> {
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
```java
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
## UnitController
```java
package com.project.backend.controller;

import com.project.backend.model.Unit;
import com.project.backend.repository.UnitRepo;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
@RequestMapping("/unit")
public class UnitController {

    @Autowired
    private UnitRepo repo;

    @GetMapping("/all")
    public List<Unit> getAllUnits() {
        return repo.findAll();
    }

    @PostMapping("/add")
    public ResponseEntity<?> addUnit(@RequestBody Unit unit) {
        if (repo.findByUnitName(unit.getUnitName()).isPresent()) {
            return ResponseEntity
                    .status(409)
                    .body("Unit already exists");
        }
        repo.save(unit);
        return ResponseEntity.ok("Unit added successfully");
    }

    @GetMapping("/{id}")
    public Optional<Unit> getUnitById(@PathVariable Long id) {
        return repo.findById(id);
    }

    @DeleteMapping("/delete/{id}")
    public void deleteUnit(@PathVariable Long id) {
        repo.deleteById(id);
    }
    @PutMapping("/update/{id}")
    public ResponseEntity<?> updateUnit(@PathVariable Long id, @RequestBody Unit updatedUnit) {
        return repo.findById(id).map(existingUnit -> {
            updatedUnit.setIdUnit(id);
            repo.save(updatedUnit);
            return ResponseEntity.ok("Unit updated successfully");
        }).orElseGet(() -> ResponseEntity.notFound().build());
    }
}
```
## UnitReservationController
```java
package com.project.backend.controller;

import com.project.backend.model.UnitReservation;
import com.project.backend.repository.UnitReservationRepo;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
@RequestMapping("/unitReservation")
public class UnitReservationController {

    @Autowired
    private UnitReservationRepo repo;

    @GetMapping("/all")
    public List<UnitReservation> getAllReservations() {
        return repo.findAll();
    }

    @PostMapping("/add")
    public ResponseEntity<?> addReservation(@RequestBody UnitReservation res) {
        repo.save(res);
        return ResponseEntity.ok("Reservation added successfully");
    }

    @GetMapping("/{id}")
    public Optional<UnitReservation> getReservationById(@PathVariable Long id) {
        return repo.findById(id);
    }

    @DeleteMapping("/delete/{id}")
    public void deleteReservation(@PathVariable Long id) {
        repo.deleteById(id);
    }
}
```
## UnitImgController
```java
package com.project.backend.controller;

import com.project.backend.model.UnitImg;
import com.project.backend.repository.UnitImgRepo;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
@RequestMapping("/unitImg")
public class UnitImgController {

    @Autowired
    private UnitImgRepo repo;

    @GetMapping("/all")
    public List<UnitImg> getAllImages() {
        return repo.findAll();
    }

    @PostMapping("/add")
    public ResponseEntity<?> addImage(@RequestBody UnitImg img) {
        if (repo.existsById(img.getURL())) {
            return ResponseEntity
                    .status(409)
                    .body("Image already exists");
        }
        repo.save(img);
        return ResponseEntity.ok("Image added successfully");
    }

    @GetMapping("/{url}")
    public Optional<UnitImg> getImageByUrl(@PathVariable String url) {
        return repo.findById(url);
    }

    @DeleteMapping("/delete/{url}")
    public void deleteImage(@PathVariable String url) {
        repo.deleteById(url);
    }
}
```

Kontroleri su klase koje predstavljaju REST API sloj aplikacije, komuniciraju s frontendom (React na localhost:3000), koriste repozitorije za pristup bazi, vraćaju podatke u JSON formatu, koriste Spring anotacije (`@RestController`, `@Autowired`, `@GetMapping`, itd.). 

Osnovne korištene anotacije su:
+ `@RestController` - kombinira `@Controller` i `@ResponseBody`. Znači da klasa služi kao REST endpoint i da sve metode automatski vraćaju podatke u JSON formatu
+ `@CrossOrigin(origins = "http://localhost:3000")` - dozvoljava da zahtjevi s React frontenda (koji se izvršava na portu 3000) pristupaju backendu
+ `@Autowired` - automatski ubacuje dependency, npr. repo – Spring sam kreira instancu repozitorija
+ `@GetMapping`, `@PostMapping`, `@DeleteMapping` - označavaju HTTP metode koje kontroler sluša (GET, POST, DELETE)
+ `@RequestBody` - označava da metoda prima tijelo HTTP zahtjeva (JSON)
+ `@PathVariable` - označava da metoda koristi dio URL-a kao parametar
+ `@AuthenticationPrincipal Jwt jwt` - (samo u PersonController) – prima Google JWT token i izvlači korisnikove podatke

U kodu se nalaze i neke dodatne metode koje će se objasniti u Wikiju Tijek implementiranja Backend.