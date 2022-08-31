# Domen
Sajt na kojem korisnici mogu da gledaju tuđe i postavljaju svoje recepte.
# Funkcionalnosti
* Autorizacija korisnika pomoću JWT-a, token čuva privilegije koje ulogovani korisnik ima.
* Admin ima sve privilegije, anomnimni korisnici mogu da se registruju, uloguju i dobiju token ili da pokrenu seeder za inicijalno popunjavanje baze. Korisnici kada se registruju dobijaju privilegije pretrage recepata, dodavanja, izmene i brisanja recepata i dodavanja recepata u svoje favorite.
* Svaki pokušaj izvršavanja slučajeva korišćenja se beleži u AuditLog koji je moguće pretražiti.
* Svaki endpoint koji vraća više rezultata ima pretragu po nekoj ključnoj reči i podržava paginaciju.
* Validacija svakog endpoint-a koji menja stanje sistema.