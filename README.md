# Keuzedeelkiezer

Een webapplicatie waarmee studenten keuzedelen (electives) kunnen bekijken, inschrijven en uitschrijven. Gebouwd met Laravel en Laravel Breeze.

---

## Over het project

**Keuzedeelkiezer** is een eenvoudig systeem voor het beheren van keuzedelen. Studenten kunnen inloggen, de beschikbare keuzedelen bekijken, zich inschrijven voor een keuzedeel of hun inschrijving annuleren. Na inschrijving ontvangt de student een bevestigingsmail op het ingelogde e-mailadres.

---

## Functionaliteiten

- **Keuzedelen bekijken** – Overzicht van alle beschikbare keuzedelen (titel, beschrijving, EC, docent).
- **Inschrijven** – Studenten kunnen zich inschrijven op een keuzedeel (knop *Inschrijven*).
- **Annuleren** – Inschrijving opheffen via de knop *Annuleren* op ingeschreven keuzedelen.
- **Status weergave** – Bij ingeschreven keuzedelen wordt een badge *Ingeschreven* getoond; na opnieuw inloggen blijft de inschrijving zichtbaar.
- **Authenticatie** – Inloggen, registreren en uitloggen via Laravel Breeze.
- **E-mailbevestiging** – Na inschrijving wordt een bevestigingsmail verstuurd naar het e-mailadres van de student.
- **Dashboard** – Na inloggen wordt de gebruiker doorgestuurd naar de keuzedelen-pagina; inschrijvingen zijn daar zichtbaar.

---

## Technologie

- **Backend:** PHP 8.2+, Laravel 12
- **Frontend:** Blade, Tailwind CSS, Vite
- **Authenticatie:** Laravel Breeze
- **Database:** SQLite (standaard), migraties voor `users`, `electives`, `elective_user` (pivot), sessies, cache, jobs
- **Mail:** Laravel Mail (standaard: log driver; configureer SMTP voor echte e-mails)

---

## Installatie

```bash
# Repository clonen
git clone https://github.com/jouw-username/keuzedeelkiezer.git
cd keuzedeelkiezer

# Afhankelijkheden installeren
composer install
cp .env.example .env
php artisan key:generate

# Database (SQLite)
# Zorg dat het bestand database/database.sqlite bestaat, of:
touch database/database.sqlite
php artisan migrate

# Optioneel: seed met voorbeeldkeuzedelen
php artisan db:seed

# Frontend
npm install
npm run build

# Applicatie starten
php artisan serve
```

Open daarna **http://127.0.0.1:8000** in de browser. De keuzedelen-pagina staat op **http://127.0.0.1:8000/electives**.

---

## Gebruik

1. **Registreren** – Ga naar *Account aanmaken* en maak een studentenaccount.
2. **Inloggen** – Log in met je e-mail en wachtwoord.
3. **Keuzedelen** – Ga naar *Keuzedelen* (of volg de link na inloggen).
4. **Inschrijven** – Klik op *Inschrijven* bij een keuzedeel; je ontvangt een bevestigingsmail.
5. **Annuleren** – Bij een keuzedeel waar je al voor ingeschreven bent, klik op *Annuleren* om de inschrijving op te heffen.

---

## Projectstructuur (belangrijkste onderdelen)

- `app/Http/Controllers/ElectiveController.php` – Logica voor keuzedelen, inschrijven en uitschrijven.
- `app/Models/Elective.php` en `app/Models/User.php` – Modellen met relatie many-to-many via `elective_user`.
- `resources/views/electives/index.blade.php` – Overzichtspagina keuzedelen.
- `app/Mail/ElectiveEnrolledMail.php` – E-mail bij inschrijving.
- `routes/web.php` – Routes voor home, electives, enroll en unenroll.

---

## Licentie

Dit project is open source en beschikbaar onder de [MIT-licentie](https://opensource.org/licenses/MIT).

---

## AVG / Privacy

Persoonsgegevens worden verwerkt conform de AVG/GDPR-richtlijnen. Zie de footer op de keuzedelen-pagina voor de korte privacyvermelding.
