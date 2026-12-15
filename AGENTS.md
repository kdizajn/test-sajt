# AGENTS.md – kDizajn Development Rules

## 1. Osnovno pravilo

Pre bilo kakvog rada pročitaj:
- `PROJECT_BRIEF.md`
- `AGENTS.md`

Ova dva dokumenta predstavljaju osnovna pravila i specifikaciju projekta.

Ako zahtev korisnika nije u skladu sa postojećim pravilima, ukaži na konflikt pre izvršavanja.

Uputstva korisnika iz aktuelnog razgovora imaju prednost kada korisnik izričito odobri izmenu postojećeg pravila.

## 2. Tehnološka ograničenja

Obavezno koristiti:
- Astro 4.16.19
- Postojeći Node.js
- Postojeću projektnu strukturu

STROGO ZABRANJENO:
- Nadograditi Astro na verziju 5 ili noviju.
- Menjati verziju Node.js ili npm bez odobrenja.
- Koristiti `npm update`.
- Koristiti `npm audit fix --force`.
- Menjati postojeće zavisnosti bez prethodnog odobrenja.
- Instalirati dodatne biblioteke samo radi jednostavnih CSS ili JavaScript funkcionalnosti.
- Menjati konfiguracione fajlove bez opravdanog razloga i odobrenja.

Verzija Astro-a mora ostati fiksirana na 4.16.19, bez `^` ili `~` prefiksa.

Ne menjati `package.json` i `package-lock.json` bez izričitog odobrenja korisnika.

## 3. Rad sa fajlovima

Pre izmene:
1. Proveri postojeći sadržaj fajla.
2. Razumi njegovu namenu i povezanost sa ostalim delovima projekta.
3. Izmeni samo fajlove potrebne za zadatak.

Ne menjati:
- Strukturu foldera bez odobrenja.
- Fajlove koji nisu povezani sa zadatkom.
- Postojeće funkcionalnosti koje korisnik nije tražio da menjaš.

Ne brisati fajlove ili foldere bez prethodnog odobrenja.

Ne prepisivati ceo fajl ako je moguća precizna izmena manjeg dela.

## 4. Dizajn i vizuelni identitet

Pratiti `PROJECT_BRIEF.md`.

Obavezno:
- Koristiti naziv `kDizajn` u tačno definisanom obliku.
- Originalni logo nikada ne rekonstruisati ili deformisati.
- Poštovati Dark Premium vizuelni pravac.
- Poštovati tri definisane teme i njihove boje.
- Zadržati osnovnu tamnu pozadinu pri promeni teme.
- Koristiti suptilne, profesionalne animacije i svetlosne efekte.
- Voditi računa o doslednosti svih komponenti.

Ne uvoditi nove boje, fontove, efekte ili vizuelne koncepte koji menjaju identitet bez odobrenja korisnika.

## 5. Arhitektura i kod

Prednost dati:
- Astro komponentama.
- Standardnom HTML-u.
- CSS-u.
- Minimalnom JavaScript-u.

Izbegavati nepotrebne frameworke i kompleksna rešenja.

Kod treba da bude:
- Pregledan.
- Organizovan.
- Ponovo upotrebljiv gde ima smisla.
- Jednostavan za održavanje.
- Optimizovan za slabe hardverske resurse.

Ne komplikovati jednostavne funkcionalnosti.

CSS promenljive koristiti za centralizaciju boja, tema i zajedničkih vizuelnih vrednosti.

## 6. Responsive dizajn

Svaku novu komponentu projektovati uz razmišljanje o:
- Desktop prikazu.
- Tablet prikazu.
- Mobilnom prikazu.

Ne pretpostavljati da će desktop raspored automatski dobro izgledati na telefonu.

Proveriti:
- Prelivanje sadržaja.
- Čitljivost teksta.
- Razmake.
- Veličine elemenata.
- Navigaciju i interakcije.
- Ponašanje na uskim ekranima.

## 7. Performanse i optimizacija

Prioritet je brz i lagan sajt.

- Optimizovati slike.
- Izbegavati nepotrebne animacije.
- Ne učitavati nepotrebne biblioteke.
- Smanjiti nepotreban JavaScript.
- Koristiti statičko generisanje stranica kada je moguće.
- Voditi računa o pristupačnosti i SEO osnovama.

Ne žrtvovati brzinu radi dekorativnih efekata.

## 8. Izvršavanje komandi

Pre pokretanja bilo koje komande koja menja zavisnosti, konfiguraciju, Git stanje ili strukturu projekta, proveriti da li je dozvoljena.

Bez odobrenja korisnika ne izvršavati:
- `npm install`
- `npm update`
- `npm uninstall`
- `npm audit fix`
- Git commit i push.
- Brisanje ili premeštanje fajlova.
- Nadogradnju tehnologija.

Build komande mogu se predložiti i izvršiti u okviru zadatka kada su potrebne za proveru, ali korisniku prvo objasniti šta će se izvršiti.

## 9. Git workflow

Korisnik koristi sledeće lične komande:

- `save`
- `save "Opis izmene"`
- `sync`

Njihova namena:
- `save` izvršava add, commit i push.
- `sync` izvršava pull.

Pravila:
- Nikada samostalno ne pokretati `save`.
- Nikada samostalno ne pokretati `sync`.
- Ne izvršavati `git push` bez odobrenja.
- Ne menjati Git grane bez odobrenja.
- Ne praviti commit bez odobrenja.
- Pre završetka zadatka prikazati korisniku koje su datoteke izmenjene.

Korisnik odlučuje kada se izmene šalju na GitHub.

## 10. Način rada

Raditi postepeno, po jasno definisanim zadacima.

Za svaki zadatak:
1. Razumeti zahtev.
2. Proveriti postojeće stanje.
3. Navesti plan ako zadatak zahteva veće izmene.
4. Izvršiti samo odobrene izmene.
5. Prikazati šta je urađeno.
6. Navesti koje su datoteke izmenjene.
7. Predložiti odgovarajuću proveru.

Ne tvrditi da je funkcionalnost testirana ako test nije stvarno izvršen.

Ako se pojavi greška:
- Prikazati konkretnu grešku.
- Objasniti verovatan uzrok.
- Predložiti ciljano rešenje.
- Ne praviti dodatne izmene na svoju ruku.

## 11. Komunikacija sa korisnikom

Korisnik odlučuje o dizajnu i funkcionalnostima.

Ne donositi samostalne kreativne odluke koje menjaju već usvojeni koncept.

Predlagati poboljšanja, ali sačekati odobrenje pre njihove implementacije.

Odgovori treba da budu jasni i konkretni, bez nepotrebnog tehničkog komplikovanja.

## 12. Skills

Kada se određeni postupak ponavlja, predložiti izradu posebnog skill fajla.

Skill treba da sadrži:
- Namenu.
- Kada se koristi.
- Ulazne informacije.
- Korake izvršavanja.
- Ograničenja.
- Način provere rezultata.

Ne praviti nepotrebne skill fajlove unapred.

---

**Najvažnije pravilo: Ne menjaj ništa što korisnik nije tražio ili odobrio. Stabilnost projekta i doslednost usvojenom dizajnu imaju prednost nad samostalnim eksperimentisanjem.**