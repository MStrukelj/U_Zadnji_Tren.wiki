# Use Case Scenarios

## UC-1: Prijava u sustav
**Glavni sudionik:** Svi korisnici  
**Cilj:** Autentifikacija korisnika i omogućavanje pristupa sustavu  
**Sudionici:** Učenik, Nastavnik, Ravnatelj, Satničar, Djelatnik studentske službe, Administrator  
**Preduvjet:** Korisnik mora imati važeće pristupne podatke  

### Opis osnovnog tijeka:
1. Korisnik unosi korisničko ime i lozinku.
2. Sustav provjerava unesene podatke.
3. Ako su ispravni, korisnik dobiva pristup.

### Odstupanja:
- **Netko unese pogrešne podatke:** Sustav prikazuje poruku o grešci i vraća korisnika.

---

## UC-2: Registracija u sustav
**Glavni sudionik:** Administrator  
**Cilj:** Kreiranje novog korisnika (učenici i nastavnici).  
**Sudionici:** Administrator  
**Preduvjet:** Administrator prijavljen u sustav  

### Opis osnovnog tijeka:
1. Administrator unosi podatke novog korisnika.
2. Sustav generira podatke za prijavu.
3. Korisnik dobiva pristupne podatke.

---

## UC-3: Pregled nastavnih materijala
**Glavni sudionik:** Učenik  
**Cilj:** Omogućiti učenicima pregled materijala za svoje predmete.  
**Sudionici:** Učenik  
**Preduvjet:** Učenik prijavljen u sustav  

### Opis osnovnog tijeka:
1. Učenik bira predmet.
2. Sustav prikazuje dostupne materijale.

---

## UC-4: Objavljivanje nastavnih materijala
**Glavni sudionik:** Nastavnik  
**Cilj:** Dodavanje novih materijala u sustav za učenike.  
**Sudionici:** Nastavnik  
**Preduvjet:** Nastavnik prijavljen u sustav  

### Opis osnovnog tijeka:
1. Nastavnik bira predmet i dodaje materijale.
2. Sustav potvrđuje unos materijala.

---

## UC-5: Izbor smjera
**Glavni sudionik:** Učenik  
**Cilj:** Prilikom registracije omogućiti odabir smjera.  
**Sudionici:** Učenik  
**Preduvjet:** Novi učenik registriran u sustav  

### Opis osnovnog tijeka:
1. Učenik odabire smjer (npr. matematički, informatički).
2. Sustav bilježi odabir smjera.

---

## UC-6: Izbor izbornih predmeta
**Glavni sudionik:** Učenik  
**Cilj:** Omogućiti odabir izbornih predmeta prema smjeru.  
**Sudionici:** Učenik  
**Preduvjet:** Učenik registriran i prijavljen  

### Opis osnovnog tijeka:
1. Učenik bira predmet s liste.
2. Sustav bilježi izbor.

---

## UC-7: Pregled rasporeda
**Glavni sudionik:** Učenik, Nastavnik  
**Cilj:** Pregled tjednih aktivnosti prema ulozi.  
**Sudionici:** Učenik, Nastavnik  
**Preduvjet:** Korisnik prijavljen  

### Opis osnovnog tijeka:
1. Korisnik otvara stranicu s rasporedom.
2. Sustav prikazuje raspored za korisnika.

---

## UC-8: Uređivanje rasporeda
**Glavni sudionik:** Satničar  
**Cilj:** Izmjena tjednog rasporeda.  
**Sudionici:** Satničar  
**Preduvjet:** Prijava satničara u sustav  

### Opis osnovnog tijeka:
1. Satničar ažurira raspored.
2. Sustav pohranjuje izmjene.

---

## UC-9: Komunikacija putem chata
**Glavni sudionik:** Svi korisnici  
**Cilj:** Razmjena poruka između korisnika.  
**Sudionici:** Svi korisnici  
**Preduvjet:** Korisnik prijavljen u sustav  

### Opis osnovnog tijeka:
1. Korisnik šalje poruku.
2. Sustav dostavlja poruku primatelju.

---

## UC-10: Izdavanje obavijesti
**Glavni sudionik:** Djelatnik studentske službe  
**Cilj:** Izdavanje važnih obavijesti.  
**Sudionici:** Djelatnik studentske službe  
**Preduvjet:** Prijava djelatnika  

### Opis osnovnog tijeka:
1. Djelatnik unosi obavijest.
2. Sustav objavljuje obavijest svim korisnicima.

---

## UC-11: Pregled obavijesti
**Glavni sudionik:** Učenik, Nastavnik  
**Cilj:** Pregled aktivnih obavijesti.  
**Sudionici:** Učenik, Nastavnik  
**Preduvjet:** Korisnik prijavljen  

### Opis osnovnog tijeka:
1. Korisnik pregledava obavijesti.
2. Sustav prikazuje sve dostupne obavijesti.

---

## UC-12: Generiranje izvještaja
**Glavni sudionik:** Ravnatelj  
**Cilj:** Generiranje izvještaja o uspjehu učenika.  
**Sudionici:** Ravnatelj  
**Preduvjet:** Ravnatelj prijavljen  

### Opis osnovnog tijeka:
1. Ravnatelj bira opciju generiranja izvještaja.
2. Sustav generira i prikazuje izvještaj.

---

## UC-13: Ocjenjivanje učenika
**Glavni sudionik:** Nastavnik  
**Cilj:** Dodjela ocjena pojedinim učenicima.  
**Sudionici:** Nastavnik  
**Preduvjet:** Nastavnik prijavljen  

### Opis osnovnog tijeka:
1. Nastavnik odabire predmet i učenika.
2. Sustav bilježi ocjenu.

---

## UC-14: Pregled ocjena
**Glavni sudionik:** Učenik, Ravnatelj, Roditelj  
**Cilj:** Pregled ocjena po učeniku.  
**Sudionici:** Učenik, Ravnatelj, Roditelj  
**Preduvjet:** Korisnik prijavljen  

### Opis osnovnog tijeka:
1. Korisnik bira opciju pregleda ocjena.
2. Sustav prikazuje ocjene učenika.

---

## UC-15: Upis u sljedeću školsku godinu
**Glavni sudionik:** Administrator  
**Cilj:** Omogućiti prelazak učenika u novu školsku godinu.  
**Sudionici:** Administrator  
**Preduvjet:** Administrator prijavljen  

### Opis osnovnog tijeka:
1. Administrator potvrđuje upis.
2. Sustav ažurira status učenika.

---

## UC-16: Upravljanje korisnicima
**Glavni sudionik:** Administrator  
**Cilj:** Dodavanje, uređivanje i brisanje korisničkih računa.  
**Sudionici:** Administrator  
**Preduvjet:** Administrator prijavljen  

### Opis osnovnog tijeka:
1. Administrator uređuje podatke korisnika.
2. Sustav sprema izmjene.

---

## UC-17: Upravljanje predmetima
**Glavni sudionik:** Administrator  
**Cilj:** Dodavanje i uređivanje predmeta u sustavu.  
**Sudionici:** Administrator  
**Preduvjet:** Administrator prijavljen  

### Opis osnovnog tijeka:
1. Administrator dodaje ili uređuje predmet.
2. Sustav ažurira podatke.

---

## UC-18: Praćenje prisutnosti
**Glavni sudionik:** Nastavnik  
**Cilj:** Evidentiranje prisutnosti učenika na satu.  
**Sudionici:** Nastavnik  
**Preduvjet:** Nastavnik prijavljen  

### Opis osnovnog tijeka:
1. Nastavnik bilježi prisutnost učenika.
2. Sustav pohranjuje evidenciju.
