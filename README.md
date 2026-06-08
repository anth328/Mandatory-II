# Mandatory-II

## Uge 1 – Terminal og Git

### Kan navigere i terminalen: `ls`, `cd`, `whoami`, `pwd`

**Jeg kan gøre det!**

```bash
pwd
cd projekter
ls
whoami
```

### Kan oprette og slette filer og mapper: `mkdir`, `rm`, `cp`, `mv`, `touch`, `nano`

**Jeg kan gøre det!**

```bash
mkdir testmappe
touch fil.txt
cp fil.txt kopi.txt
mv kopi.txt nyfil.txt
rm nyfil.txt
```

### Kan bruge terminalkommandoerne: `cat`, `wc`, `uniq`, `sort`

**Jeg kan gøre det!**

```bash
cat fil.txt
wc fil.txt
sort fil.txt
uniq fil.txt
```

### Kan oprette et nyt repository hos en Git-udbyder

**Jeg kan gøre det!**

Eksempel:

1. Opret repository på GitHub.
2. Klon repository lokalt.

```bash
git clone git@github.com:bruger/projekt.git
```

### Kan udføre grundlæggende Git-operationer: `clone`, `add`, `commit`, `push`, `pull`

**Jeg kan gøre det!**

```bash
git add -A
git commit -m "Første commit"
git push
git pull
```

---

## Uge 2 – Hardware, Software og Kodning

### Kan nævne computerens vigtigste hardwarekomponenter og Von Neumann-arkitekturen

**Forklaring:**

* CPU udfører instruktioner.
* RAM gemmer midlertidige data.
* Lager (SSD/HDD) gemmer data permanent.
* Input- og outputenheder kommunikerer med brugeren.
* Von Neumann-arkitekturen består af CPU, hukommelse og I/O-enheder forbundet via busser.

### Kan forklare hvordan computere fungerer fra hardware til software

**Forklaring:**

* Hardware udfører instruktioner.
* Operativsystemet styrer ressourcerne.
* Programmer kører som processer oven på operativsystemet.

### Kan tale om processer i operativsystemer

**Forklaring:**

* En proces er et program under udførelse.
* Operativsystemet planlægger CPU-tid mellem processer.
* Flere processer kan køre samtidigt via multitasking.

### Kan forklare binære, hexadecimale og decimale talsystemer

**Jeg kan gøre det!**

Eksempel:

* Decimal: 42
* Binær: 101010
* Hexadecimal: 2A

### Kan give eksempler på anvendelse af forskellige talsystemer

**Forklaring:**

* Binær bruges internt i computere.
* Hexadecimal bruges til farvekoder og hukommelsesadresser.
* Decimal bruges af mennesker i dagligdagen.

### Kan forklare ASCII og Unicode

**Forklaring:**

* ASCII indeholder 128 tegn.
* Unicode understøtter næsten alle verdens skriftsprog.
* UTF-8 er den mest anvendte Unicode-kodning på internettet.

---

## Uge 3 – Introduktion til Databaser og SQL

### Kender forskellige typer databaser og deres anvendelser

**Forklaring:**

* Relationelle databaser (MySQL, PostgreSQL).
* Dokumentdatabaser (MongoDB).
* Grafdatabaser (Neo4j).
* Key-value databaser (Redis).

### Kan opsætte og forbinde til en MySQL-database

**Jeg kan gøre det!**

```sql
CREATE DATABASE webshop;
USE webshop;
```

### Kan skrive DDL-statements til oprettelse af tabeller

**Jeg kan gøre det!**

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

### Kan skrive DML-statements (`SELECT`, `INSERT`)

**Jeg kan gøre det!**

```sql
INSERT INTO users VALUES (1, 'André');

SELECT * FROM users;
```

### Kan bruge `WHERE`

**Jeg kan gøre det!**

```sql
SELECT * FROM users
WHERE id = 1;
```

---

## Uge 5 – SQL II

### Kan definere Primary Keys

**Forklaring:**

* En Primary Key identificerer entydigt hver række i en tabel.
* Der må ikke være dubletter eller NULL-værdier.

### Forstår hvordan Foreign Keys virker

**Forklaring:**

* En Foreign Key skaber relation mellem to tabeller.
* Den sikrer referentiel integritet.

### Kan bruge LIMIT, ORDER BY, GROUP BY

