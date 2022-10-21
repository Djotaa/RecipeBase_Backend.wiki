# Neautorizovani kontroleri
## SeedController
* POST - Inicijalno popunjavanje baze
## RegisterController
* POST - Registracija korisnika
## TokenController
* POST - Logovanje i dobijanje tokena
# Autorizovani kontroleri
## RecipeController
* GET api/recipe - Dohvatanje svih recepata
* GET api/recipe/{id} - Dohvatanje jednog recepta
* POST api/recipe - Unos novog recepta
* DELETE api/recipe/{id} - Brisanje recepta
* PUT api/recipe/{id} - Update recepta
## CategoryController
* GET api/category - Dohvatanje svih kategorija
* GET api/category/{id} - Dohvatanje jedne kategorije  i Id-eva recepata koji joj pripadaju
* POST api/category - Unos nove kategorije
* PUT api/category/{id} - Update kategorije
* DELETE api/category/{id} - Brisanje kategorije
## UserController
* GET api/user - Dohvatanje osnovnih informacija svih korisnika
* GET api/user/{id} - Dohvatanje jednog korisnika sa dodatnim informacijama o njemu
* PUT api/user/{id} - Update korisnika
* DELETE api/user/{id} - Brisanje korisnika
## FavoritesController
* GET api/favorites - Recepti dodati u favorite trenutno ulogovanog korisnika
* POST api/favorites - Trenutno ulogovani korisnik dodaje recept u favorite
* DELETE api/favorites/{id} - Trenutno ulogovani korisnik brise recept iz favorita
## LogController
* GET api/log - Pregledanje Audit Logova
## MessageController
* GET api/message - Pregled svih poslatih poruka
* POST api/message - Slanje poruke
* DELETE api/message/{id} - Brisanje poruke