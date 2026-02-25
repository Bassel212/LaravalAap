# Keuzedeelkiezer – Sitemap en ERD (voor Word/PDF)

Kopieer de onderstaande teksten naar je Word- of PDF-document om aan de beoordelingscriteria te voldoen.

---

## A. Sitemap (Charta van de site)

Je kunt dit als vakjes tekenen of als puntenlijst in je document zetten:

- **Home / Landing Page** (startpagina) → `/`
- **Keuzedelen** (lijst keuzevakken) → `/electives`
- **Inloggen** (tabel inloggen) → `/login`
- **Registreren** (nieuw account aanmaken) → `/register`
- **Dashboard** (studentendashboard) → `/dashboard`

---

## B. ERD – Eenvoudige ERD (Entity Relationship Diagram)

Beschrijving van de tabellen en relaties voor in je document:

### 1. Tabel: **gebruikers** (Users)

| Kolom      | Type   | Opmerking                    |
|-----------|--------|------------------------------|
| id        | PK     | Primary Key                  |
| name      | String |                              |
| email     | String | Unique                        |
| password  | String | Hashed                       |
| role      | String | 'student' of 'admin'         |
| ...       |        | (timestamps, remember_token)  |

### 2. Tabel: **keuzedelen** (Electives)

| Kolom         | Type   | Opmerking    |
|---------------|--------|--------------|
| id            | PK     | Primary Key  |
| title         | String |              |
| description   | Text   |              |
| credits       | Integer|              |
| teacher_name  | String |              |
| ...           |        | (timestamps) |

### 3. Koppeltabel: **elective_user** (Pivot – Many-to-Many)

| Kolom       | Type   | Opmerking                         |
|-------------|--------|-----------------------------------|
| id          | PK     | Primary Key                       |
| user_id     | FK     | Foreign Key → gebruikers.id       |
| elective_id | FK     | Foreign Key → keuzedelen.id       |
| status      | String | default: 'enrolled' / 'ingeschreven' |
| ...         |        | (timestamps)                      |

**Relatie:** Een gebruiker (student) kan meerdere keuzedelen volgen, en een keuzedeel kan door meerdere gebruikers gekozen worden (Many-to-Many via elective_user).