**Jeg kan gøre det!**

```sql
SELECT * FROM users
ORDER BY name
LIMIT 10;
```

### Kan bruge aggregate-funktioner

**Jeg kan gøre det!**

```sql
SELECT COUNT(*) FROM users;
SELECT AVG(age) FROM users;
```

### Kan bruge LIKE og wildcards

**Jeg kan gøre det!**

```sql
SELECT * FROM users
WHERE name LIKE 'A%';
```

### Kan bruge JOIN

**Jeg kan gøre det!**

```sql
SELECT u.name, o.id
FROM users u
JOIN orders o
ON u.id = o.user_id;
```

### Kan lave INNER, LEFT og RIGHT JOIN

**Jeg kan gøre det!**

```sql
SELECT * FROM users
LEFT JOIN orders
ON users.id = orders.user_id;
```

### Kan oprette tabeller med constraints

**Jeg kan gøre det!**

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

### Kan skrive UPDATE og DELETE

**Jeg kan gøre det!**

```sql
UPDATE users
SET name = 'Anders'
WHERE id = 1;

DELETE FROM users
WHERE id = 1;
```

### Kan oprette et Pull Request

**Jeg kan gøre det!**

Forklaring:

* Opret branch.
* Push branch til GitHub.
* Opret Pull Request.
* Få review og merge.

---

## Uge 6 – GitHub Actions

### Forstår GitHub Flow

**Forklaring:**

* Opret branch.
* Udvikl feature.
* Opret Pull Request.
* Review og merge til main.

### Kan løse merge conflicts

**Jeg kan gøre det!**

Eksempel:

* Git markerer konfliktområder.
* Ret filen manuelt.
* Commit den løste version.

### Kan skrive YAML

**Jeg kan gøre det!**

```yaml
name: Build

on: push

jobs:
  build:
    runs-on: ubuntu-latest
```

### Forstår GitHub Actions og workflows

**Forklaring:**

* Runner udfører workflowet.
* Jobs består af flere steps.
* Steps udfører konkrete opgaver.

### Kan give use cases for GitHub Actions

**Forklaring:**

* CI/CD
* Testautomatisering
* Deployment til Azure
* Kodeanalyse

---

## Uge 7 – Azure Deployment

### Forstår IaaS, PaaS og SaaS

**Forklaring:**

* IaaS: Infrastruktur som service (VM'er).
* PaaS: Platform som service (Azure App Service).
* SaaS: Software som service (Microsoft 365).

### Kan deploye en webapplikation til Azure App Service

**Jeg kan gøre det!**

Eksempel:

* Push kode til GitHub.
* GitHub Action bygger projektet.
* Azure App Service deployer automatisk.

### Forstår deployment-flowet

**Forklaring:**

1. Push til GitHub.
2. GitHub Action starter.
3. Projektet buildes.
4. Deployment til Azure.
5. Applikationen er online.

---

## Uge 8 – Database Deployment

### Tilføje database til et Spring-projekt

**Forklaring:**

* Konfigurer datasource.
* Tilføj JDBC-driver.
* Forbind til databasen via application.properties.

### Opsætte database i Azure

**Forklaring:**

* Opret Azure Database for MySQL.
* Konfigurer firewall.
* Opret database og bruger.

### Kan forbinde Azure Database med Azure App Service

**Jeg kan gøre det!**

Eksempel:

* Tilføj connection string.
* Konfigurer miljøvariabler.
* Test databaseforbindelsen.

---

## Uge 9 – Transaktioner

### Kan gennemgå scenarier med concurrency-problemer

**Forklaring:**

* Lost Update.
* Dirty Read.
* Non-repeatable Read.
* Phantom Read.

### Kan forklare ACID

**Forklaring:**

* Atomicity: Alt eller intet.
* Consistency: Data forbliver gyldige.
* Isolation: Transaktioner påvirker ikke hinanden.
* Durability: Gemte data overlever nedbrud.

### Kender transaktioner i SQL og JDBC

**Forklaring:**

* Flere operationer behandles som én enhed.
* Kan rulles tilbage ved fejl.

### Kender atomiske strukturer

**Forklaring:**

* Bruges ved tråd-sikker programmering.
* Sikrer korrekt adgang til delte ressourcer.
* Eksempel: AtomicInteger i Java.

# Tak for at læse med
